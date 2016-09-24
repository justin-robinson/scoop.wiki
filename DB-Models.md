DB models are a one to one relationship to database tables and part of a 4 class hierarchy

1. `\Scoop\Database\Model\Generic` controls connecting, querying, and converting query results into db models. You can always use this class to write raw mysqli queries when the built in operations are not enough.
1. `\Scoop\Database\Model` contains model specific actions such as CRUD. These actions all go through query functionality of `\Scoop\Database\Model\Generic`
1. Model specific `DBCore` class that holds all information about the table and its columns. This file should never be edited directly and will get overwritten every time you regenerate the models via the [[scoop cli|cli-usage]]. There are several constants and static variables generated here that could be useful to you.
1. Model specific `DB` class. This is where you should put all of your model specific logic. This is only generated if missing.

## Generic
```php
<?php

// returns a collection of generic models
$models = \Scoop\Database\Model\Generic::query('SELECT * FROM `table` WHERE name = ?', ['some name']);
```

## Model
```php
<?php

// returns a collection of models
$models = \DB\YourSchema\YourTable::fetch_where('name = ?', ['some name']);
// returns the first 1000 rows
$models = \DB\YourSchema\YourTable::fetch_all();

// some methods return just a single model instead of a collection
$model = \DB\YourSchema\YourTable::fetch_one_where('name = ?', ['some name']);

$valueOfPrimaryKey = 1;
$model = \DB\YourSchema\YourTable::fetch_by_id($valueOfPrimaryKey);

// all column values can be set like a normal property
$model->yourColumnName = 'new Value';

// saving and updating are done the same way
$model->save();

// deleting is just as easy
$model->delete();

// failed lookups will return FALSE
$model = \DB\YourSchema\YourTable::fetch_by_id($valueOfPrimaryKey);

// create a new model from an array
$data = ['yourColumn' => 'blahhh'];
$model = new \DB\YourSchema\YourTable($data);

// some values (like datetimes) need to be raw unescaped sql
$model->createdAt = new \Scoop\Database\Literal('NOW()');
// or
$model->set_literal('createdAt', 'NOW()');

// createdAt will be use the mysql keyword NOW() as its value
$model->save();

```

#### NOTE: If your model implements a `presave()` function, it will be called first during a `save()`. There is no return value used for this function but you can throw an exception to hault saving if you detect an error with your data

## Rows Collection
`Scoop\Database\Rows` is a container for `\Scoop\Database\Model\Generic` objects and all generated models. It's a storage object that uses a basic array for storage and therefore can be used as an array.

```php
$rows = \DB\YourSchema\YourTable::fetch_where('column = ?', ['value']);

foreach ( $rows as $row ) {

    // dynamic getters and setters for column values
    $row->column = 'new value';
    echo $row->column;

    // easy save ( this will actually do an update because we loaded this row from the database ) 
    $row->save();
}
```

Multiple ways to access a row
```php
<?php

$rows = \DB\YourSchema\YourTable::fetch_where('column = ?', ['value']);

$row = $rows[0];
$row = $rows->get(0);
$row = $rows->first();
$row = $rows->last();
```

Add a row
```php
$rows->add_row(new \Scoop\Database\Model\Generic());
```

Get number of rows
```php
// O(1) implementation to get total number of rows
$rows->get_num_rows();
```

Special function to determine last row
```php
foreach ( $rows as $row ) {
    // some processing stuff
    
    if ( $rows->is_last_row() ) {
        // some special action on the last item
    }
}
```

Json encoding
```php
$json = json_encode($rows)
```

Convert to array
```php
$array = $rows->to_array();
```

## Query Buffer
If you are doing a mass number of insertions take advantage of the query buffer. It will save up multiple insertions and send them all at once. It also takes advantage of the [[EventPool|events]] library

```php
// Mass sql insertions with a query buffer
$maxSize = 1000;
$buffer = new Buffer($maxSize, \DB\YourSchema\YourTable::class);

// converts the insert to insert ignore
$buffer->set_insert_ignore();

// have a callback fired every time the buffer flushes to the db
$buffer->on_flush(function() {
    // echo a progress dot
    echo '.';
});

// insert 2001 models into the buffer
// it will flush every 1000 inserts
foreach ( range(0,2001) as $i ) {

    // new model to be inserted
    $model = new \DB\YourSchema\YourTable(['name' => $i]);

    // give model to the buffer
    $buffer->insert($model);
}

// flush any remaining models in the buffer, in this case it's 1 left over
$buffer->flush();
```
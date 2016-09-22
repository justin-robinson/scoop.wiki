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
$model = \DB\YourSchema\YourTable::fetch_by_id($valueOfPrimaryKey);
$model = \DB\YourSchema\YourTable::fetch_one_where('name = ?', ['some name']);
```
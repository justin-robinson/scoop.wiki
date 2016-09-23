`\Scoop\Database\Connection` is a single connection to a mysql server

## Connecting
```php
$config = [
    'host'     => 'jor.pw',
    'database' => '',
    'user'     => 'scoop',
    'password' => '',
    'port'     => '3306',
];

$connection = new \Scoop\Database\Connection($config);
```

You can now pass this new connection to a `\Scoop\Database\Model\Generic::query()` function
```php
<?php
$queryParams = [];
$rows = \Scoop\Database\Model\Generic::query(
    'select * from yourTable',
    $queryParams,
    $connection);
```

By default Scoop uses the db connection defined in the configs, so creating and passing a connection is only necessary if you use more than one database connection in your application.

## Transactions
Scoop does all of its sql work transactionally so it can rollback any changes on sql error. It will also throw `\Scoop\Exception\Database\Mysql` error when a transaction fails. This will bubble up the call stack for you to handle as you please.

## Caching
Scoop uses mysqli for its efficient memory usage, however, it does not do client side sql statement preparation so each connection will self manage a cache of prepared sql statements.

## Debugging
You can have scoop log all of its queries and query parameters in memory by running
```php
<?php

\Scoop\Database\Model\Generic::connect();
\Scoop\Database\Model\Generic::$connection->set_logging_enabled(true);

$history = \Scoop\Database\Model\Generic::$connection->get_sql_history();
```
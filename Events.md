Creating custom events for an object is easy with `\Scoop\EventPool`

```php
<?php
$eventPool = new \Scoop\EventPool();

$eventPool->on('something', function () { echo 0; } );
$eventPool->on('something', function () { echo 1; } );
$eventPool->on('something else', function () { echo 0; } );

// 0 and 1 are echoed in the order they were registered
$eventPool->trigger('something');
```
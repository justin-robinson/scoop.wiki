Scoop has its own library just for generating php files. Crazy right?

`\Scoop\ClassGen\ClassGenGenerator` is your gateway to all things. It integrates a few things for you.

1. `\Scoop\ClassGen\ClassGenClass`: the class declartion
1. `\Scoop\ClassGen\ClassGenProperty`: properties inside the class
1. `\Scoop\ClassGen\ClassGenFunction`: functions of the class

It also takes care of few checks for you like having both an abstract and final function, which php doesn't allow. And don't worry about ensuring the path exists first, it'll create that too with the `\Scoop\File` class

```php
<?php

// create a class
$class = new \Scoop\ClassGen\ClassGenClass('className');

// create the generator with the new class
$generator = new \Scoop\ClassGen\ClassGenGenerator($class, '/path/to/save/className.php');

// add a property to the generator
$property = new \Scoop\ClassGen\ClassGenProperty('propertyName');
$property->set_protected(true);
$generator->add_property($property);

// add a function to the generator
$functionName = 'testFunction';
$args = '$arg1, $one = 1, $two = 2';
$body = 'echo $arg1 . ($one + $two);';
$function = new \Scoop\ClassGen\ClassGenFunction($functionName, $args, $body);
$function->set_final(true);
$generator->add_function($function);

// get generated class
$fileContents = $generator->get_file_contents();

// save file to disk
$saved = $generator->save();
```
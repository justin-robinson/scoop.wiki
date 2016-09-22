# Database
Create scoop folder in shared_classpath_parent_directory
```
mkdir -p scoop/classes
mkdir -p scoop/configs
```
Setup db connection parameters

`touch scoop/configs/db.php`
```php
<?php

return [
    'host'     => 'jor.pw',
    'database' => '',
    'user'     => 'scoop',
    'password' => '',
    'port'     => '3306',
];
```

After that is setup you can generate your [[DB Models|db-models]]

# Framework
Customize your setup by creating a `scoop/custom.php`
```php
<?php

return [
    'sites_folder' => '/var/www/sites',
    'timezone'     => 'America/Chicago', // http://php.net/manual/en/timezones.php
];
```
| Name  | Meaning |
| --- | --- |
| shared_classpath_parent_directory | path to global directory shared by all scoop sites for classes and configs. Path can absolute or relative to the scoop installation directory |
| classpath_folder_name | classpath folder inside shared_classpath_parent_directory |
| configpath_folder_name | config folder inside shared_classpath_parent_directory |
| sites_folder | root directory of all websites that scoop will manage |
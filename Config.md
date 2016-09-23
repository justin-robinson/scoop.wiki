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

###Setting up a site
1. In configs/framework.php, `'sites_folder'` is set to `'../'` by default.  You can change this to a path relative to the Scoop installation or hardcode an absolute path
2. run `./bin/scoop --action generate_site_folders --site=yoursite.com`

####(Optional) Generate site isolated db models
`./bin/scoop --action generate_db_model --site=example.com`

###### Note: $_SERVER\['site_name'\] needs to be set to the name of your site.  This needs to correlate to name of the folder the site's configs live in
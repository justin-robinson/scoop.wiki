# Bootstrap
1. ```bootstrap.php``` does a require_once on the actual bootstrap file ```bootstrap/core.php```
1. ```boostrap/core.php``` determines the root directory of scoop, reads and sets config options, and includes the autoloader
1. The autoloader does not depend on composer's autoloader but will use it if it's there. This is also where the Whoops exception handler is setup
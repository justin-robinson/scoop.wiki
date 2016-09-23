Scoop includes phpunit in its composer dependencies for you.

```shell
# the root directory of scoop
cd /path/to/scoop
# this will find the phpunit.xml located in the root folder
vendor/bin/phpunit

PHPUnit 5.5.4 by Sebastian Bergmann and contributors.

................................................................. 65 / 74 ( 87%)
.........                                                         74 / 74 (100%)

Time: 2.28 seconds, Memory: 8.00MB

OK (74 tests, 252 assertions)

Generating code coverage report in Clover XML format ... done
```

Scoop also has continuous integration with [Travis-CI][1] and code coverage reports via [Coveralls][2]

[1]: https://travis-ci.org/justin-robinson/scoop
[2]: https://coveralls.io/github/justin-robinson/scoop
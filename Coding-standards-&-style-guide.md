## Coding standards

Composer Stager aims at the highest level of quality standards. As many as possible are enforced by static analysis tools:

* [**Deptrac**](https://github.com/qossmic/deptrac) ([`deptrac.yaml`](https://github.com/php-tuf/composer-stager/blob/develop/deptrac.yaml))
* [**PHP_CodeSniffer** (PHPCS)](https://github.com/squizlabs/PHP_CodeSniffer) ([`phpcs.xml.dist`](https://github.com/php-tuf/composer-stager/blob/develop/phpcs.xml.dist)) 
* [**PHPStan**](https://github.com/phpstan/phpstan) ([`phpstan.neon`](https://github.com/php-tuf/composer-stager/blob/develop/phpstan.neon))
* [**Psalm**](https://github.com/vimeo/psalm) ([`psalm.xml.dist`](https://github.com/php-tuf/composer-stager/blob/develop/psalm.xml.dist))
* [**PHPMD**](https://github.com/phpmd/phpmd) ([`phpmd.xml`](https://github.com/php-tuf/composer-stager/blob/develop/phpmd.xml))
* [**Grumphp**](https://github.com/phpro/grumphp) ([`grumphp.yml.dist`](https://github.com/php-tuf/composer-stager/blob/develop/grumphp.yml.dist))

## Style guide

Other standards cannot realistically be enforced by automated tools because they involve human judgment:

* Docblock annotation descriptions, e.g., `@parameter` and `@return`, should be the same wherever they appear with the same meaning. For example, `@param int|null $timeout` should have the same description on every function that takes it.
* Paths, executables, and machine names in user messages should be double-quoted. For example, `'Failed to create directory at "/var/www/staging"'` or `'The "composer" executable cannot be found'`.
* Exception messages should not end with a period (`.`).
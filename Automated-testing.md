Composer Stager aims at the highest level of quality standards. As many as possible are enforced by automated tools:

## Functional & unit testing

It uses [PHPUnit](https://phpunit.de/) ([`phpunit.xml.dist`](https://github.com/php-tuf/composer-stager/blob/develop/phpunit.xml.dist)) for functional and isolated unit testing with [GrumPHP](https://github.com/phpro/grumphp) ([`grumphp.yml.dist`](https://github.com/php-tuf/composer-stager/blob/develop/grumphp.yml.dist)) to enforce coverage requirements. The quality of the tests themselves is analyzed using [Infection](https://infection.github.io/) ([`infection.json5.dist`](https://github.com/php-tuf/composer-stager/blob/develop/infection.json5.dist)) for mutation testing.

## Static analysis

Architecture and design policies are enforced and probable bugs detected by custom and out-of-the-box static analysis rules:

* [**PHP_CodeSniffer** (PHPCS)](https://github.com/squizlabs/PHP_CodeSniffer) ([`phpcs.xml.dist`](https://github.com/php-tuf/composer-stager/blob/develop/phpcs.xml.dist)) 
* [**PHPStan**](https://github.com/phpstan/phpstan) ([`phpstan.neon`](https://github.com/php-tuf/composer-stager/blob/develop/phpstan.neon))
* [**Psalm**](https://github.com/vimeo/psalm) ([`psalm.xml.dist`](https://github.com/php-tuf/composer-stager/blob/develop/psalm.xml.dist))
* [**PHPMD**](https://github.com/phpmd/phpmd) ([`phpmd.xml`](https://github.com/php-tuf/composer-stager/blob/develop/phpmd.xml))
* [**Rector**]() ([`rector.php`](https://github.com/php-tuf/composer-stager/blob/develop/rector.php))
* ...and more. See [**GrumPHP**](https://github.com/phpro/grumphp) tasks in [`grumphp.yml.dist`](https://github.com/php-tuf/composer-stager/blob/develop/grumphp.yml.dist).

See also the [Coding standards & style guide](https://github.com/php-tuf/composer-stager/wiki/Coding-standards-&-style-guide).

## Performance testing

Performance testing is done on multiple operating systems with [PHPBench](https://phpbench.readthedocs.io/) ([`phpbench.json`](https://github.com/php-tuf/composer-stager/blob/develop/phpbench.json)).

## Automation

Composer Stager uses [GitHub Actions](https://github.com/features/actions) ([`.github`](https://github.com/php-tuf/composer-stager/tree/develop/.github)) to run its full test suite and quality tools on pull requests and on a regular schedule. It uses  for automation.
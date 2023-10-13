This document defines Composer Stager's compatibility policy for specific projects that use it:

## Drupal

Composer Stager was created by the [Drupal](https://www.drupal.org/) community. It **shall** be installable at any time via Composer in a vanilla installation of the following versions of Drupal core. (See [Drupal core release cycle](https://www.drupal.org/about/core/policies/core-release-cycles/schedule). Examples taken September 6, 2023.)

| Major version | Minor version | Point release | Example |
|---|---|---|---|
| Current | Oldest supported | Oldest available | `10.0.0` |
| Current | Oldest supported | Newest available | `10.0.10` |
| Current | Current | Oldest available | `10.1.0` |
| Current | Current | Newest available | `10.1.2` |
| Current | Next | Dev | `11.x-dev` |

New major versions **shall** be released as needed to provide this compatibility.

Support branches **may** be maintained for compatibility with older versions on a case-by-case basis.

## See also

- [Backwards compatibility and internal API policy](https://github.com/php-tuf/composer-stager/wiki/Backwards-compatibility-and-internal-API-policy)

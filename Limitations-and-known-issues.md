## Everywhere

1. Many types of hard links and soft links (symlinks) are not supported. [See details and rationale.](https://github.com/php-tuf/composer-stager/blob/develop/docs/preconditions/README.md#symlinks)

1. Having the active and staging directories both in the temp directory is not supported.

1. Not all services do anything with the output callback.

## Windows-specific

1. The active and staging directories cannot be nested one inside the other.

1. The active and staging directories cannot be on separate volumes. (This may prevent use of the temp directory.)

1. [Universal naming convention (UNC) paths](https://docs.microsoft.com/en-us/dotnet/standard/io/file-path-formats#unc-paths) are not supported.

1. File permissions are ignored (because they are not supported by PHP itself).

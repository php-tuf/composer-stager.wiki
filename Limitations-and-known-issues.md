1. Many types of hard links and soft links (symlinks) are not supported. [See details and rationale.](https://github.com/php-tuf/composer-stager/blob/develop/src/Domain/Service/Precondition/README.md#symlinks)

1. rsync versions 2.x and 3.x are supported.

1. rsync is not supported at all on Windows.

1. [Universal naming convention (UNC) paths](https://docs.microsoft.com/en-us/dotnet/standard/io/file-path-formats#unc-paths) are not supported.

1. Having the active and staging directories both in the temp directory is not supported.

1. Not all infrastructure classes do anything with the output callback.
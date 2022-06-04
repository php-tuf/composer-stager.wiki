1. Symlinks are not supported. (They are essentially unsupport<em>able</em> due to intrinsic limitations, not to mention the practically endless number of edge cases.)

1. rsync versions 2.x and 3.x are supported.

1. rsync is not supported at all on Windows.

1. [Universal naming convention (UNC) paths](https://docs.microsoft.com/en-us/dotnet/standard/io/file-path-formats#unc-paths) are not supported.

1. Having the active and staging directories both in the temp directory is not supported.

1. Not all infrastructure classes do anything with the output callback.
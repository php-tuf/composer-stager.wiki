1. Before committing to a release...
    1. [Check the issue queue](https://github.com/php-tuf/composer-stager/issues) for critical issues.
    1. Search the codebase for important `@todo` comments.
1. Make sure your local branches are current.
1. Run automated tests with `composer test`.
1. Make sure any needed documentation changes have been made--in the codebase and in the Wiki.
1. Create a release tag. (See [Branching & versioning](Branching-&-versioning).)
    1. Choose a [semantic version](https://semver.org/) number (`x.y.z`).
    1. Start the release with `git flow release start x.y.z`.
    1. If the release is a new major version (e.g., `v1.0.0`), update the [branch alias](https://getcomposer.org/doc/articles/aliases.md) at `composer.json:extra.branch-alias.dev-develop` accordingly.
    1. Finish the release with `git flow release finish x.y.z`. Accept the default commit messages, e.g., `Merge branch 'release/1.0.0'` and `v1.0.0`.
    1. Push the release tag to GitHub along with the updated `develop` and `main` branches.
    1. Wait for CI tests to pass.
1. [Create a GitHub release](https://help.github.com/articles/creating-releases/) using the "Generate release notes" button to set the title and description.
1. Update the package at https://packagist.org/packages/php-tuf/composer-stager to publish the new release. Delete any extraneous versions it may create, e.g., `dev-feature/example`.
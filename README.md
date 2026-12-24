wp-cli/.github
===================

🌐 Centralized community health files for all repositories

Quick links: [Using](#using) | [Installing](#installing) | [Contributing](#contributing) | [Support](#support)

## Using

This package cannot be used directly. It is a container to provide centralized fallback for community health files for the `wp-cli` Github organization.

See: [https://help.github.com/en/articles/creating-a-default-community-health-file-for-your-organization](https://help.github.com/en/articles/creating-a-default-community-health-file-for-your-organization)

### GitHub Actions Workflows

This repository contains reusable GitHub Actions workflows that are automatically synced to all WP-CLI repositories:

- **Code Quality Checks** (`code-quality.yml`) - Runs linting, PHPCS, PHPStan, and other code quality tools
- **Regenerate README** (`regenerate-readme.yml`) - Automatically regenerates README.md files from source
- **Check Branch Alias** (`check-branch-alias.yml`) - Monitors and updates Composer branch-alias configuration
- **Milestone Merged Pull Requests** (`milestone-merged-prs.yml`) - Adds merged pull requests to the next milestone

#### Branch Alias Checker

The branch alias checker workflow automatically ensures that the Composer `branch-alias` in each repository's `composer.json` is up-to-date. It:

1. Runs on every release or can be triggered manually
2. Checks the latest stable release tag (`vX.Y.Z`)
3. Leaves the branch-alias alone if it is already at or ahead of that release: `X.x-dev` (for `v1+`), `X.Y.x-dev` (or a higher minor), or an alias for an upcoming major (note that higher minor/major aliases are intentionally preserved even though they do not satisfy constraints for the latest release)
4. Otherwise updates the branch-alias to `X.x-dev` (or `0.Y.x-dev` for `0.Y.Z` releases, since `0.x-dev` sorts above the `<0.(Y+1).0` upper bound of `^0.Y` and `~0.Y.Z`)
5. Creates a pull request if an update is needed

For example, if a repository releases `v2.2.6` or `v2.3.0`, a branch-alias of `2.x-dev` stays unchanged. A stale branch-alias such as `2.1.x-dev` is updated to `2.x-dev`, since `dev-main` would otherwise sort below the latest release and could not satisfy constraints such as `^2.3`. For pre-1.0 releases like `v0.13.5`, a stale `0.12.x-dev` (or `0.x-dev`) is updated to `0.13.x-dev`. When releasing `v3.0.0`, the branch-alias changes to `3.x-dev`.

#### Milestone Merged Pull Requests

When a pull request is merged into `main` or `master` and has no milestone yet, this workflow adds it to the next release milestone:

1. If there are open milestones with version titles (e.g. `2.12.1`) above the latest closed (released) one and within the same major version, it uses the lowest one
2. Otherwise it creates a new milestone one patch version above the latest released one (e.g. `3.0.0` → `3.0.1`)
3. If the repository has no versioned milestones at all, it does nothing

Open milestones for a future major version (e.g. `4.0.0` right after `3.0.0` was released) are never picked automatically, so breaking changes have to be assigned to them by hand.

## Installing

There's nothing to install, this package cannot be used directly.

## Contributing

We appreciate you taking the initiative to contribute to this project.

Contributing isn’t limited to just code. We encourage you to contribute in the way that best fits your abilities, by writing tutorials, giving a demo at your local meetup, helping other users with their support questions, or revising our documentation.

For a more thorough introduction, [check out WP-CLI's guide to contributing](https://make.wordpress.org/cli/handbook/contributing/). This package follows those policy and guidelines.

### Reporting a bug

Think you’ve found a bug? We’d love for you to help us get it fixed.

Before you create a new issue, you should [search existing issues](https://github.com/wp-cli/.github/issues?q=label%3Abug%20) to see if there’s an existing resolution to it, or if it’s already been fixed in a newer version.

Once you’ve done a bit of searching and discovered there isn’t an open or fixed issue for your bug, please [create a new issue](https://github.com/wp-cli/.github/issues/new). Include as much detail as you can, and clear steps to reproduce if possible. For more guidance, [review our bug report documentation](https://make.wordpress.org/cli/handbook/bug-reports/).

### Creating a pull request

Want to contribute a new feature? Please first [open a new issue](https://github.com/wp-cli/.github/issues/new) to discuss whether the feature is a good fit for the project.

Once you've decided to commit the time to seeing your pull request through, [please follow our guidelines for creating a pull request](https://make.wordpress.org/cli/handbook/pull-requests/) to make sure it's a pleasant experience. See "[Setting up](https://make.wordpress.org/cli/handbook/pull-requests/#setting-up)" for details specific to working on this package locally.

## Support

Github issues aren't for general support questions, but there are other venues you can try: https://wp-cli.org/#support

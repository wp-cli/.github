# Instructions

This package is part of WP-CLI. Cover fixes and features that change behavior with a Behat scenario in `features/`; changes that do not affect behavior (e.g. documentation or comments) need no tests. A PHPUnit test in `tests/` is optional: add one only where it adds value beyond the Behat coverage (e.g. isolated logic with many edge cases). Behat coverage alone is sufficient; do not write unit tests for changes that are already covered by Behat.

Run only the narrowest checks: `composer phpcs -- <file>`, `composer phpstan`, `composer phpunit -- --filter <Test>`, `composer behat -- features/<name>.feature[:<line>]`. Do not run the full `composer test` for a small change: it installs WordPress once per scenario and needs a database.

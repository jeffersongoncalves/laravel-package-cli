# Changelog

All notable changes to this project will be documented in this file.

## [1.2.2] - 2026-12-03

### Bug Fixes

- **deps:** Update symfony/filesystem for CVE-2026-135803 (#21)

## [1.2.1] - 2026-12-01

### Build

- **deps-dev:** Bump the composer-deps group with 2 updates
- **deps-dev:** Bump the composer-deps group with 2 updates (#17)
- **deps-dev:** Bump phpstan/phpstan

### CI/CD

- Sync dependabot-auto-merge with the approved template (#19)

### Dependencies

- **deps:** Update laravel-zero-package-scaffold to 1.1.1 (#20)

## [1.2.0] - 2026-11-18

### CI/CD

- Auto-merge dependabot github-actions minor/patch (#15)

### Features

- **create:** Write the approved dependabot-auto-merge workflow (#16)

## [1.1.0] - 2026-11-04

### Bug Fixes

- Pin PHP floor to 8.3 for Laravel Zero 13

### Build

- **deps:** Bump orhun/git-cliff-action in the all-actions group
- **deps:** Bump orhun/git-cliff-action in the actions-deps group
- **deps:** Bump shivammathur/setup-php (#9)
- **deps:** Bump stefanzweifel/git-auto-commit-action (#11)
- **deps-dev:** Bump the composer-deps group with 3 updates

### CI/CD

- Pass release version input through env
- Standardize tests workflow
- Remove run-tests.yml (replaced by tests.yml)
- Standardize dependabot config
- Standardize tests workflow
- Auto-merge dependabot github-actions minor/patch

### Documentation

- Point tests badge to tests.yml

### Other

- Auto-assign issues and pull requests

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

## [1.0.11] - 2026-09-08

### Bug Fixes

- **ci:** Publish release as draft until PHAR asset is attached

## [1.0.10] - 2026-09-08

### Bug Fixes

- Move the package-scaffold dependency to require-dev

### Documentation

- Document the shared vendornamespace.json in the namespace section

## [1.0.9] - 2026-09-08

### Refactor

- Move the shared scaffold templates into laravel-zero-package-scaffold

## [1.0.8] - 2026-09-08

### Bug Fixes

- Map vendor slugs to their real camel-case namespace root

## [1.0.7] - 2026-09-08

### Features

- Add --namespace, --keywords and --require to the create command

## [1.0.6] - 2026-09-08

### Bug Fixes

- Strip laravel- prefix when deriving the package namespace

## [1.0.5] - 2026-09-07

### Bug Fixes

- Move runtime deps out of require-dev
- Correct generated composer.json for new Laravel packages

### Documentation

- Add usage examples and descriptive parameter tables to README

### Other

- Revert "fix: move runtime deps out of require-dev"

This reverts commit fdfb324622135eedda2831ac8d3b15a3fa4bd832.

## [1.0.4] - 2026-09-07

### Bug Fixes

- Keep require-dev autoload in the compiled PHAR

## [1.0.3] - 2026-09-07

### Bug Fixes

- Point composer bin to prebuilt PHAR instead of source stub

## [1.0.2] - 2026-09-07

### Features

- Add self-update command

## [1.0.1] - 2026-09-07

### CI/CD

- Add release workflow to build and publish PHAR

## [1.0.0] - 2026-09-07

### Bug Fixes

- Use real git identity for composer.json author
- Raise php floor to ^8.3, test PHP 8.4 only in CI

### Documentation

- Add portfolio banner

### Features

- Scaffold laravel-package-cli



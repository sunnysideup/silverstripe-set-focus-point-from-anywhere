# Breaking changes: 5 -> main

Compared: `5` (2e1722e) -> `main` (81d2de0), generated 2026-12-07.

## Summary

The `main` branch targets Silverstripe framework 6, admin 3 and focuspoint 6, so it can no longer be installed on a Silverstripe 5 project.

## Breaking changes

### Composer

- `silverstripe/framework` raised from `^5.0` to `^6.0`. Sites on Silverstripe 5 cannot install this branch; upgrade the project to Silverstripe 6 first.
- `silverstripe/admin` raised from `^2.0` to `^3.0`. Upgrade along with the framework.
- `jonom/focuspoint` raised from `^5.0` to `^6.0`. Upgrade it and check its own upgrade notes for API changes.
- Dev only: `sunnysideup/sswebpack_engine_only` changed from `5.x-dev` to `dev-main`, and `phpunit/phpunit` (`^9.6`) was removed from `require-dev`. Projects that relied on this module's dev requirements for PHPUnit must require it themselves.

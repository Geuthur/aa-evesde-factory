# Changelog

## [In Development] - Unreleased

<!--
> [!NOTE]
>

> [!TIP]
>

> [!IMPORTANT]
>

> [!WARNING]
>

> [!CAUTION]
>

Section Order:

### Added
### Fixed
### Changed
### Removed
-->

<!-- Your changes go here -->

## [0.4.1] - 2026-12-27

### Fixed

- Weblate project slug in `.make/config.ini` is `allianceauth` (was `alliance-auth`), so `Report-Msgid-Bugs-To` in the translation files points to the right Weblate page

### Changed

- CI: pull requests test the required combinations and Python 3.14 (5 jobs instead of 15); all combinations and Alliance Auth 6 run weekly, by hand and in release pull requests
- Ruff replaces flake8, isort, black, pyupgrade, yesqa, black-disable-checker, pygrep-hooks and the pre-commit hooks `check-ast`, `debug-statements` and `check-builtin-literals`; `.flake8` and `.isort.cfg` move to `.ruff.toml`; pylint runs on all CPU cores (`--jobs=0`)

## [0.4.0] - 2026-12-09

### Changed

- Requires Alliance Auth 5.5 or newer
- `UserFactory` and the helpers in `utils.py` use the Alliance Auth proxy `User` from `allianceauth.authentication.models` instead of `get_user_model()` and `django.contrib.auth.models`
- CI: checks run only on pull requests and pushes to `master`; the separate PyPI build test workflow is removed, `release.yml` builds the package on release
- Requires Python 3.12 or newer; CI tests Python 3.12 to 3.14 and also MySQL 9.7, pre-commit and tox target 3.12

## [0.3.0] - 2026-11-22

### Changed

- Allow `django-eveonline-sde` 2 (`>=1,<3`); its data models are unchanged from 1.0.0, so the factories need no change
- Dev dependency `eslint` raised to `^10.15.0`, which pulls in `minimatch` 11 (fixes the Dependabot alert for `minimatch`)
- Node raised to 26 (CI and pre-commit) and the npm dev dependencies updated (`globals` 17.14)
- `stylelint` 18 and `stylelint-config-standard` 41; the pre-commit hook passes its own `node_modules` as `--config-basedir`, because stylelint 18 no longer loads `extends` from global modules

## [0.2.1] - 2026-11-10

### Removed

- Public test case module `evesde_factory.testcase` (added in 0.2.0, withdrawn); the package content equals 0.1.0

## [0.2.0] - 2026-11-10

> [!WARNING]
> Withdrawn and yanked on PyPI: `evesde_factory.testcase` was removed again, use 0.2.1.

### Added

- Public module `evesde_factory.testcase` with `SocketAccessError`, `NoSocketsTestCase` and `AuthTestCase`. Apps import it instead of copying it; `AuthTestCase` builds `user` and `superuser` from the class attribute `factory_class` (default `UserFactory`).
- Optional extra `tests-allianceauth-development` (test packages plus the Alliance Auth 6 pre-release) for the tox environment `allianceauth-development` and `make tox-tests-development`; a non-blocking CI job "AA Development" runs it on Python 3.13 and 3.14

## [0.1.0] - 2026-11-06

### Added

- Factories for all data models of `django-eveonline-sde` 1.0.0 (map, types, dogma, certificates, industry, freelance, misc and sovereignty models)
- Test that fails when a `django-eveonline-sde` model has no factory

### Fixed

- `ItemTypeFactory.mass` generates a float instead of a `Decimal`, `PlanetFactory.radius` an integer instead of a float, matching the model fields

### Changed

- Require `django-eveonline-sde>=1,<2` (see its README for the `modeltranslation` setup); the test settings add `modeltranslation` accordingly
- Tests use the shared `AuthTestCase` base class (as in `aa-example`) instead of `EVESDEFactoryTestCase`

## [0.0.3] - 2026-11-05

### Fixed

- `add_permission_to_user` now grants all given permissions. Before, the `return` sat inside the loop, so only the first permission was added.
- `UserFactory` now appends a running number to the generated `username`. Before, a random name could match an existing user (e.g. the superuser of `AuthTestCase`) through `django_get_or_create`, which made permission tests fail randomly. Explicitly passed usernames still use `get_or_create`.
- Fixed `make coverage` exiting with 0 when tests failed. The reports are still created, and the target now exits with the status of the test run, or with the status of `coverage report` if the tests passed.

### Changed

- `__operations__` now lists the public `GetStatus` operation instead of an empty list, which makes `esi.client` raise an `AttributeError` with `DEBUG=False`

## [0.0.2] - 2026-09-10

### Fixed

- README.md introduction example

### Added

- ItemType Custom Name Test

## [0.0.1] - 2026-09-10

### Added

- AllianceAuth Model Factories
  - User
    - Optional with random permission assigmend
  - EveCharacter
  - EveCorporation
  - EveAlliance
- EVE SDE Model Factories
  - Constellation
  - ItemType
  - ItemGroup
  - ItemCategory
  - Planet
  - Region
  - SolarSystem

<!-- Links -->

[0.0.1]: https://github.com/Geuthur/aa-evesde-factory/compare/v...v0.0.1 "v0.0.1"
[0.0.2]: https://github.com/Geuthur/aa-evesde-factory/compare/v0.0.1...v0.0.2 "v0.0.2"
[0.0.3]: https://github.com/Geuthur/aa-evesde-factory/compare/v0.0.2...v0.0.3 "v0.0.3"
[0.1.0]: https://github.com/Geuthur/aa-evesde-factory/compare/v0.0.3...v0.1.0 "v0.1.0"
[0.2.0]: https://github.com/Geuthur/aa-evesde-factory/compare/v0.1.0...v0.2.0 "v0.2.0"
[0.2.1]: https://github.com/Geuthur/aa-evesde-factory/compare/v0.2.0...v0.2.1 "v0.2.1"
[0.3.0]: https://github.com/Geuthur/aa-evesde-factory/compare/v0.2.1...v0.3.0 "v0.3.0"
[0.4.0]: https://github.com/Geuthur/aa-evesde-factory/compare/v0.3.0...v0.4.0 "v0.4.0"
[0.4.1]: https://github.com/Geuthur/aa-evesde-factory/compare/v0.4.0...v0.4.1 "v0.4.1"
[in development]: https://github.com/Geuthur/aa-evesde-factory/compare/v0.4.1...HEAD "In Development"

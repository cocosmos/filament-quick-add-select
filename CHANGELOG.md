# Changelog

All notable changes to `filament-quick-add-select` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.2](https://github.com/cocosmos/filament-quick-add-select/compare/v1.3.1...v1.3.2) (2026-12-30)


### Miscellaneous Chores

* **deps:** bump googleapis/release-please-action from 5.0.0 to 5.0.4 ([0217b46](https://github.com/cocosmos/filament-quick-add-select/commit/0217b462b68d70d57b65d81d3603788b488eca81))
* **deps:** bump googleapis/release-please-action from 5.0.0 to 5.0.4 ([b4b3af3](https://github.com/cocosmos/filament-quick-add-select/commit/b4b3af384a82e22f480d0509d310daf9e4dd9aec))

## [1.3.1](https://github.com/cocosmos/filament-quick-add-select/compare/v1.3.0...v1.3.1) (2026-08-08)


### Miscellaneous Chores

* **dependencies:** add dependabot configuration for GitHub Actions and Composer updates ([08bf299](https://github.com/cocosmos/filament-quick-add-select/commit/08bf29923a5dbebc0b90812a5354f22bb3dac630))
* **deps:** bump googleapis/release-please-action from 4.4.1 to 5.0.0 ([b9a0806](https://github.com/cocosmos/filament-quick-add-select/commit/b9a0806bb0cbcd2ea67f44561541af0d24f00f9d))
* **deps:** bump googleapis/release-please-action from 4.4.1 to 5.0.0 ([565d73e](https://github.com/cocosmos/filament-quick-add-select/commit/565d73e547688becd088dcbbf76c6ca52f99dd63))

## [1.3.0](https://github.com/cocosmos/filament-quick-add-select/compare/v1.2.0...v1.3.0) (2026-04-24)


### Features

* Add Arabic translation for quick add feature ([8cf8085](https://github.com/cocosmos/filament-quick-add-select/commit/8cf8085b95da054b64eb781f5d9187d6c0511d68))

## [1.2.0](https://github.com/cocosmos/filament-quick-add-select/compare/v1.1.2...v1.2.0) (2026-04-06)


### Features

* **select:** [#9](https://github.com/cocosmos/filament-quick-add-select/issues/9) enhance quickAdd macro with search reset option and update README ([5693c08](https://github.com/cocosmos/filament-quick-add-select/commit/5693c085a7d8e65991a584d25ab28fae1c2239f1))


### Bug Fixes

* **select-component:** [#9](https://github.com/cocosmos/filament-quick-add-select/issues/9) enhance quickAdd macro to accept Closure for label parameter ([6cfc8fe](https://github.com/cocosmos/filament-quick-add-select/commit/6cfc8febb470ffa9e1fa98bea1884c474c4afd17))

## [1.1.2](https://github.com/cocosmos/filament-quick-add-select/compare/v1.1.1...v1.1.2) (2026-03-28)


### Bug Fixes

* **search:** use whereLike for case-sensitive search in PostgreSQL ([ca7f119](https://github.com/cocosmos/filament-quick-add-select/commit/ca7f11973452c92626c9cad0b5393dc88b317427))

## [1.1.1](https://github.com/cocosmos/filament-quick-add-select/compare/v1.1.0...v1.1.1) (2026-03-22)


### Miscellaneous Chores

* **laravel:** add extension to laravel 13 ([82a93b8](https://github.com/cocosmos/filament-quick-add-select/commit/82a93b87cfbf87c138410ebabec74426919529f5))

## [1.1.0](https://github.com/cocosmos/filament-quick-add-select/compare/v1.0.5...v1.1.0) (2026-02-03)


### Features

* **i18n:** add id locale translations ([7b237f9](https://github.com/cocosmos/filament-quick-add-select/commit/7b237f9812773d24bbfbf4e4c4e4d305f8296f06))
* **i18n:** add id locale translations ([64ab628](https://github.com/cocosmos/filament-quick-add-select/commit/64ab6289a5ed0498d9bef7f45c8e5c0a5797b7c9))

## [1.0.5](https://github.com/cocosmos/filament-quick-add-select/compare/v1.0.4...v1.0.5) (2026-01-25)


### Miscellaneous Chores

* **deploy:** add .gitignore and release-please configuration ([093c6bc](https://github.com/cocosmos/filament-quick-add-select/commit/093c6bc367af609ae15807a98031c9a9698b0bce))

## [Unreleased]

## [1.0.4] - 2026-01-23

### Added
- Added Filament 5.0 support
- Updated `filament/filament` constraint to support both Filament 4 and 5 (`^4.0 || ^5.0`)

## [1.0.3] - 2026-01-23

### Fixed
- Fixed translation loading - changed `__('quick-add.add')` to `__('quick-add::quick-add.add')` to use package namespace
- Translations now properly display in all 6 supported languages instead of showing raw key

## [1.0.2] - 2026-01-23

### Fixed
- **CRITICAL:** Added missing namespace declaration in FilamentQuickAddServiceProvider
- Added translation file loading and publishing to service provider
- Package now properly auto-discovers and loads without errors

## [1.0.1] - 2026-01-23

### Fixed
- Added Laravel 12 support to composer.json requirements
- Updated `illuminate/contracts` constraint to support both Laravel 11 and 12 (`^11.0 || ^12.0`)
- Updated `orchestra/testbench` to support Laravel 12 testing (`^9.0 || ^10.0`)

## [1.0.0] - 2026-01-23

### Added
- Initial release
- Quick add functionality for Filament Select components with relationships
- Support for single and multiple select fields
- Instant record creation without modal interruption
- Multi-language support with 6 languages (EN, FR, DE, ES, IT, PT)
- Customizable "Add" button label
- Dark mode compatibility
- Automatic label fetching after record creation
- Documentation with usage examples and screenshots

### Features
- `->quickAdd()` method for Select components
- Custom label support via closure or string template
- Conditional enabling/disabling of quick add feature
- Works seamlessly with Livewire's reactive updates

[Unreleased]: https://github.com/cocosmos/filament-quick-add-select/compare/v1.0.4...HEAD
[1.0.4]: https://github.com/cocosmos/filament-quick-add-select/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/cocosmos/filament-quick-add-select/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/cocosmos/filament-quick-add-select/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/cocosmos/filament-quick-add-select/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/cocosmos/filament-quick-add-select/releases/tag/v1.0.0

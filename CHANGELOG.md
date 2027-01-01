# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased


## [1.4.0] - TBD

### Added

- Add a warning when there's no other locale than `en_US`. See [#8](https://github.com/imath/doubleur/issues/8).
- Add the `Tested up to Retraceur:` header tag to inform about the latest Retraceur tested release.

### Fixed

- Stop using `get_available_languages` in `doubleur_get_languages()` to avoid potential `undefined AllLocales` inside the Site Editor. See [#13](https://github.com/imath/doubleur/issues/13)

### Changed

- Bump Retraceur requirement to 4.0.0.
- Bump PHP requirement to 8.3.
- Use `serialize` & `RawHTML` to display the content in the site's default language during Site Editor's template previewes. See [#7](https://github.com/imath/doubleur/issues/7).


## [1.3.0] - 2026-07-24

### Added

- English dubbing functionality for article and page titles.

### Changed

- Bump Retraceur requirement to 3.2.0.
- Bump PHP requirement to 7.4.


## [1.3.0-beta1] - 2026-07-23


## [1.2.0] - 2025-03-15

### Changed

- Replace American flag by English flag.
- Bump Block stable version to 1.2.0.


## [1.1.0] - 2025-02-15

### Added

- This changelog.
- The `.gitattributes` file to format code in supported Editors.

### Fixed

- Exclude the `i18n` folder from Downloadable source.
- Inside language containers: do not simply echo blocks’ innerHtml, render the blocks.

### Changed

- Bump Block stable version to 1.1.0.


## [1.0.0] - 2025-02-02

### Added

- Block main feature: allowing authors to gather into language containers 2 versions of their content.

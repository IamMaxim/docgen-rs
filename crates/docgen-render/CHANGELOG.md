# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.10.2](https://github.com/IamMaxim/docgen-rs/compare/docgen-render-v0.10.1...docgen-render-v0.10.2) - 2026-12-27

### Fixed

- *(sidebar)* render directory-name fallback correctly when a folder has no `index.md` title

## [0.10.1](https://github.com/IamMaxim/docgen-rs/compare/docgen-render-v0.10.0...docgen-render-v0.10.1) - 2026-12-27

### Fixed

- *(sidebar)* render directory folder-note titles, falling back to folder name

## [0.10.0](https://github.com/IamMaxim/docgen-rs/compare/docgen-render-v0.9.1...docgen-render-v0.10.0) - 2026-11-02

### Other

- Button flash fixes
- Fix the sidebar one-frame flash on navigation
- Restyle
- Minor sidebar style fixes
- Removed some duplication in HTML code
- Update logo

## [0.9.1](https://github.com/IamMaxim/docgen-rs/compare/docgen-render-v0.9.0...docgen-render-v0.9.1) - 2026-09-05

### Added

- emit CSP-clean pages with no inline scripts in built HTML

## [0.7.0](https://github.com/IamMaxim/docgen-rs/compare/docgen-render-v0.6.0...docgen-render-v0.7.0) - 2026-07-16

### Fixed

- *(render)* escape every `<` in the inline graph payload

### Other

- *(render)* fix semantic merge conflict between #21 and #22
- Merge pull request #22 from IamMaxim/feat/interactive-bases

## [0.4.1](https://github.com/IamMaxim/docgen-rs/compare/docgen-render-v0.4.0...docgen-render-v0.4.1) - 2026-07-15

### Added

- responsive mobile layout — drawers, overflow menu, scrollable tables

### Fixed

- mobile right-rail height, overflow menu, and drawer/topbar overlap

## [0.1.1](https://github.com/IamMaxim/docgen-rs/compare/docgen-render-v0.1.0...docgen-render-v0.1.1) - 2026-06-10

### Fixed

- *(graph)* stop the doc graph rendering twice (duplicate on zoom)

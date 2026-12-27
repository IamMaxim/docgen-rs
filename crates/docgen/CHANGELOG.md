# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.10.2](https://github.com/IamMaxim/docgen-rs/compare/v0.10.1...v0.10.2) - 2026-12-27

### Fixed

- sidebar directories without an `index.md` title no longer render a `{"value": ...}` label

## [0.10.1](https://github.com/IamMaxim/docgen-rs/compare/v0.10.0...v0.10.1) - 2026-12-27

### Fixed

- sidebar directories display the `index.md` folder-note title instead of the raw directory name

## [0.10.0](https://github.com/IamMaxim/docgen-rs/compare/v0.9.1...v0.10.0) - 2026-11-02

### Other

- *(s3)* pin the e2e to the pgsty/minio community fork
- *(s3)* skip the container e2e when the MinIO image is unobtainable

## [0.9.1](https://github.com/IamMaxim/docgen-rs/compare/v0.9.0...v0.9.1) - 2026-09-05

### Added

- emit CSP-clean pages with no inline scripts in built HTML

## [0.9.0](https://github.com/IamMaxim/docgen-rs/compare/v0.8.1...v0.9.0) - 2026-07-20

### Added

- *(build)* skip /diff workspace + assets when features.diff = false

### Fixed

- *(docs)* give docgen-rs a library target so docs.rs stops failing

### Other

- correct stale per-doc /history wording to the /diff workspace
- *(readme)* concise, friendly redesign with logo hero

## [0.8.1](https://github.com/IamMaxim/docgen-rs/compare/v0.8.0...v0.8.1) - 2026-07-17

### Fixed

- *(s3)* make the provider guard actually discriminate; harden the e2e test
- *(s3)* enable TLS again; prove it with a MinIO end-to-end test

## [0.8.0](https://github.com/IamMaxim/docgen-rs/compare/v0.7.0...v0.8.0) - 2026-07-17

### Added

- *(cli)* docgen lint subcommand, site-lint fixture, integration tests

### Fixed

- *(lint,core)* resolve adversarial-review findings

### Other

- document docgen lint (website feature page, config section, README)

## [0.7.0](https://github.com/IamMaxim/docgen-rs/compare/v0.6.0...v0.7.0) - 2026-07-16

### Fixed

- *(s3)* pin rustls to a single crypto provider

## [0.5.0](https://github.com/IamMaxim/docgen-rs/compare/v0.4.1...v0.5.0) - 2026-07-15

### Added

- PlantUML build-time diagram rendering ([#16](https://github.com/IamMaxim/docgen-rs/pull/16))

## [0.4.1](https://github.com/IamMaxim/docgen-rs/compare/v0.4.0...v0.4.1) - 2026-07-15

### Other

- build and deploy the docs site to GitHub Pages

## [0.4.0](https://github.com/IamMaxim/docgen-rs/compare/v0.3.1...v0.4.0) - 2026-07-14

### Added

- *(build)* offload attachments to S3 when [s3] configured and creds present

### Fixed

- *(s3)* trim the list prefix so idempotency holds for slash-prefixed config
- *(cli)* expose s3 feature on the docgen-rs binary crate

### Other

- note s3 feature build prerequisites and public-read requirement

## [0.3.0](https://github.com/IamMaxim/docgen-rs/compare/v0.2.0...v0.3.0) - 2026-07-08

### Other

- open-source README + MIT LICENSE; ignore .overnight

## [0.1.1](https://github.com/IamMaxim/docgen-rs/compare/v0.1.0...v0.1.1) - 2026-06-10

### Fixed

- *(diff)* drop git2 default features to remove openssl-sys

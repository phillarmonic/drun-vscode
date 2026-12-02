# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [1.7.0] - 2026-12-02

### Added

- Syntax highlighting for the process and cleanup statements: `create temp dir as $dir`, `readlink "<link>" as $var`, and `create symlink "<target>" at "<link>"`.
- Highlighting for the command modifiers `run "<command>" timeout "<duration>"` and `run "<command>" with sudo`.
- `readlink` is recognised as a file action, and `sudo`, `symlink`, and `temp` as statement nouns.
- `{arch}` is highlighted as a built-in function.

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [1.6.0] - 2026-09-14

### Added
Support for Drun 2.30

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [1.5.0] - 2026-09-01

### Added

- Added syntax highlighting for the `docker network "<name>" [not] exists` condition in `if`/`when` statements (`meta.condition.docker.network.drun`). The new `docker-conditions` grammar section is structured to host future `docker <resource>` condition variants (containers, images, volumes).

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [1.4.0] - 2026-08-10

Upstream support for Drun v2.27
### Added

- Added syntax highlighting support for drun v2.25.0, including inherited `requires tools` task sources and protected branch policy keys.
- Added syntax highlighting support for the `promote changelog` Keep a Changelog release statement, including the optional `on "YYYY-MM-DD"` date override.

### Changed

### Deprecated

### Removed

### Fixed

### Security

[Unreleased]: https://github.com/phillarmonic/drun-vscode/compare/v1.5.0...HEAD
[1.5.0]: https://github.com/phillarmonic/drun-vscode/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/phillarmonic/drun-vscode/compare/v1.2.0...v1.4.0

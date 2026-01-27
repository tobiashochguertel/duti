# Changelog

All notable changes to this fork of duti are documented in this file.

## [1.0.1-fork] - 2026-01-27

### Fixed
- Install/uninstall tasks now use consistent ~/go/bin location by default
- Added INSTALL_DIR variable to allow customizable install location
- Fixed PATH detection for install directory warnings

## [1.0.0-fork] - 2026-01-27

### Added
- Comprehensive Taskfile.yml for project maintenance
- Support for macOS 14 (darwin23)
- Support for macOS 15 (darwin25)
- Forward compatibility for future macOS versions through wildcard pattern matching
- This CHANGELOG file

### Changed
- Updated `aclocal.m4` to recognize newer darwin versions
- Updated README to document fork changes

### Fixed
- **Build compatibility with macOS 15**: The project now successfully compiles on macOS 15 (darwin25.1.0) without configuration errors

## Fork Information

This is a fork of [moretension/duti](https://github.com/moretension/duti) that adds support for the latest macOS versions.

### Upstream Repository
- **Original Author**: Andrew Mortensen
- **Upstream Repository**: https://github.com/moretension/duti

### Fork Maintainer
- **Name**: Tobias Hochgürtel
- **Fork Repository**: https://github.com/tobiashochguertel/duti

### Contributing Back
A pull request with these changes has been submitted to the upstream repository:
- **PR**: [Add support for macOS 14, 15, and future darwin versions](https://github.com/moretension/duti/pull/64)

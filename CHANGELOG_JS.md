# Changelog JS
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] - 2026-12-09

### Removed
- All runtime dependencies (`codelyzer`, `jest`, `jest-preset-angular`, `jest-zone-patch`, `lint-staged`, `prettier`, `rimraf`, `rollup`, `sass-lint`, `sorcery`, `tslint`, `tslint-config-prettier`). `reyesoft-ci` now ships only shared configs and scripts; each project installs the tools it uses. This drops vulnerable transitive packages (`shelljs`, `minimist`, `merge`, `node-notifier`).
- TSLint rules (`js/rules/tslint.json`), replaced by ESLint rules (`js/rules/.eslintrc.json`).

### Changed
- `prettier` is now an optional peer dependency.

## [1.1.2] - 2020-07-20

### Changed
- TSLint rules upgraded (https://github.com/mgechev/codelyzer/issues/791#issuecomment-474031004)

## [1.1.1] - 2020-04-20

### Added
- Add tslint-config-prettier

### Changed
- jest-preset-angular, lint-staged, prettier, rollup y tslint updagraded.

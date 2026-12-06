# Changelog

All notable changes to **FormFilla** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Manual semantic version bump GitHub Actions workflow (`.github/workflows/version-bump.yml`) keeping `package.json`, `package-lock.json`, and `manifest.json` in lockstep.
- Project governance and onboarding documentation: `DEVELOPER.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `CHANGELOG.md`.

## [0.1.2] - 2026-10-01

### Added
- Open-sourced core FormFilla engine under the MIT License and removed verification gates.
- Published Chrome Web Store release with privacy policy compliance (`PRIVACY.md`).
- Browser extension popup, options UI, theme presets, and build/packaging scripts.
- IndexedDB cross-origin file storage and improved nested label extraction.
- Platform adapters for Workday, Greenhouse, Lever, and generic HTML5 forms with Kuhn-Munkres bipartite matching.

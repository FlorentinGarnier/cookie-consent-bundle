# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Until 1.0.0, minor versions may contain breaking
changes.

## [Unreleased]

## [0.1.1] - 2026-12-03

### Fixed

- The titles of the banner and of the preferences are paragraphs instead of `h2` headings. The banner is rendered at
  the top of the page, so its headings came before the main heading of every page and broke its outline, which SEO
  audits report.

## [0.1.0] - 2026-11-12

### Added

- The banner, the preferences, the browser script and the records of atriametal/sylius-cookie-consent-plugin 0.1.1,
  for any Symfony application.
- `records.class` option, to store the records in an entity of the application.
- `channel_code_provider` option, to record the site or channel on which the visitor consented.
- Translations in English, French and German, worded for any site rather than for a shop.

[Unreleased]: https://github.com/FlorentinGarnier/cookie-consent-bundle/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/FlorentinGarnier/cookie-consent-bundle/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/FlorentinGarnier/cookie-consent-bundle/releases/tag/v0.1.0

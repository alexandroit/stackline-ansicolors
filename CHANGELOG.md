# Changelog

## 1.0.7 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 7).

## 1.0.6 - 2026-11-04

- Correct the current package version and installation examples in the published README.
- Reject stale README version claims in the packed artifact before npm publication.

## 1.0.5 - 2026-11-04

- Update development dependency overrides for current security fixes.
- Use patched Node.js tooling and validate release metadata against the package manifest.

All notable changes to `@stackline/ansicolors` are documented here.

## [Unreleased]

## [1.0.2] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


## [1.0.1] - 2026-08-26

### Added

- Public ANSI palette preview backed by the production browser bundle.
- Machine-readable documentation, crawler metadata, and a packaged example.
- Pinned CI, CodeQL, and immutable npm publication workflows.
- Documentation and production dependency audit release gates.

## [1.0.0] - 2026-08-26

### Added

- First Stackline compatibility release based on `ansicolors@0.3.2`.
- Accurate first-party TypeScript declarations for TypeScript 3.9 and newer.
- Native ESM default and named exports.
- Self-contained browser CommonJS, ESM, and global artifacts.
- Explicit package exports for root, historical deep entry, and metadata.
- CI, CodeQL, security policy, migration guide, and reproducible release gates.
- Full color matrix, differential, coercion, object-contract, packed-install,
  browser, type, and downstream Cardinal regression coverage.

### Preserved

- All 32 wrappers, ANSI sequences, JavaScript coercion behavior, exposed
  `open`/`close` maps, CommonJS object shape, and zero runtime dependencies.

### Security

- Production dependency audit surface remains empty.
- No CVE or GHSA is attributed to the upstream runtime.

[Unreleased]: https://github.com/alexandroit/stackline-ansicolors/compare/v1.0.2...HEAD
[1.0.1]: https://github.com/alexandroit/stackline-ansicolors/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/alexandroit/stackline-ansicolors/tree/v1.0.0

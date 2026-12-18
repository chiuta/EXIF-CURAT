# EXIF-CURAT — Metadata sanitizer and auditor: see and strip hidden data from files, memory-safe parsers, permissive licence.

**English** · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md)

<!-- p0-notice -->
> **PRE-ALPHA:** PRE-ALPHA: this project does NOT remove metadata completely. Only an early skeleton exists, and it handles JPEG only: it drops the Exif/XMP (APP1) and IPTC (APP13) segments, comments and trailing data, but keeps the ICC profile and every other segment (some of which can still carry identifying data). PNG, WebP, HEIC, TIFF, PDF, Office and video files are not handled, and the result is not verified by a re-scan. Do not use it to anonymise files: a false sense of safety is worse than no tool.

Version: 0.1.0-alpha.1 · Last updated: 2026-11-22

🌐 https://exif-curat.chiuta.ro

## Status

Early skeleton (pre-alpha): the workspace builds and the tests pass in CI. Every planned feature is an open task in `docs/issues/`.

## Build and test

```bash
cargo test --workspace
cargo run -p exif-curat-cli -- scan photo.jpg
```

## Contribute

Read `CONTRIBUTING.md`, pick a task labelled `good first issue` from `docs/issues/` and open a pull request. No contribution is too small: a table row, a test or a translation counts.

## Independent implementation

Written from public specifications and textbooks; no third-party source code is copied (see `CLEANROOM.md`).

## Calitate și securitate / Quality and security

Checked locally on 2026-12-18 with Rust 1.97.0 (stable):

- `cargo fmt --all --check` — passes
- `cargo clippy --workspace --all-targets -- -D warnings` — passes
- `cargo test --workspace` — passes
- `cargo audit` — passes (0 vulnerabilities), see "Audit dependențe / Dependency audit" below; Dependabot also watches Cargo and GitHub Actions dependencies weekly.

Report vulnerabilities privately, see [SECURITY.md](SECURITY.md).

## Audit dependențe / Dependency audit

Checked on 2026-12-18 with `cargo audit` 0.23.0 against the RustSec advisory database (1662 advisories, `advisory-db` commit `d1dd20e`):

- `cargo audit -f Cargo.lock` — **0 vulnerabilities, 0 warnings** (exit code 0).
- 2 crates scanned: the workspace's own `exif-curat-core` and `exif-curat-cli`. `Cargo.lock` holds no crates.io or git dependencies, so there was nothing to update (`cargo update` was not needed) and no major upgrade is pending.
- The result covers the current `Cargo.lock` only: re-run `cargo audit -f Cargo.lock` whenever a dependency is added or updated.

## License

Apache-2.0 — Copyright (c) 2026 Alexandru-Ionuț Chiuță (Alexio).

## Support

Trade-free: no tracking, no ads. If it is useful, you can support the author: https://buymeacoffee.com/echo.of.the.strings

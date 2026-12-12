# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

### Added
- Presentation page: canonical address, Open Graph address/site/locale, `twitter:card`, referrer policy, a longer meta description and a `SoftwareApplication` JSON-LD block; `robots.txt` and `sitemap.xml`.

### Fixed
- The presentation page (`index.html`) ran without its own script: the page script had changed but its SHA-256 hash in the Content-Security-Policy `<meta>` had not, so browsers refused to run it (no language switch, no theme switch, no task list). The hash matches the script again.
- `scripts/sync-version.py` writes the version inside that script: it now recomputes the Content-Security-Policy hashes of the page after stamping (and `--check` reports a stale hash), so the next version bump cannot switch the page script off again.

### Security
- `scan` and `strip` now walk the whole JPEG, not only the part before the first scan: comment, Exif/XMP and IPTC segments placed between the scans of a multi-scan (progressive) file were neither reported nor removed, and bytes appended after the end-of-image marker were copied to the output while `scan` answered "no metadata segments". Trailing bytes are reported as `Trailing` and dropped by `strip`. Still kept, as documented: APP2 (ICC, also MPF), JFIF/JFXX (APP0) and the other application segments (APP3–APP12, APP14, APP15; C2PA is task 10).

### Added
- Workspace skeleton (0.1.0-alpha.1): `exif-curat-core` with a tested starting module, `exif-curat-cli`, CI, contributor documents and the first ten tasks (`docs/issues/`).

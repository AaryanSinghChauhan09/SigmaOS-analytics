# Changelog

## Unreleased

### Fixed

- duration_since(UNIX_EPOCH).unwrap() -> unwrap_or_default (pre-epoch clock safety) (2026-12-08, `07e4cfe`)

### Changed

- satisfy clippy -D warnings gate (2026-12-07, `d6b0d00`)
- remove committed wiki.git bare clones (wiki lives on GitHub) (2026-11-21, `01f6e57`)

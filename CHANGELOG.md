## 0.9.1
### Added
- Added Minilib.Encoding.BitString.
- Added Minilib.Text.Bin.
### Changed
- Incorporated `TEST[...]` syntax for some tests.

## 0.9.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.7.0. Depends on minilib-common@0.16.0.

## 0.8.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.6.0. Depends on minilib-common@0.15.0.
- Minilib.Encoding.Base64: Moved the documentation regarding the algorithm from module comments to internal comments.
- Reorganized imports using `fix edit explicit-import`.

## 0.7.2
### Changed
- Added indirect dependencies.

## 0.7.1
### Changed
- Merged PR#3 (thanks to tttmmmyyyy san).
  - Minilib.Encoding.Base64: Greatly optimized.

## 0.7.0
### Changed
- Merged PR#2 (thanks to tttmmmyyyy san).
  - Migrate to the unboxed-Array standard library.
  - fixproj.toml: Bumped `fix_version` to 1.5.0.
- Upgraded to minilib-common@0.14.0.

## 0.6.4
### Added
- Minilib.Encoding.Binary: Added `ByteBuffer::@size`.
### Changed
- Upgraded to minilib-common@0.13.2.
- Modified some code to remove the deprecation warnings.

## 0.6.2
### Changed
- Utilized minilib-common@0.13.0.

## 0.6.1
### Changed
- Utilized minilib-common@0.12.3.
### Fixed
- Fixed and added some testcases.

## 0.6.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.3.0. Depends on minilib-common@0.12.0.
### Added
- Added CHANGELOG.md.

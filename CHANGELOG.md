# Changelog

All notable changes to `typed_path` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- Initial pure Blood `v0.0.26` release (`caps: []`, `0 unsafe`, `0` external dependencies,
  freestanding `wasm32-unknown-unknown` compatible) targeting exact behavioral parity
  with `typed-path 0.13.0`.
- `errors.blood`: Unix & Windows path constants (including `WINDOWS_RESERVED_DEVICE_NAMES`),
  `PathType`, `StripPrefixError`, `CheckedPathError`, `ParseError`, and `PathError`.
- `simd.blood`: `std.simd.u8x32`/`u8x16` forward/reverse single- and dual-separator scanners,
  NUL and Windows disallowed-byte scanners, compile-time LUTs (`WIN_DISALLOWED_LUT` and
  drive-letter classification), `is_reserved_windows_device_name`, and `rsplit_file_at_dot`.
- `unix.blood`: `UnixPath`, `UnixPathBuf`, `UnixComponent`, bidirectional zero-alloc
  `UnixComponents`, `UnixAncestors`, `parent`/`ancestors`/`file_name`/`file_stem`/`extension`,
  `strip_prefix`/`starts_with`/`ends_with`, `join`/`join_into`/`join_checked`/`join_checked_into`,
  `normalize`/`normalize_into`/`normalize_into_slice`, `with_file_name`/`with_extension`,
  `is_valid`, `with_windows_encoding`/`to_windows`, `absolutize`, `relative_to`, and
  `std.Eq`/`std.Ord`/`std.Hash`/`std.Show`/`std.Default` implementations.
- `windows.blood`: `WindowsPath`, `WindowsPathBuf`, all 6 `WindowsPrefix` variants
  (`Verbatim`, `VerbatimUNC`, `VerbatimDisk`, `DeviceNS`, `UNC`, `Disk`),
  `WindowsPrefixComponent`, `WindowsComponent`, 48-byte `@derive(Copy)` bidirectional
  `WindowsComponents` with exact verbatim `\\?\` non-normalization and separator rules,
  `WindowsAncestors`, exact `is_absolute`/`has_root`/`push`/`push_checked`/`normalize`,
  `is_valid`/`is_valid_strict`, `with_unix_encoding`/`to_unix`, `absolutize`, `relative_to`,
  and standard trait implementations.
- `typed.blood`: `TypedPath`, `TypedPathBuf`, `TypedComponent`, `TypedComponents`,
  `TypedAncestors`, `detect_path_type`, `Utf8UnixPath`/`Utf8UnixPathBuf`,
  `Utf8WindowsPath`/`Utf8WindowsPathBuf`, `Utf8TypedPath`/`Utf8TypedPathBuf`, and
  top-level `absolutize`/`relative_to`.
- Comprehensive test suites (`unix_tests.blood`, `windows_tests.blood`,
  `typed_utf8_tests.blood`, `budget_property_tests.blood`) covering all upstream
  `typed-path 0.13.0` pure unit tests, `@budget(max_heap_allocs: 0)` proofs across hot paths,
  and `std.Tape` property/fuzz tests (normalize idempotence, forward/reverse iterator
  symmetry, `join_checked` non-escape invariant, and hostile-byte resilience).

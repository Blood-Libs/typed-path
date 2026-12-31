# NOTICE

`typed_path` is an independent, clean-room pure Blood (`v0.0.26`) implementation
of Unix and Windows typed path parsing, Windows prefix classification, lexical
normalization, path-traversal-checked joins, cross-encoding conversion, and
zero-allocation bidirectional component iteration targeting exact behavioral
parity with `typed-path 0.13.0`.

## Upstream Reference Studied

- **Rust Reference Crate:** `typed-path` `0.13.0`
  - **Repository:** <https://github.com/chipsenkbeil/typed-path>
  - **Crates.io `typed-path 0.13.0` VCS SHA-1 (`.cargo_vcs_info.json`):** `93554f5a6a79a5d98c446fff724967f83cd72b91` (`path_in_vcs: ""`)
  - **Original License:** MIT OR Apache-2.0
  - **Original Author:** Chip Senkbeil <chip@senkbeil.org> and contributors

## Implemented Scope

- **Constants & Error Types (`errors.blood`):**
  Unix & Windows separator and component constants, `WINDOWS_RESERVED_DEVICE_NAMES`,
  `PathType`, `StripPrefixError`, `CheckedPathError` (`InvalidFilename`,
  `PathTraversalAttack`, `UnexpectedPrefix`, `UnexpectedRoot`), `ParseError`,
  and `PathError`.
- **SIMD Byte Scanners & Filename Helpers (`simd.blood`):**
  `std.simd.u8x32`/`u8x16` forward/reverse single- and dual-separator scanners,
  NUL and Windows disallowed-byte scanners, compile-time LUTs (`WIN_DISALLOWED_LUT`,
  drive-letter validation), `is_reserved_windows_device_name`, and exact dotfile
  splitting (`rsplit_file_at_dot`).
- **Unix Paths (`unix.blood`):**
  `UnixPath`, `UnixPathBuf`, `UnixComponent`, bidirectional zero-alloc
  `UnixComponents`, `UnixAncestors`, `is_absolute`, `is_relative`, `has_root`,
  `parent`, `ancestors`, `file_name`, `file_stem`, `extension`, `strip_prefix`,
  `starts_with`, `ends_with`, `join`, `join_into`, `join_checked`,
  `join_checked_into`, `normalize`, `normalize_into`, `normalize_into_slice`,
  `with_file_name`, `with_extension`, `is_valid`, `with_windows_encoding` /
  `to_windows`, `absolutize`, and `relative_to`.
- **Windows Paths (`windows.blood`):**
  `WindowsPath`, `WindowsPathBuf`, all 6 `WindowsPrefix` variants (`Verbatim`,
  `VerbatimUNC`, `VerbatimDisk`, `DeviceNS`, `UNC`, `Disk`),
  `WindowsPrefixComponent`, `WindowsComponent`, bidirectional zero-alloc
  `WindowsComponents` (with exact verbatim `\\?\` non-normalization and primary
  vs. alternate separator rules), `WindowsAncestors`, exact `is_absolute` /
  `has_root` / `push` / `push_checked` / `normalize` / `is_valid` /
  `is_valid_strict`, `with_unix_encoding` / `to_unix`, `absolutize`, and
  `relative_to`.
- **Runtime-Dispatched & UTF-8 Paths (`typed.blood`):**
  `TypedPath`, `TypedPathBuf`, `TypedComponent`, `TypedComponents`,
  `TypedAncestors`, `detect_path_type`, `Utf8UnixPath` / `Utf8UnixPathBuf`,
  `Utf8WindowsPath` / `Utf8WindowsPathBuf`, `Utf8TypedPath` /
  `Utf8TypedPathBuf`, and top-level `absolutize` / `relative_to`.

This repository contains no source code copied verbatim from any upstream Rust
crate; all Blood source files are original implementations written in Blood
`v0.0.26` and licensed under the MIT License (see `LICENSE`).

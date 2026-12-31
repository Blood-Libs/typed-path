# typed_path

A pure **Blood `v0.0.26`** library for platform-independent Unix and Windows path parsing, prefix classification, lexical normalization, traversal-checked joins, and cross-encoding conversion targeting exact behavioral parity with [`typed-path 0.13.0`](https://github.com/chipsenkbeil/typed-path).

- **100% Pure Blood:** `caps: []`, `0 unsafe`, `0 extern service`, `0` external dependencies.
- **Freestanding `wasm32-unknown-unknown` ready:** zero OS filesystem or process-CWD syscalls; `absolutize(path, cwd)` and `relative_to(from, to)` take explicit paths deterministically.
- **Exact `typed-path 0.13.0` parity:** reproduces Unix and Windows bidirectional component iterators, all 6 Windows prefix forms (`Disk`, `UNC`, `Verbatim`, `VerbatimUNC`, `VerbatimDisk`, `DeviceNS`), verbatim `\\?\` non-normalization rules, dotfile `file_stem`/`extension` semantics, `join` replacement semantics, `join_checked` traversal guards, `strip_prefix`/`starts_with`/`ends_with`, lexical `normalize`, and `with_windows_encoding`/`with_unix_encoding` conversions.
- **SIMD & Zero-Allocation Fast Paths:** `std.simd.u8x32`/`u8x16` scanning for separators, NUL bytes, and Windows disallowed filename characters, plus `@budget(max_heap_allocs: 0)`-proven iteration, prefix parsing, metadata extraction, validity checks, and reusable-buffer `normalize_into` / `join_into` / `join_checked_into`.

## Installation

Add `typed_path` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep {
            name: "typed_path"
            source: .Git { url: "https://github.com/Blood-Libs/typed_path.git", tag: "v0.1.0" }
            caps: []
        }
    ]
}
```

Then lock dependencies:

```sh
blood pkg lock
```

## Quick Start

### Unix paths

```blood
let p: typed_path.UnixPath = typed_path.UnixPath.from_str("/workspace/app//src/./../lib/archive.tar.gz")

assert p.is_absolute()
assert std.bytes.eq(p.file_name() ?? b"", b"archive.tar.gz")
assert std.bytes.eq(p.file_stem() ?? b"", b"archive.tar")
assert std.bytes.eq(p.extension() ?? b"", b"gz")

let norm: typed_path.UnixPathBuf = p.normalize()
assert std.bytes.eq(norm.as_bytes(), b"/workspace/app/lib/archive.tar.gz")

let rel: typed_path.UnixPath = p.strip_prefix(typed_path.UnixPath.from_str("/workspace"))?
assert std.bytes.eq(rel.as_bytes(), b"app//src/./../lib/archive.tar.gz")
```

### Safe untrusted joins (`join_checked`)

```blood
let base: typed_path.UnixPath = typed_path.UnixPath.from_str("/srv/uploads")

// Safe relative subpaths succeed:
let safe: typed_path.UnixPathBuf = base.join_checked(typed_path.UnixPath.from_str("2026/a/../report.pdf"))?
assert std.bytes.eq(safe.as_bytes(), b"/srv/uploads/2026/a/../report.pdf")

// Traversal escapes, absolute replacements, and NUL bytes fail with typed CheckedPathError:
assert (try base.join_checked(typed_path.UnixPath.from_str("../../etc/passwd"))) is .Err(.PathTraversalAttack)
assert (try base.join_checked(typed_path.UnixPath.from_str("/etc/shadow"))) is .Err(.UnexpectedRoot)
assert (try base.join_checked(typed_path.UnixPath.new(b"bad\0name"))) is .Err(.InvalidFilename)
```

### Windows paths & all 6 prefix kinds

```blood
let unc: typed_path.WindowsPath = typed_path.WindowsPath.from_str("\\\\?\\UNC\\fileserver\\releases\\v1\\app.exe")
assert unc.is_absolute()

let comps: typed_path.WindowsComponents = unc.components()
match comps.next() {
    .Some(.Prefix(pref)) => match pref.kind() {
        .VerbatimUNC { server, share } => {
            assert std.bytes.eq(server, b"fileserver")
            assert std.bytes.eq(share, b"releases")
        },
        _ => assert false,
    },
    _ => assert false,
}

// Verbatim `\\?\` disables `/` splitting and `.` skipping during iteration:
let verb: typed_path.WindowsPath = typed_path.WindowsPath.from_str("\\\\?\\pictures\\.\\a/b\\cat.png")
assert !verb.is_valid() // normal segment "a/b" contains '/'

// Cross-encoding conversion:
let ux: typed_path.UnixPathBuf = typed_path.WindowsPath.from_str("C:\\tmp\\foo.txt").with_unix_encoding()
assert std.bytes.eq(ux.as_bytes(), b"/tmp/foo.txt")
```

### Runtime-dispatched `TypedPath` & UTF-8 wrappers

```blood
let dyn_p: typed_path.TypedPath = typed_path.TypedPath.derive(b"C:\\Users\\alice\\notes.md")
assert dyn_p.is_windows()

let utf8_p: typed_path.Utf8UnixPath = typed_path.Utf8UnixPath.new("/var/log/app.log")
assert utf8_p.file_stem() == .Some("app")
assert utf8_p.extension() == .Some("log")

// Pure absolutize & relative_to without OS CWD access:
let abs: typed_path.UnixPathBuf = typed_path.UnixPath.from_str("src/../lib/mod.blood")
    .absolutize(typed_path.UnixPath.from_str("/workspace/pkg"))?
assert std.bytes.eq(abs.as_bytes(), b"/workspace/pkg/lib/mod.blood")

let diff: typed_path.UnixPathBuf = typed_path.UnixPath.from_str("/a/b/c")
    .relative_to(typed_path.UnixPath.from_str("/a/d/e.txt"))?
assert std.bytes.eq(diff.as_bytes(), b"../../d/e.txt")
```

### Zero-allocation hot paths (`@budget(max_heap_allocs: 0)`)

```blood
// Reusable buffer avoids per-path heap allocations across batches:
let scratch: std.bytes.Bytes = std.bytes.Bytes.with_capacity(512u64)
let p: typed_path.UnixPath = typed_path.UnixPath.from_str("/a/b//c/../d/file.txt")
p.normalize_into(mut scratch)
assert std.bytes.eq(scratch.view_of(), b"/a/b/d/file.txt")

// Stack-only slice normalization (0 heap allocations):
let fixed: [u8; 128] = [0u8; 128]
let written: u64 = p.normalize_into_slice(mut fixed)?
assert std.bytes.eq(fixed[0u64..written], b"/a/b/d/file.txt")
```

## Parity Coverage vs. `typed-path 0.13.0`

| Feature | Status | Notes |
|---|---|---|
| `UnixPath` / `UnixPathBuf` / `UnixComponent` / `UnixComponents` | Full parity | Bidirectional `next` / `next_back`, `as_bytes`, `as_path` |
| `WindowsPath` / `WindowsPathBuf` / `WindowsComponent` / `WindowsComponents` | Full parity | All 6 `WindowsPrefix` variants, verbatim `\\?\` non-normalization, `/` vs `\` |
| `is_absolute` / `is_relative` / `has_root` / `has_physical_root` / `has_implicit_root` | Full parity | Exact UNC share and Disk vs. VerbatimDisk rules |
| `parent` / `ancestors` / `file_name` / `file_stem` / `extension` | Full parity | Exact dotfile handling (`.bashrc`, `..`, `foo.tar.gz`, `trailing.`) |
| `with_file_name` / `with_extension` / `set_file_name` / `set_extension` | Full parity | Discards trailing separators/curdir alongside old extension |
| `strip_prefix` / `starts_with` / `ends_with` | Full parity | Whole-component matching on raw component bytes |
| `join` / `push` / `pop` | Full parity | Exact `typed-path 0.13.0` Windows verbatim/prefix/root push rules |
| `join_checked` / `push_checked` (`CheckedPathError`) | Full parity | Rejects `InvalidFilename`, `PathTraversalAttack`, `UnexpectedPrefix`, `UnexpectedRoot` |
| `normalize` / `normalize_into` / `normalize_into_slice` | Full parity | 128-component inline stack fast path + arbitrary-depth spillover |
| `with_unix_encoding` / `with_windows_encoding` (+ `_checked`, `_into`) | Full parity | Exact component-rebuild cross-encoding behavior |
| `is_valid` + `is_valid_strict` / `is_reserved_windows_device_name` | Full parity + ext | `is_valid` matches `0.13.0`; `is_valid_strict` adds DOS device-name checks |
| `TypedPath` / `TypedPathBuf` / `PathType` / `detect_path_type` | Full parity | Runtime Unix/Windows dispatch and `derive` |
| `Utf8UnixPath` / `Utf8WindowsPath` / `Utf8TypedPath` (+ `*Buf`) | Full parity | Zero-copy `view str` wrappers with UTF-8 validation |
| `absolutize(path, cwd)` / `relative_to(from, to)` | Pure extension | Deterministic without OS `current_dir()` syscalls |
| `std.Eq` / `std.Ord` / `std.Hash` / `std.Show` / `std.Default` | Full parity | Component-wise equality, ordering, and hashing |

## Known Limitations

- Process-CWD-based `Path::absolutize()` (which reads the OS current working directory via `std::env::current_dir`) and `std::path::Path` OS conversions are intentionally excluded from this `caps: []` core so it remains 100% pure and `wasm32-unknown-unknown` freestanding. Callers supply an explicit `cwd` to `absolutize(cwd)`.
- `WindowsPath.is_valid()` intentionally matches `typed-path 0.13.0` by checking `WINDOWS_DISALLOWED_FILENAME_BYTES` (`\ / : ? * " > < | \0`); callers who also want to reject reserved Windows device names (`CON`, `PRN`, `AUX`, `NUL`, `COM0`–`COM9`, `LPT0`–`LPT9`) can use `WindowsPath.is_valid_strict()` or `is_reserved_windows_device_name()`.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

## License & Credits

Licensed under the **MIT License** (see [LICENSE](LICENSE)).
See [NOTICE.md](NOTICE.md) for upstream `chipsenkbeil/typed-path 0.13.0` attribution.

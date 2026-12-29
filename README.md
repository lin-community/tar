# tar

English | [简体中文](README.zh-CN.md)

Pure-Lin POSIX.1-1988 `ustar` and GNU/PAX-compatible tar archive reader, writer, and safe filesystem extractor for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Pure Lin, Native 0.22.0 APIs**: Pure Lin built on Lin's standard library (`std.fs`, `std.io`, `std.os`, `std.rand.Bytes`, `std.strings`, `std.time`) and `core.simd.U8x16` / `core.mem` / `core.bits`, with the pure-Lin `lin-community/bytes` package (`>=0.3.1`) used only by test fixtures. No FFI required.
- **Zero-Alloc & Zero-Copy APIs (`0.2.3`)**: `EncodeInto(entries, dst)` appends directly into a reusable `List[U8]` (`0 B / 0 allocs/op`) with atomic rollback on error; `DecodeSlice` / `DecodeSliceWithLimits` decode directly from borrowed `Slice[U8]`; and `TarSliceReader` streams `TarSliceEntry` views whose `data: Slice[U8]` borrows directly from the archive buffer with zero payload copies.
- **Structured `TarError` API (`0.2.0`)**: `Encode`, `Decode`, `WriteArchive`, `ReadArchive`, and `ExtractToDir` directly return `! TarError` with `TarErrorKind` (`InvalidInput`, `Truncated`, `InvalidHeader`, `InvalidChecksum`, `UnsafePath`, `LimitExceeded`, `Io`). Both `TarErrorKind` and `TarError` implement `Eq` and `ToString`. `EncodeChecked`, `DecodeChecked`, and `ExtractToDirChecked` remain as thin compatibility aliases.
- **Streaming `std.io` Wrappers**: `TarReader[R]` and `TarWriter[W]` enforce `IsSafePath` and configurable `TarLimits` (`maxArchiveBytes`, `maxEntries`).
- **POSIX.1-1988 `ustar` Binary Encoder (`Encode`)**: Builds standard 512-byte header blocks (`ustar\0` version `00`), octal and GNU base-256 numeric fields, unsigned header checksums, 512-byte payload padding, and two 512-byte EOF zero blocks.
- **Automatic Long Path & Link Handling**: Splits paths `> 100` bytes across `ustar` `prefix[155]` + `name[100]` when possible, and automatically falls back to GNU `././@LongLink` (`'L'` / `'K'`) extended headers for paths `> 255` bytes, unsplittable filenames, or long symlink targets.
- **GNU, PAX & Legacy Decoder (`Decode`)**: Validates 512-byte header checksums (accepting both standard unsigned and legacy signed tar checksums), resolves `ustar` `prefix`, GNU `'L'`/`'K'` long name/link headers, and POSIX.1-2001 PAX `'x'`/`'g'` extended headers (`path`, `linkpath`, `size`, `uid`, `gid`, `mtime`, `uname`, `gname`), validates PAX record lengths and `size` overrides (rejecting malformed, negative, fractional, or overflowing sizes and unknown keys are ignored), stops cleanly on consecutive zero blocks, and rejects truncated payloads.
- **Tar-Slip & Symlink Escape Protection**: `IsSafePath` and `ExtractToDir` perform pre-flight validation rejecting empty paths, NUL bytes, leading `/`, backslashes, Windows drive prefixes (`C:`), any `..` segment, unsupported hardlink (`'1'`) entries, and symlinks or symlink chains escaping `destDir`. Extraction additionally uses `fs.Lstat` to reject symlink destination directories, pre-existing symlink path components, symlink overwrite targets, and file/directory type conflicts before writing.
- **Filesystem Helpers**: `WriteArchive`, `ReadArchive`, and `ExtractToDir` operating directly on raw binary `List[U8]` payloads (safe for `0x00..0xFF` bytes). `WriteArchive` writes to a unique temporary file in the destination directory and atomically renames it into place, cleaning up the temporary file on failure and leaving any existing destination untouched if encoding or writing fails.

## Performance & Benchmarks

- **SIMD & 64-bit SWAR Header Engine (`0.2.3`)**: `IsZeroBlockPtr` checks 512-byte EOF blocks using 64-byte unrolled `core.simd.U8x16`; `ScanNulPtr` and `ContainsNulSimd` use `core.simd.U8x16.EqMask` + `TrailingZeros32`; `SumBlock512Swar` computes 512-byte header checksums via branchless 4x unrolled 64-bit SWAR (`core.mem.ReadUnaligned[U64]`) with lazy signed-checksum fallback only when high bits are set.
- **Zero-Alloc Encode & Zero-Copy Scan**: `Encode` / `EncodeInto` format headers onto a 512-byte stack `Array[U8, 512]` via `@NoGC` raw-pointer helpers and pre-reserve the exact archive size once (`0 B / 0 allocs/op` for `EncodeInto`). `TarSliceReader` lazily allocates PAX maps only when PAX headers are present, interns repeated `uname`/`gname` strings, and yields zero-copy `Slice[U8]` payload views.
- **Benchmarks** (Apple M6, `Lin 0.22.0-rc.1 --opt speed` vs Go `1.27.5` `archive/tar` & Python `3.15.2` `tarfile`):

| Benchmark | `tar 0.2.2` | `tar 0.2.3` | Speedup | Go `1.27.5` | Python `3.15.2` |
|---|---:|---:|---:|---:|---:|
| `encode_16x4k` (`lin bench`) | 21.1 us (3.30 GB/s) | 11.2 us (6.20 GB/s) | 1.88x | — | — |
| `encode_into_16x4k` (`0 allocs`) | — | **7.4 us (9.39 GB/s)** | **2.85x** | — | — |
| `decode_16x4k` (`lin bench`) | 27.9 us (2.50 GB/s) | 17.5 us (3.98 GB/s) | 1.59x | — | — |
| `slice_scan_16x4k` (zero-copy) | — | **7.7 us (9.03 GB/s)** | **3.62x** | — | — |
| 1 MiB (`256x4KiB`) Encode / `EncodeInto` | 287.5 us (3.92 GB/s) | 188.8 / **113.7 us (9.91 GB/s)** | 1.52x / **2.53x** | 150.6 us (7.48 GB/s) | 1,902.0 us (596 MB/s) |
| 1 MiB (`256x4KiB`) Decode / `TarSliceReader` | 486.0 us (2.32 GB/s) | 269.1 / **122.7 us (9.17 GB/s)** | 1.81x / **3.96x** | 292.5 / 226.9 us | 1,536.1 us (738 MB/s) |
| Dense (`1000x512B`) Encode / `EncodeInto` | 752.1 us (1.30 GB/s) | 444.6 / **417.0 us (2.34 GB/s)** | 1.69x / **1.80x** | 431.6 us (2.27 GB/s) | 7,400.4 us (133 MB/s) |
| Dense (`1000x512B`) Decode / `TarSliceReader` | 1,757.1 us (556 MB/s) | 853.6 / **495.9 us (1.97 GB/s)** | 2.06x / **3.54x** | 938.5 / 885.2 us | 6,000.2 us (164 MB/s) |

- Extraction validates every target component with `fs.Lstat`; empty inputs, truncation, oversized declared sizes, malformed headers/PAX records, traversal paths, and symlink escapes are rejected before filesystem mutation. Run benchmarks with `lin bench --opt speed --samples 5 --time 200ms`.

## Installation

```toml
[dependencies]
"lin-community/tar" = "0.2.3"
```

Requires Lin `>=0.22.0`.

```bash
lin fetch
```

## Usage

```lin
import tar

pub fun Main() -> I64 {
	let rawBytes: List[U8] = [0x00 as U8, 0x89 as U8, 0x50 as U8, 0x4e as U8, 0x47 as U8, 0xff as U8]
	let entries: List[tar.Entry] = [
		tar.Entry.Dir("app"),
		tar.Entry.File("app/hello.txt", "Hello from pure-Lin tar!\n"),
		tar.Entry.Bytes("app/header.bin", rawBytes, 0o600),
		tar.Entry.Symlink("app/latest.txt", "hello.txt"),
	]

	// In-memory POSIX ustar encoding & decoding
	let archiveBytes = match tar.Encode(entries) {
		.Ok(b) => b
		.Err(_) => return 1
	}

	let decoded = match tar.Decode(archiveBytes) {
		.Ok(list) => list
		.Err(_) => return 1
	}

	for entry in decoded {
		if tar.IsSafePath(entry.path) {
			Println("${entry.kind} ${entry.path} (${entry.Size()} bytes)")
		}
	}

	// Write archive to disk and safely extract into a target directory
	if let .Err(_) = tar.WriteArchive("demo-app.tar", entries) {
		return 1
	}
	if let .Err(_) = tar.ExtractToDir(archiveBytes, "demo-app-extracted") {
		return 1
	}
	0
}
```

## License

Apache-2.0

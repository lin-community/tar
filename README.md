# tar

English | [简体中文](README.zh-CN.md)

Pure-Lin POSIX.1-1988 `ustar` and GNU/PAX-compatible tar archive reader, writer, and safe filesystem extractor for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Pure Lin, Native 0.22.0 APIs**: Pure Lin built on Lin's standard library (`std.fs`, `std.io`, `std.os`, `std.rand.Bytes`, `std.strings`, `std.time`), with the pure-Lin `lin-community/bytes` package (`>=0.3.1`) used only by test fixtures. Production paths use native `List`/`Slice` bulk appends, `Slice[U8]` equality, `String.FromBytes`, and `@NoGC` pure block/checksum/field helpers. No FFI required.
- **Structured `TarError` API (`0.2.0`)**: `Encode`, `Decode`, `WriteArchive`, `ReadArchive`, and `ExtractToDir` directly return `! TarError` with `TarErrorKind` (`InvalidInput`, `Truncated`, `InvalidHeader`, `InvalidChecksum`, `UnsafePath`, `LimitExceeded`, `Io`). Both `TarErrorKind` and `TarError` implement `Eq` and `ToString`. `EncodeChecked`, `DecodeChecked`, and `ExtractToDirChecked` remain as thin compatibility aliases.
- **Streaming `std.io` Wrappers**: `TarReader[R]` and `TarWriter[W]` enforce `IsSafePath` and configurable `TarLimits` (`maxArchiveBytes`, `maxEntries`).
- **POSIX.1-1988 `ustar` Binary Encoder (`Encode`)**: Builds standard 512-byte header blocks (`ustar\0` version `00`), octal and GNU base-256 numeric fields, unsigned header checksums, 512-byte payload padding, and two 512-byte EOF zero blocks.
- **Automatic Long Path & Link Handling**: Splits paths `> 100` bytes across `ustar` `prefix[155]` + `name[100]` when possible, and automatically falls back to GNU `././@LongLink` (`'L'` / `'K'`) extended headers for paths `> 255` bytes, unsplittable filenames, or long symlink targets.
- **GNU, PAX & Legacy Decoder (`Decode`)**: Validates 512-byte header checksums (accepting both standard unsigned and legacy signed tar checksums), resolves `ustar` `prefix`, GNU `'L'`/`'K'` long name/link headers, and POSIX.1-2001 PAX `'x'`/`'g'` extended headers (`path`, `linkpath`, `size`, `uid`, `gid`, `mtime`, `uname`, `gname`), validates PAX record lengths and `size` overrides (rejecting malformed, negative, fractional, or overflowing sizes and unknown keys are ignored), stops cleanly on consecutive zero blocks, and rejects truncated payloads.
- **Tar-Slip & Symlink Escape Protection**: `IsSafePath` and `ExtractToDir` perform pre-flight validation rejecting empty paths, NUL bytes, leading `/`, backslashes, Windows drive prefixes (`C:`), any `..` segment, unsupported hardlink (`'1'`) entries, and symlinks or symlink chains escaping `destDir`. Extraction additionally uses `fs.Lstat` to reject symlink destination directories, pre-existing symlink path components, symlink overwrite targets, and file/directory type conflicts before writing.
- **Filesystem Helpers**: `WriteArchive`, `ReadArchive`, and `ExtractToDir` operating directly on raw binary `List[U8]` payloads (safe for `0x00..0xFF` bytes). `WriteArchive` writes to a unique temporary file in the destination directory and atomically renames it into place, cleaning up the temporary file on failure and leaving any existing destination untouched if encoding or writing fails.

## Performance Notes

- `Encode` computes the exact total archive size up front (`EstimateEncodedSize`) and preallocates the output with `List[U8].WithCapacity`, while reusing one 512-byte header buffer and one zero block across entries. Header blocks, payloads, and 512-byte padding are appended in bulk via `Reserve` + `AppendSlice`/`AppendAll`; no byte-at-a-time push loop remains on the encode hot path.
- `Decode` parses fixed header fields directly from `List[U8]` slices and converts non-empty strings with native `String.FromBytes`. GNU long-name/link and PAX metadata payloads are parsed in place without intermediate `List[U8]` copies, payload bytes are only materialized for regular entries, and `EqualBytes` uses native `Slice[U8]` value equality.
- Extraction validates every target component with `fs.Lstat`; empty inputs, truncation, oversized declared sizes, malformed headers/PAX records, traversal paths, and symlink escapes are rejected before filesystem mutation. Performance is covered by `src/tar_bench_test.lin` (`lin bench . --samples 5 --time 200ms`).

## Installation

```toml
[dependencies]
"lin-community/tar" = "0.2.1"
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

# tar

Pure-Lin POSIX.1-1988 `ustar` and GNU/PAX-compatible tar archive reader, writer, and safe filesystem extractor for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Zero Third-Party Dependencies; Pure Lin**: Pure Lin, depending only on the pure-Lin `lin-community/bytes` package for byte cloning/slicing/comparison helpers; built on Lin's standard library (`std.fs`, `std.os`, `std.rand`, `std.strings`, `std.time`). No FFI required.
- **POSIX.1-1988 `ustar` Binary Encoder (`Encode`)**: Builds standard 512-byte header blocks (`ustar\0` version `00`), octal and GNU base-256 numeric fields, unsigned header checksums, 512-byte payload padding, and two 512-byte EOF zero blocks.
- **Automatic Long Path & Link Handling**: Splits paths `> 100` bytes across `ustar` `prefix[155]` + `name[100]` when possible, and automatically falls back to GNU `././@LongLink` (`'L'` / `'K'`) extended headers for paths `> 255` bytes, unsplittable filenames, or long symlink targets.
- **GNU, PAX & Legacy Decoder (`Decode`)**: Validates 512-byte header checksums (accepting both standard unsigned and legacy signed tar checksums), resolves `ustar` `prefix`, GNU `'L'`/`'K'` long name/link headers, and POSIX.1-2001 PAX `'x'`/`'g'` extended headers (`path`, `linkpath`, `size`, `uid`, `gid`, `mtime`, `uname`, `gname`), validates PAX record lengths and `size` overrides (rejecting malformed, negative, fractional, or overflowing sizes and unknown keys are ignored), stops cleanly on consecutive zero blocks, and rejects truncated payloads.
- **Tar-Slip & Symlink Escape Protection**: `IsSafePath` and `ExtractToDir` perform pre-flight validation rejecting empty paths, NUL bytes, leading `/`, backslashes, Windows drive prefixes (`C:`), any `..` segment, and symlinks or symlink chains escaping `destDir`.
- **Filesystem Helpers**: `WriteArchive`, `ReadArchive`, and `ExtractToDir` operating directly on raw binary `List[U8]` payloads (safe for `0x00..0xFF` bytes). `WriteArchive` writes to a unique temporary file in the destination directory and atomically renames it into place, cleaning up the temporary file on failure and leaving any existing destination untouched if encoding or writing fails.

## Performance Notes

- `Encode` reuses a single 512-byte header buffer (`hdrBuf`) across entries. Payload and header block appends go through `AppendBytesAndPad512`/`AppendBlock`, which currently copy one byte at a time via `List.Push` because the standard `List[T]` has no reserve/preallocation or bulk-append API (tracked in workspace `LIN_ISSUES.md` `ISSUE-019`).
- Output bytes, 512-byte padding, GNU long-name headers, and ustar layout are exact and covered by tests/`@Bench` (`lin bench .`); helpers can switch to bulk copy internally later without changing the public API.

## Installation

```toml
[dependencies]
"lin-community/tar" = "0.1.6"
```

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
	if let .Err(_) = tar.WriteArchive("/tmp/demo-app.tar", entries) {
		return 1
	}
	if let .Err(_) = tar.ExtractToDir(archiveBytes, "/tmp/demo-app-extracted") {
		return 1
	}
	0
}
```

## License

Apache-2.0

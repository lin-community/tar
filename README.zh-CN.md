# tar

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin POSIX.1-1988 `ustar` 与 GNU/PAX 兼容 tar 归档读写器及安全文件系统解压库。

## 特性

- **纯 Lin 与原生 0.22.0 API**：基于 Lin 标准库（`std.fs`、`std.io`、`std.os`、`std.rand.Bytes`、`std.strings`、`std.time`）与 `core.simd.U8x16` / `core.mem` / `core.bits` 构建，纯 Lin 的 `lin-community/bytes`（`>=0.3.1`）仅用于测试固件，无需任何 FFI。
- **零分配编码与零拷贝流式扫描（`0.2.3`）**：`EncodeInto(entries, dst)` 直接追加写入可复用 `List[U8]`（`0 B / 0 allocs/op`）并在出错时原子回滚；`DecodeSlice` / `DecodeSliceWithLimits` 直接从借用 `Slice[U8]` 解码；`TarSliceReader` 按条目流式产出 `TarSliceEntry`，其 `data: Slice[U8]` 直接零拷贝借用输入归档缓冲。
- **结构化 `TarError` API（`0.2.0`+）**：`Encode`、`Decode`、`WriteArchive`、`ReadArchive` 与 `ExtractToDir` 直接返回 `! TarError`，包含 `TarErrorKind`（`InvalidInput`、`Truncated`、`InvalidHeader`、`InvalidChecksum`、`UnsafePath`、`LimitExceeded`、`Io`）。`TarErrorKind` 与 `TarError` 均实现 `Eq` 与 `ToString`。`EncodeChecked`、`DecodeChecked` 与 `ExtractToDirChecked` 作为轻量兼容别名保留。
- **流式 `std.io` 包装器**：`TarReader[R]` 与 `TarWriter[W]` 强制校验 `IsSafePath` 与可配置的 `TarLimits`（`maxArchiveBytes`、`maxEntries`）。
- **POSIX.1-1988 `ustar` 二进制编码器（`Encode`）**：生成标准 512 字节头块（`ustar\0` 版本 `00`）、八进制与 GNU base-256 数值字段、无符号头部校验和、512 字节载荷对齐填充，以及两个 512 字节 EOF 零块。
- **长路径与长链接自动处理**：路径超过 `100` 字节时优先拆分为 `ustar` `prefix[155]` + `name[100]`；对于超过 `255` 字节、无法拆分的文件名或超长符号链接目标，自动回退至 GNU `././@LongLink`（`'L'` / `'K'`）扩展头。
- **GNU、PAX 与旧版格式解码器（`Decode`）**：校验 512 字节头部校验和（同时兼容标准无符号与旧版有符号 tar 校验和），解析 `ustar` `prefix`、GNU `'L'`/`'K'` 长名称/链接头，以及 POSIX.1-2001 PAX `'x'`/`'g'` 扩展头（`path`、`linkpath`、`size`、`uid`、`gid`、`mtime`、`uname`、`gname`），严格校验 PAX 记录长度与 `size` 覆盖值（拒绝畸形、负数、小数或溢出的大小，忽略未知键），遇到连续零块安全停止，并拒绝截断载荷。
- **防 Tar-Slip 与符号链接逃逸**：`IsSafePath` 与 `ExtractToDir` 在写入前执行预检，拒绝空路径、NUL 字节、前导 `/`、反斜杠、Windows 盘符前缀（`C:`）、任何 `..` 路径段、不支持的硬链接（`'1'`）条目，以及逃逸出 `destDir` 的符号链接或符号链接链。解压过程同时通过 `fs.Lstat` 拒绝符号链接目标目录、已存在的符号链接路径组件、符号链接覆盖目标及文件/目录类型冲突。
- **文件系统辅助接口**：`WriteArchive`、`ReadArchive` 与 `ExtractToDir` 直接操作原始二进制 `List[U8]` 载荷（安全处理 `0x00..0xFF` 任意字节）。`WriteArchive` 先写入目标目录内的唯一临时文件再原子重命名覆盖，失败时自动清理临时文件，若编码或写入失败则原目标文件保持不受影响。

## 性能与基准测试

- **SIMD 与 64 位 SWAR 头块引擎（`0.2.3`）**：`IsZeroBlockPtr` 使用 64 字节展开的 `core.simd.U8x16` 检测 512 字节 EOF 零块；`ScanNulPtr` 与 `ContainsNulSimd` 使用 `core.simd.U8x16.EqMask` + `TrailingZeros32`；`SumBlock512Swar` 通过无分支 4 路展开 64 位 SWAR（`core.mem.ReadUnaligned[U64]`）计算 512 字节头校验和，仅在存在高位字节且无符号不匹配时才回退旧版有符号校验和。
- **零分配编码与零拷贝扫描**：`Encode` / `EncodeInto` 通过 `@NoGC` 原始指针在 512 字节栈 `Array[U8, 512]` 上原地构建头块并一次性 `Reserve` 目标容量（`EncodeInto` 达 `0 B / 0 allocs/op`）；`TarSliceReader` 仅在遇到 PAX 头时惰性分配映射表，复用重复的 `uname`/`gname` 字符串，并零拷贝产出载荷切片。
- **基准测试**（Apple M6，`Lin 0.22.0-rc.1 --opt speed` 对比 Go `1.27.5` `archive/tar` 与 Python `3.15.2` `tarfile`）：

| 基准项 | `tar 0.2.2` | `tar 0.2.3` | 加速比 | Go `1.27.5` | Python `3.15.2` |
|---|---:|---:|---:|---:|---:|
| `encode_16x4k`（`lin bench`） | 21.1 us (3.30 GB/s) | 11.2 us (6.20 GB/s) | 1.88x | — | — |
| `encode_into_16x4k`（`0 allocs`） | — | **7.4 us (9.39 GB/s)** | **2.85x** | — | — |
| `decode_16x4k`（`lin bench`） | 27.9 us (2.50 GB/s) | 17.5 us (3.98 GB/s) | 1.59x | — | — |
| `slice_scan_16x4k`（零拷贝） | — | **7.7 us (9.03 GB/s)** | **3.62x** | — | — |
| 1 MiB（`256x4KiB`）Encode / `EncodeInto` | 287.5 us (3.92 GB/s) | 188.8 / **113.7 us (9.91 GB/s)** | 1.52x / **2.53x** | 150.6 us (7.48 GB/s) | 1,902.0 us (596 MB/s) |
| 1 MiB（`256x4KiB`）Decode / `TarSliceReader` | 486.0 us (2.32 GB/s) | 269.1 / **122.7 us (9.17 GB/s)** | 1.81x / **3.96x** | 292.5 / 226.9 us | 1,536.1 us (738 MB/s) |
| 密集条目（`1000x512B`）Encode / `EncodeInto` | 752.1 us (1.30 GB/s) | 444.6 / **417.0 us (2.34 GB/s)** | 1.69x / **1.80x** | 431.6 us (2.27 GB/s) | 7,400.4 us (133 MB/s) |
| 密集条目（`1000x512B`）Decode / `TarSliceReader` | 1,757.1 us (556 MB/s) | 853.6 / **495.9 us (1.97 GB/s)** | 2.06x / **3.54x** | 938.5 / 885.2 us | 6,000.2 us (164 MB/s) |

- 解压对每个目标路径组件执行 `fs.Lstat` 校验；空输入、截断、超大声明尺寸、畸形头/PAX 记录、穿越路径与符号链接逃逸均在修改文件系统之前拒绝。运行 `lin bench --opt speed --samples 5 --time 200ms` 复现性能基准。

## 安装

```toml
[dependencies]
"lin-community/tar" = "0.2.3"
```

需要 Lin `>=0.22.0`。

```bash
lin fetch
```

## 使用示例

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

	// 内存 POSIX ustar 编码与解码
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

	// 写入磁盘并安全解压至目标目录
	if let .Err(_) = tar.WriteArchive("demo-app.tar", entries) {
		return 1
	}
	if let .Err(_) = tar.ExtractToDir(archiveBytes, "demo-app-extracted") {
		return 1
	}
	0
}
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。

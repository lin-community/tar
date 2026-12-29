# tar

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin POSIX.1-1988 `ustar` 与 GNU/PAX 兼容 tar 归档读写器及安全文件系统解压库。

## 特性

- **纯 Lin 与原生 0.22.0 API**：基于 Lin 标准库（`std.fs`、`std.io`、`std.os`、`std.rand.Bytes`、`std.strings`、`std.time`）构建，纯 Lin 的 `lin-community/bytes`（`>=0.3.1`）仅用于测试固件。生产路径使用原生 `List`/`Slice` 批量追加、`Slice[U8]` 相等性比较、`String.FromBytes` 以及标注 `@NoGC` 的纯块/校验和/字段辅助函数，无需任何 FFI。
- **结构化 `TarError` API（`0.2.0`+）**：`Encode`、`Decode`、`WriteArchive`、`ReadArchive` 与 `ExtractToDir` 直接返回 `! TarError`，包含 `TarErrorKind`（`InvalidInput`、`Truncated`、`InvalidHeader`、`InvalidChecksum`、`UnsafePath`、`LimitExceeded`、`Io`）。`TarErrorKind` 与 `TarError` 均实现 `Eq` 与 `ToString`。`EncodeChecked`、`DecodeChecked` 与 `ExtractToDirChecked` 作为轻量兼容别名保留。
- **流式 `std.io` 包装器**：`TarReader[R]` 与 `TarWriter[W]` 强制校验 `IsSafePath` 与可配置的 `TarLimits`（`maxArchiveBytes`、`maxEntries`）。
- **POSIX.1-1988 `ustar` 二进制编码器（`Encode`）**：生成标准 512 字节头块（`ustar\0` 版本 `00`）、八进制与 GNU base-256 数值字段、无符号头部校验和、512 字节载荷对齐填充，以及两个 512 字节 EOF 零块。
- **长路径与长链接自动处理**：路径超过 `100` 字节时优先拆分为 `ustar` `prefix[155]` + `name[100]`；对于超过 `255` 字节、无法拆分的文件名或超长符号链接目标，自动回退至 GNU `././@LongLink`（`'L'` / `'K'`）扩展头。
- **GNU、PAX 与旧版格式解码器（`Decode`）**：校验 512 字节头部校验和（同时兼容标准无符号与旧版有符号 tar 校验和），解析 `ustar` `prefix`、GNU `'L'`/`'K'` 长名称/链接头，以及 POSIX.1-2001 PAX `'x'`/`'g'` 扩展头（`path`、`linkpath`、`size`、`uid`、`gid`、`mtime`、`uname`、`gname`），严格校验 PAX 记录长度与 `size` 覆盖值（拒绝畸形、负数、小数或溢出的大小，忽略未知键），遇到连续零块安全停止，并拒绝截断载荷。
- **防 Tar-Slip 与符号链接逃逸**：`IsSafePath` 与 `ExtractToDir` 在写入前执行预检，拒绝空路径、NUL 字节、前导 `/`、反斜杠、Windows 盘符前缀（`C:`）、任何 `..` 路径段、不支持的硬链接（`'1'`）条目，以及逃逸出 `destDir` 的符号链接或符号链接链。解压过程同时通过 `fs.Lstat` 拒绝符号链接目标目录、已存在的符号链接路径组件、符号链接覆盖目标及文件/目录类型冲突。
- **文件系统辅助接口**：`WriteArchive`、`ReadArchive` 与 `ExtractToDir` 直接操作原始二进制 `List[U8]` 载荷（安全处理 `0x00..0xFF` 任意字节）。`WriteArchive` 先写入目标目录内的唯一临时文件再原子重命名覆盖，失败时自动清理临时文件，若编码或写入失败则原目标文件保持不受影响。

## 性能说明

- `Encode` 通过 `EstimateEncodedSize` 提前计算归档总字节数并以 `List[U8].WithCapacity` 预分配输出，同时在各条目间复用单个 512 字节头缓冲与单个零块。头块、载荷与 512 字节对齐填充均通过 `Reserve` + `AppendSlice`/`AppendAll` 批量追加，编码热路径无逐字节 push 循环。
- `Decode` 直接从 `List[U8]` 切片解析固定头部字段，非空字符串使用原生 `String.FromBytes` 转换。GNU 长名称/链接与 PAX 元数据载荷均原地解析，无中间 `List[U8]` 拷贝；仅普通文件条目物化载荷字节；`EqualBytes` 使用原生 `Slice[U8]` 值相等比较。
- 解压对每个目标路径组件执行 `fs.Lstat` 校验；空输入、截断、超大声明尺寸、畸形头/PAX 记录、穿越路径与符号链接逃逸均在修改文件系统之前拒绝。性能基准位于 `src/tar_bench_test.lin`（`lin bench . --samples 5 --time 200ms`）。

## 安装

```toml
[dependencies]
"lin-community/tar" = "0.2.1"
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

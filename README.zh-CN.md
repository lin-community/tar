# tar

纯 Lin 实现的 POSIX `ustar` / GNU `@LongLink` 兼容归档读写、安全目录解压与 `std.io` 流式接口库。

## 特性

- **零 `unsafe`、零 FFI**（`Lin 0.21.0` 纯 Lin）。
- **模块化结构（全文件 `<= 450L`）**：`types.lin`、`encode.lin`、`decode.lin`、`fs_io.lin`、`error.lin`、`stream.lin`。
- **结构化错误（`0.2.0` 破坏性升级）**：`Encode` / `Decode` / `WriteArchive` / `ReadArchive` / `ExtractToDir` 直接返回 `! TarError`（含 `TarErrorKind`：`InvalidInput`、`Truncated`、`InvalidHeader`、`InvalidChecksum`、`UnsafePath`、`LimitExceeded`、`Io`，均实现 `Eq` 与 `ToString`）；保留 `EncodeChecked` / `DecodeChecked` / `ExtractToDirChecked` 作为兼容别名。
- **流式 `std.io` API**：提供 `TarReader[R]` / `TarWriter[W]`（强制 `IsSafePath` 防穿越与归档体积/条目数上限）。
- **SemVer 安全**：依赖已放宽为 `"lin-community/bytes" = ">=0.3.1"`。

## 安装与验证

```bash
lin add lin-community/tar
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。

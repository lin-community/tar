# tar

纯 Lin 实现的 POSIX `ustar` / GNU `@LongLink` 兼容归档读写、安全目录解压与 `std.io` 流式接口库。

## 特性

- **零 `unsafe`、零 FFI**（`Lin 0.21.0` 纯 Lin）。
- **模块化结构（全文件 `<= 450L`）**：`types.lin`、`encode.lin`、`decode.lin`、`fs_io.lin`、`error.lin`、`stream.lin`。
- **结构化错误（增量兼容）**：新增 `TarErrorKind` / `TarError` 与 `EncodeChecked` / `DecodeChecked` / `ExtractToDirChecked`。
- **流式 `std.io` API**：新增 `TarReader[R]` / `TarWriter[W]`（强制 `IsSafePath` 防穿越与归档体积/条目数上限），保留既有 `Encode`/`Decode`/`ExtractToDir` 100% 兼容。
- **SemVer 安全**：依赖已放宽为 `"lin-community/bytes" = ">=0.3.1"`。

## 安装与验证

```bash
lin add lin-community/tar
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。

# kv

[English](README.md) | 简体中文

纯 Lin、零依赖的嵌入式单文件持久化键值存储（[Lin](https://github.com/linlang-dev/lin) 语言）。

采用 Bitcask 风格的追加式数据日志 + 预写日志崩溃恢复 + 内存哈希索引 + 在线压缩 + CRC32C 校验。零 FFI、零第三方依赖、零 `unsafe`，保持纯 Lin 包边界。需要支持文件系统的目标（`@file:When(BuildTarget.HAS_FS)`）和 Lin `>=0.22.0`。

## 特性

- **追加式数据日志（WAL）**：每次 Put/Delete 追加一条自描述记录：
  `[magic:2][crc32c:4][flags:1][keyLen:4][valLen:4][key][val]`（小端序，固定 15 字节头部）。
  - Magic 为 `0x4B 0x56`（`"KV"`）。
  - CRC32C（Castagnoli）覆盖 `[flags..val]`（flags + 长度字段 + key + value）。
  - `flags` 第 0 位表示 tombstone（删除标记）；保留位非零按损坏拒绝。
- **硬件加速 CRC32C（含标量回退）**：在 `core.cpu.Has(.Sse42)`（x86_64）或 `core.cpu.Has(.Crc32)`（ARM64）可用时调用 `core.cpu.Crc32cSlice`，否则回退到静态 `.rodata` `Slice[U32]` slicing-by-4 查表 + 尾部逐字节；内置 RFC 3720 / iSCSI 标准向量（`CRC32C("123456789") == 0xE3069283`、32 个 0x00、32 个 0xFF、升序/降序 0..31、增量分片等价）。无第三方依赖、无 FFI、无手写 `unsafe`。
- **内存哈希索引**：`Map[String, RecordPos { offset, size }]`，其中 `offset` 为 value 字节起始位置，`size` 为 value 字节长度。`Get` 仅执行一次 `Seek` + 一次顺序 `Read`（超过运行时 64 KiB 单次读取上限时才分块）并返回值字节；`GetInto(key, dst)` 可直接读入调用方提供的缓冲区。
- **CRUD 与扫描语义**：`Put` / `PutString` 通过零分配 `EncodeRecordInto` 与复用 `writeBuf` 追加新记录实现覆盖（重复 key 以最新记录为准）；`Delete` 追加 tombstone（删除不存在的 key 幂等）；`Get` 返回 `?List[U8]`；`Has`、`Count`、`Keys`、`KeysWithPrefix` 与 `ScanRange`（有序）为加锁快照。
- **在线压缩**：`Compact()` 将存活记录流式写入 `<path>.compact.tmp`，追加 15 字节空 key tombstone 尾哨兵，调用 `Sync`，关闭临时文件与旧句柄，原子 `Rename` 替换原文件后重新打开并切换索引。清除被覆盖记录与 tombstone。
- **崩溃恢复**：
  - 从偏移 0 扫描日志并校验 magic/flags/长度上限/CRC32C，重建索引。
  - 文件尾出现半写头部或半写 body 时视为撕裂尾部：恢复流程把有效前缀 `[0..validEnd)` 复制到 `<path>.trunc.tmp`，`Sync` 后原子 `Rename` 覆盖原日志，安全截断到上一条完整记录。
  - 完整记录出现坏 magic/CRC/flags 或非法结构时返回 `KvErrorKind.Corrupt`，不修改文件。
  - 压缩文件以尾哨兵结束，因此即使截掉压缩文件尾部若干字节，仍能恢复全部存活键。
  - 只读打开遇到撕裂尾部仅在内存中恢复有效前缀，不修改磁盘文件。
- **并发安全**：实例级 `Channel[Bool]` 信号量串行化所有操作；8 协程并发混合 Put/Get/Delete 通过 `lin test --no-cache --race`。
- **显式生命周期**：`Sync()` 通过 `std.fs.File.Sync` 刷新/同步；`Close()` 显式且幂等。关闭后操作返回 `.Closed`；只读实例上的写操作返回 `.ReadOnly`。
- **结构化错误**：`KvError { kind: KvErrorKind; message: String }`，`ToString()` 始终以 `"kv: "` 开头。
- **安全上限**：默认 `maxKeyBytes = 4096`（4 KiB）、`maxValueBytes = 16_777_216`（16 MiB），在分配/拷贝之前校验；拒绝空 key，允许空 value。

## 安装

```toml
[dependencies]
"lin-community/kv" = "0.2.3"
```

要求 Lin `>=0.22.0`。

```bash
lin fetch .
```

## 快速开始

```lin
import kv

pub fun Main() -> I64 {
	let store = match kv.Open("data.kv") {
		.Ok(s) => s
		.Err(e) => {
			Println(e.ToString())
			return 1
		}
	}
	match store.PutString("greeting", "hello kv") {
		.Ok(_) => .()
		.Err(e) => {
			Println("put: " + e.ToString())
			store.Close()
			return 1
		}
	}
	match store.Get("greeting") {
		.Ok(opt) => match opt {
			.Some(bytes) => {
				let bs = bytes.AsSlice()
				Println("get: " + String.FromBytes(bs))
			}
			.None => Println("missing")
		}
		.Err(e) => Println("get: " + e.ToString())
	}
	match store.Delete("greeting") {
		.Ok(_) => .()
		.Err(e) => Println("delete: " + e.ToString())
	}
	match store.Compact() {
		.Ok(_) => .()
		.Err(e) => Println("compact: " + e.ToString())
	}
	store.Close()
	0
}
```

## API

### 顶层函数

| API | 说明 |
| :--- | :--- |
| `Open(path: String) -> Kv ! KvError` | 以默认上限打开或创建可写存储。 |
| `OpenWith(path: String, opts: KvOptions) -> Kv ! KvError` | 使用自定义上限和/或只读模式打开。 |

### `KvOptions`

| 字段 / API | 说明 |
| :--- | :--- |
| `maxKeyBytes: I64 = 4096` | 最大 key 字节数（UTF-8 字节，必须 > 0）。 |
| `maxValueBytes: I64 = 16_777_216` | 最大 value 字节数（必须 >= 0）。 |
| `readOnly: Bool = false` | 只读打开已有文件；Put/Delete/Compact 返回 `.ReadOnly`。 |
| `KvOptions.Default()` / `New(maxKey, maxValue)` / `ReadOnly()` / `Validate()` | 便捷构造与配置校验。 |

### `Kv`

| API | 说明 |
| :--- | :--- |
| `Path() -> String` | 底层文件路径。 |
| `IsClosed() -> Bool` | 是否已调用 `Close`。 |
| `Put(key: String, value: Slice[U8]) -> Unit ! KvError` | 追加原始 value 字节的存活记录。 |
| `PutString(key: String, value: String) -> Unit ! KvError` | 追加 UTF-8 字符串字节的存活记录。 |
| `GetInto(key: String, dst: List[U8]) -> Bool ! KvError` | 将最新 value 字节直接读入 `dst`，不存在返回 `false`。 |
| `Get(key: String) -> ?List[U8] ! KvError` | 返回最新 value 字节，不存在返回 `.None`。 |
| `Has(key: String) -> Bool ! KvError` | 是否存在存活 value。 |
| `Delete(key: String) -> Unit ! KvError` | 追加 tombstone；key 不存在时幂等。 |
| `Count() -> I64 ! KvError` | 当前存活 key 数量。 |
| `Keys() -> List[String] ! KvError` | 存活 key 快照列表（顺序未定义）。 |
| `KeysWithPrefix(prefix: String) -> List[String] ! KvError` | 按字典序返回匹配 `prefix` 的存活 key 快照。 |
| `ScanRange(startKey: String, endKey: String) -> List[String] ! KvError` | 按字典序返回区间 `[startKey, endKey)` 内的存活 key 快照。 |
| `Sync() -> Unit ! KvError` | 刷新/同步文件（只读模式为空操作）。 |
| `Compact() -> Unit ! KvError` | 重写存活记录到临时文件并原子 rename。 |
| `Close() -> Unit` | 关闭句柄；幂等。 |

### 错误与底层记录编解码

- `KvErrorKind`：`InvalidKey`、`KeyTooLarge`、`ValueTooLarge`、`Corrupt`、`Closed`、`ReadOnly`、`Io`、`InvalidConfig`。
- `KvError { kind; message }`、`KvError.New(kind, message)`、`Kind()`、`ToString()` => `"kv: <kind>: <message>"`。
- 导出的 Sans-IO 记录编解码辅助：`HEADER_SIZE`、`MAGIC_0`、`MAGIC_1`、`FLAG_TOMBSTONE`、`RecordHeader`、`RecordPos`、`RecordSize`、`IsTombstone`、`IsTrailerHeader`、`EncodeRecord`、`EncodeRecordInto`、`EncodeTombstone`、`EncodeTrailer`、`DecodeHeader`、`VerifyRecordCrc`、`ReadU32LE`、`WriteU32LE`、`AppendU32LE`、`CRC32C_POLY`、`Crc32c`、`Crc32cUpdate`。

## 崩溃恢复

`Open` / `OpenWith` 从偏移 0 扫描日志并在内存中重建索引：

1. **完整有效记录**：校验 magic、flags、key/value 长度上限、CRC32C，然后索引存活 value 或删除 tombstone key。
2. **尾部半写**：剩余不足 15 字节头部，或头部声明的 body 超出 EOF，恢复流程将该记录起点之后视为撕裂尾部。可写模式下把有效前缀 `[0..validEnd)` 复制到 `<path>.trunc.tmp`，`Sync` 后原子 `Rename` 覆盖日志，不丢任何有效记录。
3. **损坏**：坏 magic、不支持的 flags、长度超过配置上限、空 key 存活记录、非空 value tombstone 或 CRC 不匹配均返回 `KvErrorKind.Corrupt`，并保持文件原样。
4. **压缩尾哨兵**：`Compact()` 在重写日志末尾写入 15 字节空 key tombstone 哨兵。截断压缩文件尾部（例如 7 字节）只会破坏哨兵，恢复时丢弃不完整哨兵，全部存活键保持完整。压缩后再追加记录会写入哨兵之后，恢复时把哨兵当作空操作跳过。

## 安全上限

| 上限 | 默认值 | 行为 |
| :--- | :--- | :--- |
| `maxKeyBytes` | `4096` | 空 key => `.InvalidKey`；`len > maxKeyBytes` => `.KeyTooLarge`（Put/Get/Has/Delete 与扫描均校验）。 |
| `maxValueBytes` | `16_777_216` | Put 时 `len > maxValueBytes` => `.ValueTooLarge`；扫描时头部声明超长 => `.Corrupt`。 |
| 头部长度字段 | `U32` | 在分配/拷贝 body 之前按配置上限校验。 |
| 记录 magic/flags | `"KV"`、仅 bit 0 | 未知 magic/保留 flags => `.Corrupt`。 |

## 性能基线

历史基线测于 Lin `0.21.0`，`aarch64-macos`，`lin bench . --samples 5 --time 200ms`（早于 `0.2.3` 的 `EncodeRecordInto`/`writeBuf` 复用、`GetInto` 及减法形式 CRC32C 边界优化）。下表为包内基准套件实测中位数与分配次数（共享主机负载会影响中位数；所有基准均通过 `b.Keep` 消费返回值）。

| 基准 | 中位数 | 吞吐 | B/op | allocs/op | 参考目标 |
| :--- | ---: | ---: | ---: | ---: | :--- |
| `BenchPut1KB`（追加 Put，无 fsync） | 8.7 µs | 112.1 MB/s | 1.3 KB | 2 | `< 15 µs` |
| `BenchGet1KB` | 3.6 µs | 268.0 MB/s | 1.0 KB | 2 | `< 10 µs` |
| `BenchPutSmall64B` | 3.5 µs | 17.5 MB/s | 144 B | 2 | 小载荷热路径 |
| `BenchGetSmall64B` | 4.2 µs | 14.7 MB/s | 112 B | 2 | 小载荷热路径 |
| `BenchGetMissing` | 357.4 ns | - | 0 B | 0 | 负查询热路径 |
| `BenchCrc32c1KB` | 2.1 µs | 475.9 MB/s | 0 B | 0 | 硬件加速 CRC32C 核 |

说明：在 Lin `0.21.0` 下启用由 `core.cpu.Has` 保护的 `core.cpu.Crc32cSlice` 后，`BenchPut1KB`（`8.7 µs`）与 `BenchGet1KB`（`3.6 µs`）均低于参考目标，且保持零 `unsafe`。在不支持 SSE4.2 / ARM64 CRC32 的目标上会自动回退到纯安全 slicing-by-4 标量表。

## 已知限制

- **单进程/单实例**：没有跨进程文件锁；同一路径同时由两个 `Kv` 实例打开不受支持，可能损坏日志。
- **单锁串行**：所有操作（包括 `Get`）通过实例级 `Channel[Bool]` 串行化，因为读操作共享同一文件句柄与索引；并发读无法跨核扩展。
- **非完整数据库**：已提供有序 key 扫描（`KeysWithPrefix`/`ScanRange`），但不支持多 key 事务、批处理、快照、二级索引、TTL/过期、压缩或加密。
- **值内存拷贝**：`Put`/`Compact` 通过 `EncodeRecordInto` 复用内部连续 `writeBuf`（`15 + keyLen + valLen` 字节，受 `maxValueBytes` 限制）；`Get` 返回新的 `List[U8]`，`GetInto` 可写入调用方缓冲。
- **恢复重写成本**：撕裂尾部截断通过临时文件 + rename 重写有效前缀，需要约等于有效日志大小的空闲磁盘空间；未做目录 `fsync`，rename 持久性取决于操作系统/文件系统。
- **临时文件名固定**：压缩/截断使用固定同级文件名 `<path>.compact.tmp` / `<path>.trunc.tmp`；单实例安全，不适用于同路径多写者。
- **`Sync` 与句柄管理**：`std.fs.File.Sync` 在 Linux、macOS 与 Windows 上均执行 `fflush` + `fileno` + `fsync`（自 Lin `0.21.0` 起），`kv` 使用单读写句柄并在读写切换时显式 `Seek`。目前仍未在 `Rename` 后执行目录 `fsync`。
- **只读打开截断文件**：只读模式仅在内存中恢复有效前缀，不重写文件；之后以可写模式重新打开可执行截断重写。
- **上限/格式**：记录头部长度字段为 32 位；除 magic/flags 外没有格式版本或迁移；`Keys()` 顺序未定义。不支持变更期间的活动迭代器（请用 `Keys()` 快照 + `Get`）。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。

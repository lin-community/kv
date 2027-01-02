# kv

[English](README.md) | 简体中文

纯 Lin、零依赖的嵌入式单文件持久化键值存储（[Lin](https://github.com/linlang-dev/lin) 语言）。

采用 Bitcask 风格的追加式数据日志 + 预写日志崩溃恢复 + 内存哈希索引 + 在线压缩 + CRC32C 校验。零 FFI、零第三方依赖，保持纯 Lin 包边界。需要支持文件系统的目标（`@file:When(BuildTarget.HAS_FS)`）和 Lin `>=0.22.0`。

## 特性

- **追加式数据日志（WAL）**：每次 Put/Delete 追加一条自描述记录：
  `[magic:2][crc32c:4][flags:1][keyLen:4][valLen:4][key][val]`（小端序，固定 15 字节头部）。
  - Magic 为 `0x4B 0x56`（`"KV"`）。
  - CRC32C（Castagnoli）覆盖 `[flags..val]`（flags + 长度字段 + key + value）。
  - `flags` 第 0 位表示 tombstone（删除标记）；保留位非零按损坏拒绝。
- **硬件加速 CRC32C（含标量回退）**：在 `core.cpu.Has(.Sse42)`（x86_64）或 `core.cpu.Has(.Crc32)`（ARM64）可用时调用 `core.cpu.Crc32cSlice`，否则回退到静态 `.rodata` `Slice[U32]` slicing-by-4 查表 + 尾部逐字节；内置 RFC 3720 / iSCSI 标准向量（`CRC32C("123456789") == 0xE3069283`、32 个 0x00、32 个 0xFF、升序/降序 0..31、增量分片等价）。无第三方依赖、无 FFI、无手写 `unsafe`。
- **内存哈希索引**：`Map[String, RecordPos { offset, size }]`，其中 `offset` 为 value 字节起始位置，`size` 为 value 字节长度。`Get` 仅执行一次 `Seek` + 一次顺序 `Read`（超过运行时 64 KiB 单次读取上限时才分块）并返回值字节；`GetInto(key, dst)` 可直接读入调用方提供的缓冲区。
- **合并批量写入与 CRUD 语义**：`Put` / `PutString` 通过 `EncodeRecordInto` 复用 `writeBuf`；`PutBatch` / `PutStringBatch` / `DeleteBatch` 先全量 fail-closed 校验所有条目，再经由 `EncodeRecordAppendInto` 合并编码为单次 `write(2)` 系统调用写入；`Delete` 追加 tombstone（幂等）；`Get` 返回 `?List[U8]`；`GetInto(key, dst)` 直接读入调用方缓冲区（`0 B/op`、`0 allocs/op`）。
- **零分配前缀与区间扫描**：`KeysWithPrefixInto`、`ScanPrefixInto(prefix: Slice[U8], dst)`、`ScanRangeInto`、`ScanRangeBytesInto` 与 `ForEachPrefix` 直接遍历哈希索引（无中间 `Keys()` 列表分配），并原地排序写入调用方复用缓冲区（扩容稳定后 `0 B/op`、`0 allocs/op`）。
- **顺序缓冲在线压缩与崩溃恢复**：`Open` 使用 64 KiB 流式读缓冲 + 单趟 `VerifyRecordSliceCrc` 扫描恢复；`Compact()` 将存活记录按源偏移升序排列，通过 64 KiB 顺序读窗口与 64 KiB 合并写缓冲重写至临时文件、追加 15 字节尾哨兵、`Sync` 后原子 `Rename` 替换。
- **低竞争并发**：实例级原子快路径 benaphore（`core.atomic.I64` + `Channel[Unit]` 慢路径唤醒信号量）消除无竞争路径上的通道开销，`IsClosed()` 为无锁原子读取（`~3 ns`）；8 协程并发混合 Put/PutBatch/GetInto/DeleteBatch/ScanPrefixInto/ForEachPrefix/Compact 通过 `lin test --no-cache --race` 与 `--ubsan`。
- **显式生命周期**：`Sync()` 通过 `std.fs.File.Sync` 刷新/同步；`Close()` 显式且幂等。关闭后操作返回 `.Closed`；只读实例上的写操作返回 `.ReadOnly`。
- **结构化错误**：`KvError { kind: KvErrorKind; message: String }`，`ToString()` 始终以 `"kv: "` 开头。
- **安全上限**：默认 `maxKeyBytes = 4096`（4 KiB）、`maxValueBytes = 16_777_216`（16 MiB），在分配/拷贝之前校验；拒绝空 key，允许空 value。

## 安装

```toml
[dependencies]
"lin-community/kv" = "0.2.8"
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
| `IsClosed() -> Bool` | 无锁原子检查是否已调用 `Close`。 |
| `Put(key: String, value: Slice[U8]) -> Unit ! KvError` | 追加原始 value 字节的存活记录。 |
| `PutString(key: String, value: String) -> Unit ! KvError` | 追加 UTF-8 字符串字节的存活记录。 |
| `PutBatch(entries: Slice[KvEntry]) -> Unit ! KvError` | 全量预校验、单次合并写盘的批量 Put。 |
| `PutStringBatch(entries: Slice[KvStringEntry]) -> Unit ! KvError` | 全量预校验、单次合并写盘的批量字符串 Put。 |
| `DeleteBatch(keys: Slice[String]) -> Unit ! KvError` | 全量预校验、单次合并写盘的批量删除。 |
| `GetInto(key: String, dst: List[U8]) -> Bool ! KvError` | 将最新 value 字节直接读入 `dst`（零分配），不存在返回 `false`。 |
| `Get(key: String) -> ?List[U8] ! KvError` | 返回最新 value 字节，不存在返回 `.None`。 |
| `Has(key: String) -> Bool ! KvError` | 是否存在存活 value。 |
| `Delete(key: String) -> Unit ! KvError` | 追加 tombstone；key 不存在时幂等。 |
| `Count() -> I64 ! KvError` | 当前存活 key 数量。 |
| `Keys() -> List[String] ! KvError` | 存活 key 快照列表（顺序未定义）。 |
| `KeysWithPrefix(prefix: String) -> List[String] ! KvError` | 按字典序返回匹配 `prefix` 的存活 key 快照。 |
| `KeysWithPrefixInto(prefix: String, dst: List[String]) -> Unit ! KvError` | 零分配写入匹配 `prefix` 的有序存活 key 至 `dst`。 |
| `ScanPrefixInto(prefix: Slice[U8], dst: List[String]) -> Unit ! KvError` | 零分配按字节切片前缀扫描并有序写入 `dst`。 |
| `ScanRange(startKey: String, endKey: String) -> List[String] ! KvError` | 按字典序返回区间 `[startKey, endKey)` 内的存活 key 快照。 |
| `ScanRangeInto(startKey: String, endKey: String, dst: List[String]) -> Unit ! KvError` | 零分配有序区间扫描写入 `dst`。 |
| `ScanRangeBytesInto(startKey: Slice[U8], endKey: Slice[U8], dst: List[String]) -> Unit ! KvError` | 零分配字节切片区间扫描写入 `dst`。 |
| `ForEachPrefix(prefix: Slice[U8], valBuf: List[U8], visit: (String, Slice[U8]) -> Bool) -> Unit ! KvError` | 按序遍历匹配前缀的键值，复用 `valBuf`（零 value 分配）。 |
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

## 性能基准

测于 Apple M6（`aarch64-macos`）、Lin `0.22.0-rc.1`，`lin bench . --samples 5 --time 200ms`（多记录 `0.2.4` vs `0.2.5` 对比使用 `--opt speed` 独立基准测得）：

| 基准 | `0.2.4` 基线 | `0.2.5` 优化后 | 提速 | 吞吐 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchGetMissing`（负查询 + 锁） | 127.5 ns | **58.1 ns** | **2.19×** | - | 0 B | 0 |
| `BenchIsClosed`（无锁原子读） | ~90 ns | **3.0 ns** | **~30×** | - | 0 B | 0 |
| `BenchGetInto1KB`（零分配读） | 985 ns | **770.6 ns** | **1.28×** | **1.24 GB/s** | 0 B | 0 |
| `BenchGet1KB` | 1.1 µs | **1.0 µs** | 1.10× | 956.9 MB/s | 1.0 KB | 2 |
| `BenchPutSmall64B` | 567.8 ns | **500.2 ns** | 1.14× | 122.0 MB/s | 0 B | 0 |
| `BenchGetSmall64B` | 1.1 µs | **964.0 ns** | 1.14× | 63.3 MB/s | 112 B | 2 |
| `BenchPutBatch64x256B` 对比 `64× Put(256B)` | 93.6 µs | **26.3 µs** | **3.56×** | **594.0 MB/s** | 0 B | 0 |
| `BenchScanPrefixInto100of1000` 对比 `KeysWithPrefix` | 46.5 µs | **30.8 µs** | **1.51×** | - | 0 B | 0 |
| `BenchOpenRecovery2000`（64 KiB 缓冲恢复） | 1320.7 µs | **716.3 µs** | **1.84×** | - | 231.3 KB | 2039 |
| `Compact`（2000 条 → 1000 存活，`--opt speed`） | 2019.5 µs | **818.6 µs** | **2.47×** | - | - | - |
| `BenchCrc32c1KB`（`core.cpu.Crc32cSlice`） | 108.4 ns | **106.0 ns** | 1.02× | **8.99 GB/s** | 0 B | 0 |

说明：硬件加速 `core.cpu.Crc32cSlice` 由 `core.cpu.Has(.Sse42)` / `core.cpu.Has(.Crc32)` 保护，在其他目标上自动回退至静态 `.rodata` slicing-by-4 标量表。

## 已知限制

- **单进程/单实例**：没有跨进程文件锁；同一路径同时由两个 `Kv` 实例打开不受支持，可能损坏日志。
- **单锁串行**：所有操作（包括 `Get`）通过实例级 benaphore（`core.atomic.I64` + `Channel[Unit]` 唤醒信号量）串行化，因为读操作共享同一文件句柄与索引；并发读无法跨核扩展。
- **非完整数据库**：已提供有序 key 扫描（`KeysWithPrefix`/`ScanRange`），但不支持多 key 事务、批处理、快照、二级索引、TTL/过期、压缩或加密。
- **值内存拷贝**：`Put`/`Compact` 通过 `EncodeRecordInto` 复用内部连续 `writeBuf`（`15 + keyLen + valLen` 字节，受 `maxValueBytes` 限制）；`Get` 返回新的 `List[U8]`，`GetInto` 可写入调用方缓冲。
- **恢复重写成本**：撕裂尾部截断通过临时文件 + rename 重写有效前缀，需要约等于有效日志大小的空闲磁盘空间；未做目录 `fsync`，rename 持久性取决于操作系统/文件系统。
- **临时文件名固定**：压缩/截断使用固定同级文件名 `<path>.compact.tmp` / `<path>.trunc.tmp`；单实例安全，不适用于同路径多写者。
- **`Sync` 与句柄管理**：`std.fs.File.Sync` 在 Linux、macOS 与 Windows 上均执行 `fflush` + `fileno` + `fsync`（自 Lin `0.21.0` 起），`kv` 使用单读写句柄并在读写切换时显式 `Seek`。目前仍未在 `Rename` 后执行目录 `fsync`。
- **只读打开截断文件**：只读模式仅在内存中恢复有效前缀，不重写文件；之后以可写模式重新打开可执行截断重写。
- **上限/格式**：记录头部长度字段为 32 位；除 magic/flags 外没有格式版本或迁移；`Keys()` 顺序未定义。不支持变更期间的活动迭代器（请用 `Keys()` 快照 + `Get`）。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。

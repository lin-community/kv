# kv

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency embedded single-file persistent key-value store for the [Lin](https://github.com/linlang-dev/lin) programming language.

Bitcask-style append-only data log + write-ahead log recovery + in-memory hash index + online compaction + CRC32C checksums. Zero FFI, zero external dependencies, pure-Lin package boundary. Requires a filesystem-capable target (`@file:When(BuildTarget.HAS_FS)`) and Lin `>=0.22.0`.

## Features

- **Append-only data log (WAL)**: every Put/Delete appends one self-describing record:
  `[magic:2][crc32c:4][flags:1][keyLen:4][valLen:4][key][val]` (little-endian, 15-byte header).
  - Magic `0x4B 0x56` (`"KV"`).
  - Castagnoli CRC32C over `[flags..val]` (flags + lengths + key + value).
  - `flags` bit 0 = tombstone; reserved bits are rejected as corruption.
- **Hardware-accelerated CRC32C with scalar fallback**: uses `core.cpu.Crc32cSlice` gated by `core.cpu.Has(.Sse42)` (x86_64) / `core.cpu.Has(.Crc32)` (ARM64), falling back to static `.rodata` `Slice[U32]` slicing-by-4 tables plus byte tail; verified against RFC 3720 / iSCSI vectors (`CRC32C("123456789") == 0xE3069283`, 32×0x00, 32×0xFF, ascending/descending 0..31, incremental split). No third-party dependency, no FFI, no hand-written `unsafe`.
- **In-memory hash index**: `Map[String, RecordPos { offset, size }]`, where `offset` is the value byte position and `size` is the value byte length. `Get` does one `Seek` plus one sequential `Read` (chunked only above the runtime's 64 KiB single-read cap) and returns the value bytes. `GetInto(key, dst)` reads directly into a caller-supplied buffer.
- **Coalesced batch writes & CRUD semantics**: `Put` / `PutString` reuse `writeBuf` via `EncodeRecordInto`; `PutBatch` / `PutStringBatch` / `DeleteBatch` validate every entry fail-closed before encoding all records with `EncodeRecordAppendInto` into a single coalesced `write(2)` syscall under one lock; `Delete` appends a tombstone (idempotent for absent keys); `Get` returns `?List[U8]`; `GetInto(key, dst)` reads directly into a caller-supplied buffer (`0 B/op`, `0 allocs/op`).
- **Zero-alloc prefix & range scans**: `KeysWithPrefixInto`, `ScanPrefixInto(prefix: Slice[U8], dst)`, `ScanRangeInto`, `ScanRangeBytesInto`, and `ForEachPrefix` iterate the hash index directly without intermediate `Keys()` allocations and sort into caller-reused buffers (`0 B/op`, `0 allocs/op` once sized).
- **Sequential-buffered online compaction & crash recovery**: `Open` scans the WAL through a 64 KiB streaming read buffer with single-pass `VerifyRecordSliceCrc`; `Compact()` sorts live entries by source offset ascending, serves reads from a 64 KiB sequential read window, coalesces encoded records into a 64 KiB write buffer, appends the 15-byte tombstone trailer sentinel, calls `Sync`, and atomically renames over the original file.
- **Low-contention concurrency**: per-instance atomic fast-path benaphore (`core.atomic.I64` + `Channel[Unit]` slow-path wakeup semaphore) eliminates channel traffic on uncontended operations, while `IsClosed()` is a lock-free atomic load (`~3 ns`); `lin test --no-cache --race` and `--ubsan` pass with 8 concurrent workers mixing Put/PutBatch/GetInto/DeleteBatch/ScanPrefixInto/ForEachPrefix/Compact.
- **Explicit lifecycle**: `Sync()` flushes/synchronizes via `std.fs.File.Sync`; `Close()` is explicit and idempotent. Operations after close return `.Closed`; mutations on a read-only instance return `.ReadOnly`.
- **Structured errors**: `KvError { kind: KvErrorKind; message: String }` with `ToString()` always prefixed by `"kv: "`.
- **Limits**: default `maxKeyBytes = 4096` (4 KiB) and `maxValueBytes = 16_777_216` (16 MiB), validated before allocation/copy; empty keys are rejected, empty values are supported.

## Installation

```toml
[dependencies]
"lin-community/kv" = "0.2.8"
```

Requires Lin `>=0.22.0`.

```bash
lin fetch .
```

## Quickstart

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

### Top-level

| API | Description |
| :--- | :--- |
| `Open(path: String) -> Kv ! KvError` | Opens or creates a writable store with default limits. |
| `OpenWith(path: String, opts: KvOptions) -> Kv ! KvError` | Opens with custom limits and/or read-only mode. |

### `KvOptions`

| Field / API | Description |
| :--- | :--- |
| `maxKeyBytes: I64 = 4096` | Maximum key size in bytes (UTF-8 bytes, must be > 0). |
| `maxValueBytes: I64 = 16_777_216` | Maximum value size in bytes (must be >= 0). |
| `readOnly: Bool = false` | Open existing file read-only; Put/Delete/Compact return `.ReadOnly`. |
| `KvOptions.Default()` / `New(maxKey, maxValue)` / `ReadOnly()` / `Validate()` | Convenience constructors and config validation. |

### `Kv`

| API | Description |
| :--- | :--- |
| `Path() -> String` | Backing file path. |
| `IsClosed() -> Bool` | Lock-free atomic check of whether `Close` has been called. |
| `Put(key: String, value: Slice[U8]) -> Unit ! KvError` | Append live record for raw value bytes. |
| `PutString(key: String, value: String) -> Unit ! KvError` | Append live record for UTF-8 string bytes. |
| `PutBatch(entries: Slice[KvEntry]) -> Unit ! KvError` | Fail-closed coalesced batch write in a single log write. |
| `PutStringBatch(entries: Slice[KvStringEntry]) -> Unit ! KvError` | Fail-closed coalesced UTF-8 string batch write. |
| `DeleteBatch(keys: Slice[String]) -> Unit ! KvError` | Fail-closed coalesced tombstone batch write. |
| `GetInto(key: String, dst: List[U8]) -> Bool ! KvError` | Read latest value bytes into `dst` (`0 allocs` once sized); returns `false` when absent. |
| `Get(key: String) -> ?List[U8] ! KvError` | Latest value bytes, or `.None` when absent. |
| `Has(key: String) -> Bool ! KvError` | Whether key has a live value. |
| `Delete(key: String) -> Unit ! KvError` | Append tombstone; idempotent for absent keys. |
| `Count() -> I64 ! KvError` | Number of live keys. |
| `Keys() -> List[String] ! KvError` | Snapshot list of live keys (order unspecified). |
| `KeysWithPrefix(prefix: String) -> List[String] ! KvError` | Sorted snapshot of live keys matching `prefix`. |
| `KeysWithPrefixInto(prefix: String, dst: List[String]) -> Unit ! KvError` | Zero-alloc sorted prefix scan into caller-reused `dst`. |
| `ScanPrefixInto(prefix: Slice[U8], dst: List[String]) -> Unit ! KvError` | Zero-alloc sorted raw-byte prefix scan into caller-reused `dst`. |
| `ScanRange(startKey: String, endKey: String) -> List[String] ! KvError` | Sorted snapshot of live keys in `[startKey, endKey)`. |
| `ScanRangeInto(startKey: String, endKey: String, dst: List[String]) -> Unit ! KvError` | Zero-alloc sorted range scan into caller-reused `dst`. |
| `ScanRangeBytesInto(startKey: Slice[U8], endKey: Slice[U8], dst: List[String]) -> Unit ! KvError` | Zero-alloc sorted byte-slice range scan into caller-reused `dst`. |
| `ForEachPrefix(prefix: Slice[U8], valBuf: List[U8], visit: (String, Slice[U8]) -> Bool) -> Unit ! KvError` | Sorted prefix iteration reusing `valBuf` (zero value allocs per entry). |
| `Sync() -> Unit ! KvError` | Flush/sync file (no-op on read-only). |
| `Compact() -> Unit ! KvError` | Rewrite live records to temp file + atomic rename. |
| `Close() -> Unit` | Close handle; idempotent. |

### Errors and lower-level record codec

- `KvErrorKind`: `InvalidKey`, `KeyTooLarge`, `ValueTooLarge`, `Corrupt`, `Closed`, `ReadOnly`, `Io`, `InvalidConfig`.
- `KvError { kind; message }`, `KvError.New(kind, message)`, `Kind()`, `ToString()` => `"kv: <kind>: <message>"`.
- Exported record codec helpers (Sans-IO): `HEADER_SIZE`, `MAGIC_0`, `MAGIC_1`, `FLAG_TOMBSTONE`, `RecordHeader`, `RecordPos`, `RecordSize`, `IsTombstone`, `IsTrailerHeader`, `EncodeRecord`, `EncodeRecordInto`, `EncodeTombstone`, `EncodeTrailer`, `DecodeHeader`, `VerifyRecordCrc`, `ReadU32LE`, `WriteU32LE`, `AppendU32LE`, `CRC32C_POLY`, `Crc32c`, `Crc32cUpdate`.

## Crash Recovery

On `Open`/`OpenWith`, the store scans the log from offset 0 and rebuilds the index in memory:

1. **Valid complete record**: verifies magic, flags, key/value limits, and CRC32C, then indexes live values or deletes tombstone keys.
2. **Tail half-write**: if fewer than 15 header bytes remain, or the header declares a body that extends past EOF, recovery treats everything from that record start as a torn tail. In writable mode it copies the valid prefix `[0..validEnd)` to `<path>.trunc.tmp`, syncs it, atomically renames it over the log, and continues; no valid record is lost.
3. **Corruption**: bad magic, unsupported flags, length exceeding configured limits, empty-key live record, tombstone with non-empty value, or CRC mismatch returns `KvErrorKind.Corrupt` and leaves the file unchanged.
4. **Compaction trailer**: `Compact()` ends the rewritten log with a 15-byte empty-key tombstone sentinel. Truncating the tail of a compacted file (for example 7 bytes) only damages the sentinel; recovery drops the incomplete sentinel and all live keys remain intact. Appending records after compaction writes after the sentinel, which recovery skips as a no-op.

## Safety Limits

| Limit | Default | Behavior |
| :--- | :--- | :--- |
| `maxKeyBytes` | `4096` | Empty key => `.InvalidKey`; `len > maxKeyBytes` => `.KeyTooLarge` (on Put/Get/Has/Delete and record scan). |
| `maxValueBytes` | `16_777_216` | `len > maxValueBytes` => `.ValueTooLarge` on Put; oversized header declared length on scan => `.Corrupt`. |
| Header length fields | `U32` | Validated against configured limits before any body allocation/copy. |
| Record magic/flags | `"KV"`, bit 0 only | Unknown magic/reserved flags => `.Corrupt`. |

## Performance Benchmarks

Measured on Apple M6 (`aarch64-macos`), Lin `0.22.0-rc.1`, `lin bench . --samples 5 --time 200ms` (and `--opt speed` harness for multi-record before/after comparisons between `0.2.4` and `0.2.5`):

| Benchmark | `0.2.4` Baseline | `0.2.5` After | Speedup | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchGetMissing` (negative lookup + lock) | 127.5 ns | **58.1 ns** | **2.19×** | - | 0 B | 0 |
| `BenchIsClosed` (lock-free atomic) | ~90 ns | **3.0 ns** | **~30×** | - | 0 B | 0 |
| `BenchGetInto1KB` (zero-alloc read) | 985 ns | **770.6 ns** | **1.28×** | **1.24 GB/s** | 0 B | 0 |
| `BenchGet1KB` | 1.1 µs | **1.0 µs** | 1.10× | 956.9 MB/s | 1.0 KB | 2 |
| `BenchPutSmall64B` | 567.8 ns | **500.2 ns** | 1.14× | 122.0 MB/s | 0 B | 0 |
| `BenchGetSmall64B` | 1.1 µs | **964.0 ns** | 1.14× | 63.3 MB/s | 112 B | 2 |
| `BenchPutBatch64x256B` vs `64× Put(256B)` | 93.6 µs | **26.3 µs** | **3.56×** | **594.0 MB/s** | 0 B | 0 |
| `BenchScanPrefixInto100of1000` vs `KeysWithPrefix` | 46.5 µs | **30.8 µs** | **1.51×** | - | 0 B | 0 |
| `BenchOpenRecovery2000` (64 KiB buffered scan) | 1320.7 µs | **716.3 µs** | **1.84×** | - | 231.3 KB | 2039 |
| `Compact` (2000 recs → 1000 live, `--opt speed`) | 2019.5 µs | **818.6 µs** | **2.47×** | - | - | - |
| `BenchCrc32c1KB` (`core.cpu.Crc32cSlice`) | 108.4 ns | **106.0 ns** | 1.02× | **8.99 GB/s** | 0 B | 0 |

Note: hardware CRC32C (`core.cpu.Crc32cSlice`) is gated by `core.cpu.Has(.Sse42)` / `core.cpu.Has(.Crc32)`, falling back automatically to static `.rodata` slicing-by-4 scalar tables on other targets.

## Known Limitations

- **Single process / single instance**: no cross-process file locking; opening the same path through two `Kv` instances at once is unsupported and can corrupt the log.
- **Single lock**: every operation (including `Get`) is serialized through one instance-level benaphore (`core.atomic.I64` + `Channel[Unit]` wakeup semaphore) because readers share one file handle and index; concurrent reads do not scale across cores.
- **Not a full database**: supports sorted key scans (`KeysWithPrefix`/`ScanRange`), but no multi-key transactions, batches, snapshots, secondary indexes, TTL/expiry, compression, or encryption.
- **Value memory copy**: `Put`/`Compact` reuse an internal contiguous `writeBuf` via `EncodeRecordInto` (`15 + keyLen + valLen` bytes, bounded by `maxValueBytes`); `Get` returns a fresh `List[U8]`, while `GetInto` writes into a caller-supplied buffer.
- **Recovery rewrite cost**: truncating a torn tail rewrites the valid prefix via a temp file + rename, requiring free disk space about the size of the valid log. There is no directory `fsync`; rename durability depends on the OS/filesystem.
- **Temp names**: compaction/truncation use fixed sibling names `<path>.compact.tmp` / `<path>.trunc.tmp`; safe for one instance, not for multiple writers on the same path.
- **`Sync` and handle management**: `std.fs.File.Sync` performs `fflush` + `fileno` + `fsync` on Linux as well as macOS/Windows (since Lin `0.21.0`), and `kv` uses a single read-write handle with explicit `Seek` on read/write transitions. Directory `fsync` after `Rename` is still not performed.
- **Read-only truncated open**: read-only mode recovers the valid prefix in memory but does not rewrite the file; reopening writable can later perform the truncation rewrite.
- **Limits/format**: lengths are 32-bit in the record header; there is no format version field or migration beyond magic/flags, and `Keys()` order is unspecified. No live iterators during mutation (use `Keys()` snapshot + `Get`).

## License

Apache-2.0. See [LICENSE](LICENSE).

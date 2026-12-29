# kv

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency embedded single-file persistent key-value store for the [Lin](https://github.com/linlang-dev/lin) programming language.

Bitcask-style append-only data log + write-ahead log recovery + in-memory hash index + online compaction + CRC32C checksums. Zero FFI, zero external dependencies, zero `unsafe`, and pure Lin package boundary. Requires a filesystem-capable target (`@file:When(BuildTarget.HAS_FS)`) and Lin `>=0.22.0`.

## Features

- **Append-only data log (WAL)**: every Put/Delete appends one self-describing record:
  `[magic:2][crc32c:4][flags:1][keyLen:4][valLen:4][key][val]` (little-endian, 15-byte header).
  - Magic `0x4B 0x56` (`"KV"`).
  - Castagnoli CRC32C over `[flags..val]` (flags + lengths + key + value).
  - `flags` bit 0 = tombstone; reserved bits are rejected as corruption.
- **Hardware-accelerated CRC32C with scalar fallback**: uses `core.cpu.Crc32cSlice` gated by `core.cpu.Has(.Sse42)` (x86_64) / `core.cpu.Has(.Crc32)` (ARM64), falling back to static `.rodata` `Slice[U32]` slicing-by-4 tables plus byte tail; verified against RFC 3720 / iSCSI vectors (`CRC32C("123456789") == 0xE3069283`, 32×0x00, 32×0xFF, ascending/descending 0..31, incremental split). No third-party dependency, no FFI, no hand-written `unsafe`.
- **In-memory hash index**: `Map[String, RecordPos { offset, size }]`, where `offset` is the value byte position and `size` is the value byte length. `Get` does one `Seek` plus one sequential `Read` (chunked only above the runtime's 64 KiB single-read cap) and returns the value bytes. `GetInto(key, dst)` reads directly into a caller-supplied buffer.
- **CRUD & scan semantics**: `Put` / `PutString` overwrite by appending a newer record (duplicate keys resolve to the latest record) using zero-alloc `EncodeRecordInto` and reusable `writeBuf`; `Delete` appends a tombstone (idempotent for absent keys); `Get` returns `?List[U8]`; `Has`, `Count`, `Keys`, `KeysWithPrefix`, and `ScanRange` (sorted) are lock-protected snapshots.
- **Online compaction**: `Compact()` streams live records to `<path>.compact.tmp`, appends a 15-byte empty-key tombstone trailer sentinel, calls `Sync`, closes the temp file, closes the old handle, atomically `Rename`s temp over the original, reopens, and swaps the in-memory index. Removes overwritten records and tombstones.
- **Crash recovery**:
  - Rebuilds the index by scanning from offset 0 and verifying magic/flags/length limits/CRC32C.
  - A truncated header or truncated body at EOF is a half-written tail: recovery rewrites the valid prefix to `<path>.trunc.tmp`, syncs, atomically renames it over the log, and truncates to the last complete record.
  - A complete record with bad magic/CRC/flags or invalid structure is reported as `KvErrorKind.Corrupt`; the file is left untouched.
  - The compaction trailer sentinel means truncating the compacted file's tail still recovers all live keys.
  - Read-only opens recover the valid prefix in memory without modifying the file.
- **Concurrency**: per-instance `Channel[Bool]` semaphore serializes operations across coroutines; `lin test --no-cache --race` passes with 8 concurrent workers mixing Put/Get/Delete.
- **Explicit lifecycle**: `Sync()` flushes/synchronizes via `std.fs.File.Sync`; `Close()` is explicit and idempotent. Operations after close return `.Closed`; mutations on a read-only instance return `.ReadOnly`.
- **Structured errors**: `KvError { kind: KvErrorKind; message: String }` with `ToString()` always prefixed by `"kv: "`.
- **Limits**: default `maxKeyBytes = 4096` (4 KiB) and `maxValueBytes = 16_777_216` (16 MiB), validated before allocation/copy; empty keys are rejected, empty values are supported.

## Installation

```toml
[dependencies]
"lin-community/kv" = "0.2.3"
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
| `IsClosed() -> Bool` | Whether `Close` has been called. |
| `Put(key: String, value: Slice[U8]) -> Unit ! KvError` | Append live record for raw value bytes. |
| `PutString(key: String, value: String) -> Unit ! KvError` | Append live record for UTF-8 string bytes. |
| `GetInto(key: String, dst: List[U8]) -> Bool ! KvError` | Read latest value bytes into `dst`; returns `false` when absent. |
| `Get(key: String) -> ?List[U8] ! KvError` | Latest value bytes, or `.None` when absent. |
| `Has(key: String) -> Bool ! KvError` | Whether key has a live value. |
| `Delete(key: String) -> Unit ! KvError` | Append tombstone; idempotent for absent keys. |
| `Count() -> I64 ! KvError` | Number of live keys. |
| `Keys() -> List[String] ! KvError` | Snapshot list of live keys (order unspecified). |
| `KeysWithPrefix(prefix: String) -> List[String] ! KvError` | Sorted snapshot of live keys matching `prefix`. |
| `ScanRange(startKey: String, endKey: String) -> List[String] ! KvError` | Sorted snapshot of live keys in `[startKey, endKey)`. |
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

## Performance Baselines

Historical baseline measured on Lin `0.21.0`, `aarch64-macos`, `lin bench . --samples 5 --time 200ms` (prior to `0.2.3` `EncodeRecordInto`/`writeBuf` reuse, `GetInto`, and subtraction-form CRC32C bounds). Numbers below are real measured medians and allocation counts from the package benchmark suite (machine load may shift medians; all benches consume results through `b.Keep`).

| Benchmark | Median | Throughput | B/op | allocs/op | Reference target |
| :--- | ---: | ---: | ---: | ---: | :--- |
| `BenchPut1KB` (append-only Put, no fsync) | 8.7 µs | 112.1 MB/s | 1.3 KB | 2 | `< 15 µs` |
| `BenchGet1KB` | 3.6 µs | 268.0 MB/s | 1.0 KB | 2 | `< 10 µs` |
| `BenchPutSmall64B` | 3.5 µs | 17.5 MB/s | 144 B | 2 | representative hot path |
| `BenchGetSmall64B` | 4.2 µs | 14.7 MB/s | 112 B | 2 | representative hot path |
| `BenchGetMissing` | 357.4 ns | - | 0 B | 0 | representative negative lookup |
| `BenchCrc32c1KB` | 2.1 µs | 475.9 MB/s | 0 B | 0 | hardware-accelerated CRC32C kernel |

Note: with Lin `0.21.0` and `core.cpu.Crc32cSlice` gated by `core.cpu.Has`, both `BenchPut1KB` (`8.7 µs`) and `BenchGet1KB` (`3.6 µs`) are below their reference targets while keeping zero `unsafe`. On targets without SSE4.2 / ARM64 CRC32, `kv` falls back to its pure slicing-by-4 scalar tables.

## Known Limitations

- **Single process / single instance**: no cross-process file locking; opening the same path through two `Kv` instances at once is unsupported and can corrupt the log.
- **Single lock**: every operation (including `Get`) is serialized through one instance-level `Channel[Bool]` semaphore because readers share one file handle and index; concurrent reads do not scale across cores.
- **Not a full database**: supports sorted key scans (`KeysWithPrefix`/`ScanRange`), but no multi-key transactions, batches, snapshots, secondary indexes, TTL/expiry, compression, or encryption.
- **Value memory copy**: `Put`/`Compact` reuse an internal contiguous `writeBuf` via `EncodeRecordInto` (`15 + keyLen + valLen` bytes, bounded by `maxValueBytes`); `Get` returns a fresh `List[U8]`, while `GetInto` writes into a caller-supplied buffer.
- **Recovery rewrite cost**: truncating a torn tail rewrites the valid prefix via a temp file + rename, requiring free disk space about the size of the valid log. There is no directory `fsync`; rename durability depends on the OS/filesystem.
- **Temp names**: compaction/truncation use fixed sibling names `<path>.compact.tmp` / `<path>.trunc.tmp`; safe for one instance, not for multiple writers on the same path.
- **`Sync` and handle management**: `std.fs.File.Sync` performs `fflush` + `fileno` + `fsync` on Linux as well as macOS/Windows (since Lin `0.21.0`), and `kv` uses a single read-write handle with explicit `Seek` on read/write transitions. Directory `fsync` after `Rename` is still not performed.
- **Read-only truncated open**: read-only mode recovers the valid prefix in memory but does not rewrite the file; reopening writable can later perform the truncation rewrite.
- **Limits/format**: lengths are 32-bit in the record header; there is no format version field or migration beyond magic/flags, and `Keys()` order is unspecified. No live iterators during mutation (use `Keys()` snapshot + `Get`).

## License

Apache-2.0. See [LICENSE](LICENSE).

# 04 - WAL 日志系统

> WAL（Write-Ahead Log）是 leveldb 持久化的第一道防线：写入先追加到日志，再应用到 MemTable。崩溃恢复时只要把日志重放一遍即可重建内存状态。

## 4.1 日志格式总览

文件 [db/log_format.h](../db/log_format.h)，详细格式见 [doc/log_format.md](../doc/log_format.md)。

### 核心设计

- 日志文件由固定 32KB 的 block 组成。
- 每个 block 包含若干 record，record header 7 字节：checksum(4) + length(2) + type(1)。
- 大记录会跨 block，被拆分为 FIRST / MIDDLE / LAST 片段。
- 每个片段独立校验和，便于局部损坏后跳过。

### 逐行要点

- [db/log_format.h:14-25](../db/log_format.h#L14-L25) `RecordType` 枚举：`kZeroType` 保留给预分配文件；`kFullType` 表示完整记录；`kFirstType`/`kMiddleType`/`kLastType` 表示分片。
- [db/log_format.h:27](../db/log_format.h#L27) `kBlockSize = 32768`。
- [db/log_format.h:30](../db/log_format.h#L30) `kHeaderSize = 7`（4+2+1）。
- [doc/log_format.md:3-4](../doc/log_format.md#L3-L4) 日志内容由 32KB block 序列组成，尾部允许 partial block。
- [doc/log_format.md:10-13](../doc/log_format.md#L10-L13) record 格式定义。
- [doc/log_format.md:15-17](../doc/log_format.md#L15-L17) 新 record 不会在 block 最后 6 字节开始；剩余填零作为 trailer。
- [doc/log_format.md:59-62](../doc/log_format.md#L59-L62) 这种格式的好处：损坏后只需跳到下一个 block 边界即可重新同步，无需复杂启发式。

## 4.2 log_writer.h / log_writer.cc：追加写入

文件 [db/log_writer.h](../db/log_writer.h) 与 [db/log_writer.cc](../db/log_writer.cc)

### 核心设计

- `Writer` 把逻辑记录切分成物理 record，追加到 `WritableFile`。
- 初始化时预计算每种 record type 的 CRC，减少运行时开销。
- 写入每个 record 后调用 `Flush()`，保证数据进入 OS 缓存（或磁盘，取决于 sync 选项）。

### 逐行要点

- [db/log_writer.h:25-30](../db/log_writer.h#L25-L30) 两个构造函数：一个从空文件开始，一个从已有长度继续（用于 reuse_logs）。
- [db/log_writer.h:42-43](../db/log_writer.h#L42-L43) 成员：`dest_` 目标文件，`block_offset_` 当前 block 内偏移。
- [db/log_writer.h:48](../db/log_writer.h#L48) `type_crc_` 数组预存各 type 的 CRC。
- [db/log_writer.cc:16-21](../db/log_writer.cc#L16-21) `InitTypeCrc` 计算 type 的 CRC。
- [db/log_writer.cc:23-30](../db/log_writer.cc#L23-30) 构造函数初始化 `dest_` 与 `block_offset_`。
- [db/log_writer.cc:34-80](../db/log_writer.cc#L34-80) `AddRecord`：
  - 即使 slice 为空也要 emit 一个 zero-length record。
  - 计算当前 block 剩余空间；若不足 header 大小，则填零切换到新 block。
  - 选择 type：`begin&&end` -> Full；`begin` -> First；`end` -> Last；否则 Middle。
  - 循环直到全部数据写入。
- [db/log_writer.cc:50](../db/log_writer.cc#L50) `static_assert(kHeaderSize == 7, "")` 保证 trailer 填零逻辑正确。
- [db/log_writer.cc:51](../db/log_writer.cc#L51) 用 6 字节的 `"\x00..."` 字符串填 trailer。
- [db/log_writer.cc:82-108](../db/log_writer.cc#L82-108) `EmitPhysicalRecord`：
  - 断言长度不超过 16 位。
  - header 中 bytes 4-5 是 length 小端，byte 6 是 type。
  - CRC = Extend(type_crc_[type], payload)，再 Mask 存储。
  - 先 append header，再 append payload，然后 `Flush()`。

### 设计精粹

1. **分片写入**：大 batch 不会导致内存缓冲膨胀。
2. **预计算 type CRC**：每个 record 只需对 payload 算一次 CRC。
3. **block 对齐**：便于 reader 快速同步和校验。

## 4.3 log_reader.h / log_reader.cc：读取与重放

文件 [db/log_reader.h](../db/log_reader.h) 与 [db/log_reader.cc](../db/log_reader.cc)

### 核心设计

- `Reader` 从 `SequentialFile` 读取 record，把分片重组成完整逻辑记录。
- 支持从任意 `initial_offset` 开始读取（用于 MANIFEST 和 tail 读取）。
- 通过 `Reporter` 回调报告 corruption，调用方决定是否报错或忽略。

### 逐行要点

- [db/log_reader.h:22-30](../db/log_reader.h#L22-30) `Reporter` 接口：发现 corruption 时回调。
- [db/log_reader.h:43-44](../db/log_reader.h#L43-44) 构造函数参数：文件、reporter、是否校验 checksum、起始偏移。
- [db/log_reader.h:63-73](../db/log_reader.h#L63-73) 内部扩展了两个特殊类型：`kEof`、`kBadRecord`。
- [db/log_reader.h:88-101](../db/log_reader.h#L88-101) 成员：文件、reporter、checksum 开关、 backing_store_ 缓冲、buffer_、eof 标志、偏移记录、resyncing 标志。
- [db/log_reader.cc:18-29](../db/log_reader.cc#L18-29) 构造函数初始化，分配 32KB backing store。
- [db/log_reader.cc:31](../db/log_reader.cc#L31) 析构释放 backing store。
- [db/log_reader.cc:33-54](../db/log_reader.cc#L33-54) `SkipToInitialBlock`：计算 block 对齐位置，跳过 trailer，用 `file_->Skip` 定位。
- [db/log_reader.cc:56-174](../db/log_reader.cc#L56-174) `ReadRecord`：
  - 循环读取物理 record。
  - 用 `resyncing_` 跳过不完整的 FIRST 之前的 MIDDLE/LAST。
  - 根据 type 组装逻辑记录：`Full` 直接返回；`First` 开始新记录；`Middle`/`Last` 追加。
  - 遇到 `kEof` 或 `kBadRecord` 时按规则处理。
- [db/log_reader.cc:176](../db/log_reader.cc#L176) `LastRecordOffset` 返回最后一条记录的物理偏移。
- [db/log_reader.cc:178-187](../db/log_reader.cc#L178-187) `ReportCorruption` / `ReportDrop`：过滤掉早于 `initial_offset_` 的丢弃。
- [db/log_reader.cc:189-270](../db/log_reader.cc#L189-270) `ReadPhysicalRecord`：
  - 缓冲不够时从文件读一个 block。
  - 处理尾部截断 header：返回 EOF 而不是报错（writer 崩溃场景）。
  - 解析 length 和 type。
  - 若 checksum 开启则验证 CRC；失败时清空整个 block 并报告 corruption。
  - 跳过 `kZeroType` 零长度记录（mmap 预分配）。
  - 跳过起始位置早于 `initial_offset_` 的 record。

### 设计精粹

1. **Block 边界同步**：reader 总能从 block 边界恢复，这是 WAL 可靠性的核心。
2. **Reporter 解耦**：corruption 处理策略交给上层，reader 只负责检测和报告。
3. **initial_offset 支持**：MANIFEST 回滚、从某个位置恢复都很方便。
4. **容忍 writer 崩溃**：尾部未完成的记录不视为 corruption。

---

## 小结

WAL 层的设计关键词是 **“可靠”** 与 **“简单”**：

- **32KB block + record 分片** 既保证顺序写入性能，又便于局部损坏恢复。
- **每个片段独立 CRC** 提供校验粒度。
- **Reader/Writer 分离 + Reporter 回调** 让错误处理策略可定制。

下一篇将介绍 SSTable 文件格式：MemTable 落盘后的形态。

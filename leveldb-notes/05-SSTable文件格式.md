# 05 - SSTable 文件格式

> MemTable 写满后会落盘为一个不可变的 SSTable（Sorted String Table）。SSTable 是 leveldb 磁盘数据的核心组织形式，理解它的格式就能理解读、写、compaction 的代价。

## 5.1 文件布局总览

文件 [table/format.h](../table/format.h) 与 [table/format.cc](../table/format.cc)，详细格式见 [doc/table_format.md](../doc/table_format.md)。

### 核心设计

- SSTable 文件 = data blocks + meta blocks + metaindex block + index block + Footer。
- 数据按 key 有序排列，分成若干 data block；每个 block 可独立压缩。
- Footer 固定在文件尾部，包含 metaindex 和 index 的 BlockHandle，以及 magic number。

### 逐行要点

- [doc/table_format.md:4-15](../doc/table_format.md#L4-L15) 完整文件布局。
- [doc/table_format.md:17-24](../doc/table_format.md#L17-L24) `BlockHandle` = offset(varint64) + size(varint64)。
- [doc/table_format.md:26-44](../doc/table_format.md#L26-L44) data block、metaindex、index 的作用。
- [doc/table_format.md:46-53](../doc/table_format.md#L46-L53) Footer 包含两个 BlockHandle 和 magic；固定 48 字节。
- [table/format.h:26](../table/format.h#L26) `BlockHandle::kMaxEncodedLength = 20`（10+10）。
- [table/format.h:53](../table/format.h#L53) `Footer::kEncodedLength = 48`（2*20 + 8）。
- [table/format.h:74-76](../table/format.h#L74-L76) `kTableMagicNumber = 0xdb4775248b80fb57`，取自 leveldb 项目 URL 的 SHA1 前 64 位。
- [table/format.h:79](../table/format.h#L79) `kBlockTrailerSize = 5`（1 字节压缩类型 + 4 字节 CRC）。
- [table/format.h:81-85](../table/format.h#L81-85) `BlockContents` 描述读取到的 block 数据及所有权。
- [table/format.cc:16-22](../table/format.cc#L16-22) `BlockHandle::EncodeTo/DecodeFrom`：用 varint64 编码 offset 和 size。
- [table/format.cc:32-41](../table/format.cc#L32-41) `Footer::EncodeTo`：先写两个 handle，再 padding 到固定长度，最后写 8 字节 magic（小端）。
- [table/format.cc:43-67](../table/format.cc#L43-67) `Footer::DecodeFrom`：先验证 magic，再解析两个 handle，并把 `input` 推进到 Footer 之后。

## 5.2 BlockBuilder：前缀压缩的数据块

文件 [table/block_builder.cc](../table/block_builder.cc)

### 核心设计

- 每个 data block 内的 key 按顺序存储，相邻 key 共享前缀，只存 delta。
- 每隔 `block_restart_interval` 个 key 设置一个“重启点”，存储完整 key，便于二分查找。
- block 尾部保存重启点偏移数组和数量。

### 逐行要点

- [table/block_builder.cc:16-27](../table/block_builder.cc#L16-27) 注释完整描述了 entry 格式与 trailer 格式。
- [table/block_builder.cc:40-44](../table/block_builder.cc#L40-44) 构造函数：保存 options，第一个重启点偏移为 0。
- [table/block_builder.cc:46-53](../table/block_builder.cc#L46-53) `Reset()` 清空状态。
- [table/block_builder.cc:55-59](../table/block_builder.cc#L55-59) `CurrentSizeEstimate` = buffer + 重启点数组 + 数组长度。
- [table/block_builder.cc:61-69](../table/block_builder.cc#L61-69) `Finish()`：追加所有重启点偏移，再追加数量，返回 Slice。
- [table/block_builder.cc:71-105](../table/block_builder.cc#L71-105) `Add(key, value)`：
  - 断言 key 递增。
  - 若未到重启间隔，计算与 last_key 的 shared prefix。
  - 否则新加一个重启点，shared = 0。
  - 写入 `shared`、`non_shared`、`value_length` 三个 varint。
  - 写入 key delta 和 value。
  - 更新 last_key。

### 设计精粹

1. **前缀压缩**：顺序写入时 key 空间占用大幅减少。
2. **重启点**：在压缩与查找性能之间取得平衡；默认每 16 个 key 一个重启点。
3. **一次性 Finish**：block 构建完成后不可修改，符合不可变 SSTable 模型。

## 5.3 TableBuilder：组装整张 SSTable

文件 [include/leveldb/table_builder.h](../include/leveldb/table_builder.h) 与 [table/table_builder.cc](../table/table_builder.cc)

### 核心设计

- `TableBuilder` 接收有序的 key/value，增量构建 data block、index block、filter block、metaindex、footer。
- 每个 data block 满后 `Flush()` 到文件；index entry 延迟到看到下一个 block 的第一个 key 时才写入，从而使用更短的 separator key。
- 支持 Snappy/Zstd 压缩，若压缩收益不足 12.5% 则存原始数据。

### 逐行要点

- [include/leveldb/table_builder.h:33](../include/leveldb/table_builder.h#L33) 构造函数：`TableBuilder(const Options& options, WritableFile* file)`。
- [include/leveldb/table_builder.h:52](../include/leveldb/table_builder.h#L52) `Add(key, value)` 要求 key 递增。
- [include/leveldb/table_builder.h:66](../include/leveldb/table_builder.h#L66) `Finish()` 完成构建。
- [include/leveldb/table_builder.h:73](../include/leveldb/table_builder.h#L73) `Abandon()` 放弃输出。
- [table/table_builder.cc:21-63](../table/table_builder.cc#L21-63) `Rep` 结构：保存 options、文件指针、当前 offset、data_block、index_block、filter_block、pending_index_entry 等。
- [table/table_builder.cc:35](../table/table_builder.cc#L35) `index_block_options.block_restart_interval = 1`，index block 每个 entry 都是完整 key，不压缩。
- [table/table_builder.cc:50-59](../table/table_builder.cc#L50-59) `pending_index_entry` 机制：写完一个 data block 后，不立即写 index，等到下一个 key 到来时用 `FindShortestSeparator` 生成更短的 index key。
- [table/table_builder.cc:65-70](../table/table_builder.cc#L65-70) 构造函数；若启用 filter，调用 `StartBlock(0)`。
- [table/table_builder.cc:94-123](../table/table_builder.cc#L94-123) `Add`：
  - 检查 key 递增。
  - 若有 pending index entry，用 `FindShortestSeparator` 缩短 last_key，写入 index block。
  - 向 filter block 添加 key。
  - 更新 last_key、num_entries。
  - `data_block.Add`。
  - 若估算大小超过 block_size，则 `Flush()`。
- [table/table_builder.cc:125-139](../table/table_builder.cc#L125-139) `Flush`：写当前 data block，标记 pending_index_entry，文件 Flush，filter block 进入新 block。
- [table/table_builder.cc:141-190](../table/table_builder.cc#L141-190) `WriteBlock`：完成 block，按需压缩，调用 `WriteRawBlock`。
- [table/table_builder.cc:159-169](../table/table_builder.cc#L159-169) Snappy 压缩逻辑：成功且压缩后大小 < 原始大小 - 12.5% 才使用压缩。
- [table/table_builder.cc:192-209](../table/table_builder.cc#L192-209) `WriteRawBlock`：写入 block 数据 + trailer（type + crc），更新 offset。
- [table/table_builder.cc:213-268](../table/table_builder.cc#L213-268) `Finish`：
  - Flush 剩余 data block。
  - 写 filter block（不压缩）。
  - 写 metaindex block（filter 名字 -> filter handle）。
  - 写 index block；若有 pending entry，用 `FindShortSuccessor` 缩短 last_key。
  - 写 Footer。

### 设计精粹

1. **延迟 index entry**：显著缩小 index block 体积。
2. **压缩收益阈值**：12.5% 阈值避免“压缩后反而更差或几乎没节省”的情况。
3. **Rep 模式**：把实现细节藏到 `Rep*`，公共头文件保持简洁。
4. **filter 与 metaindex**：Bloom filter 按 data block offset 分组，metaindex 通过名字定位 filter block。

## 5.4 Table::Open 与读取

文件 [include/leveldb/table.h](../include/leveldb/table.h) 与 [table/table.cc](../table/table.cc)

### 核心设计

- `Table::Open` 只读取 Footer 和 index block；data block 按需读取。
- 读 data block 时通过 `block_cache` 缓存，cache key 由 `cache_id` + block offset 组成。
- `InternalGet` 先查 index，再查 filter，必要时读 data block。

### 逐行要点

- [include/leveldb/table.h:40-41](../include/leveldb/table.h#L40-41) `Table::Open` 静态方法。
- [include/leveldb/table.h:51](../include/leveldb/table.h#L51) `NewIterator` 返回两层迭代器（index + data block）。
- [include/leveldb/table.h:72-74](../include/leveldb/table.h#L72-74) `InternalGet` 是 Get 的底层实现。
- [table/table.cc:20-36](../table/table.cc#L20-36) `Table::Rep`：保存 options、file、cache_id、filter、index_block。
- [table/table.cc:38-80](../table/table.cc#L38-80) `Table::Open`：
  - 文件长度至少要有 Footer。
  - 读 Footer 并 Decode。
  - 读 index block。
  - 创建 Table 对象，调用 `ReadMeta`。
- [table/table.cc:82-109](../table/table.cc#L82-109) `ReadMeta`：读取 metaindex block，查找 `filter.<Name>`，调用 `ReadFilter`。
- [table/table.cc:111-132](../table/table.cc#L111-132) `ReadFilter`：读取 filter block，保存 filter_data 所有权。
- [table/table.cc:136-149](../table/table.cc#L136-149) 三个静态 cleanup 函数：`DeleteBlock`、`DeleteCachedBlock`、`ReleaseBlock`，用于迭代器生命周期结束时释放 block 或 cache handle。
- [table/table.cc:153-206](../table/table.cc#L153-206) `BlockReader`：
  - 从 index_value 解码 BlockHandle。
  - 若启用 block_cache，构造 16 字节 cache key（cache_id + offset）。
  - cache hit 直接复用 Block；否则 `ReadBlock` 读取并插入 cache。
  - 为迭代器注册 cleanup：未缓存则 delete block，已缓存则 release handle。
- [table/table.cc:208-212](../table/table.cc#L208-212) `NewIterator` 返回 `NewTwoLevelIterator`，第一层 index block，第二层 `BlockReader`。
- [table/table.cc:214-242](../table/table.cc#L214-242) `InternalGet`：
  - index iterator Seek(key)。
  - 若有效，解码 BlockHandle。
  - 若 filter 存在且判断 key 不可能在 block 中，直接跳过。
  - 否则读 block，Seek 后调用 handle_result。
- [table/table.cc:244-269](../table/table.cc#L244-269) `ApproximateOffsetOf`：用 index 估算 key 所在文件偏移。

### 设计精粹

1. **延迟加载**：打开 SSTable 不读 data block，O(1) 打开成本。
2. **两级迭代器**：index block 决定访问哪个 data block，逻辑清晰。
3. **Block cache 16 字节 key**：cache_id 区分不同 table，offset 区分不同 block。
4. **Filter 先拦截**：减少不必要的 block 读取。

## 5.5 ReadBlock：读取并校验单个 block

文件 [table/format.cc](../table/format.cc)

### 核心设计

- 根据 BlockHandle 从文件读取 block 数据 + 5 字节 trailer。
- 校验 CRC 与压缩类型。
- 根据是否使用堆内存填充 `BlockContents`。

### 逐行要点

- [table/format.cc:69-74](../table/format.cc#L69-74) `ReadBlock` 初始化 `BlockContents`，默认不缓存、不堆分配。
- [table/format.cc:77-78](../table/format.cc#L77-78) 分配 `n + kBlockTrailerSize` 字节缓冲。
- [table/format.cc:80-88](../table/format.cc#L80-88) 调用 `RandomAccessFile::Read`；长度不匹配返回 corruption。
- [table/format.cc:92-100](../table/format.cc#L92-100) 若 `verify_checksums` 为 true，验证 CRC（覆盖 type 字节 + block 内容）。
- [table/format.cc:102-119](../table/format.cc#L102-119) 无压缩分支：若文件实现直接返回了其他内存指针，则使用该指针且不缓存；否则使用 buf 并标记可缓存/堆分配。
- [table/format.cc:120-137](../table/format.cc#L120-137) Snappy 解压分支：先获取解压长度，分配新缓冲解压，释放原始 buf。
- [table/format.cc:138-155](../table/format.cc#L138-155) Zstd 解压分支：逻辑同上。
- [table/format.cc:156-159](../table/format.cc#L156-159) 未知压缩类型返回 corruption。

### 设计精粹

1. **校验可选**：默认不校验，减少正常路径开销；paranoid 模式可开启。
2. **解压后数据堆分配**：解压 block 必须拥有自己的内存，才能安全放入 cache。
3. **文件实现可能零拷贝**：`data != buf` 分支允许 Env 提供直接映射的内存。

---

## 小结

SSTable 层的设计关键词是 **“有序、不可变、分块”**：

- **有序** 使得 range query、compaction 都是顺序 IO。
- **不可变** 简化了并发读取和缓存一致性。
- **分块 + 前缀压缩 + index + filter** 在磁盘空间、读取延迟、查找效率之间取得平衡。

下一篇将进入版本控制：多个 SSTable 如何组织成“版本”，以及 MANIFEST 如何持久化这些元数据。

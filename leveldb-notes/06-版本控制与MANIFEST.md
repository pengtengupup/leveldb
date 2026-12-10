# 06 - 版本控制与 MANIFEST

> leveldb 把数据库在某一时刻包含的所有 SSTable 集合称为一个 Version。随着 compaction 进行，Version 不断演进；VersionSet 管理这些版本，MANIFEST 文件则持久化版本变更。

## 6.1 核心概念

- **Version**：某一时刻的 SSTable 集合，按 level 组织。
- **VersionEdit**：一次版本变更，记录新增了哪些文件、删除了哪些文件、以及 log_number、next_file_number、last_sequence 等元数据。
- **VersionSet**：维护所有 live Version 的集合，提供 `LogAndApply` 把变更持久化并安装为新版本。
- **MANIFEST**：存储 VersionEdit 序列的日志文件，`CURRENT` 文件记录最新的 MANIFEST 文件名。

## 6.2 version_edit.h / version_edit.cc：版本变更单

文件 [db/version_edit.h](../db/version_edit.h) 与 [db/version_edit.cc](../db/version_edit.cc)

### 核心设计

- `VersionEdit` 是一个纯数据对象，所有字段都可通过 `Set*` 或 `AddFile`/`RemoveFile` 设置。
- `EncodeTo`/`DecodeFrom` 使用 varint tag 格式，tag 值写入磁盘后不可改。

### 逐行要点

- [db/version_edit.h:18-27](../db/version_edit.h#L18-L27) `FileMetaData`：文件元数据，包括 refs、allowed_seeks、number、file_size、smallest、largest。
- [db/version_edit.h:21](../db/version_edit.h#L21) `refs` 引用计数，用于 Version 共享 FileMetaData。
- [db/version_edit.h:22](../db/version_edit.h#L22) `allowed_seeks` 表示该文件还允许多少次 seek，耗尽后触发 seek compaction。
- [db/version_edit.h:29-32](../db/version_edit.h#L29-L32) 构造函数调用 `Clear()`。
- [db/version_edit.h:36-55](../db/version_edit.h#L36-L55) 各种 `Set*` 方法设置元数据并置标志位。
- [db/version_edit.h:63-71](../db/version_edit.h#L63-L71) `AddFile`：构造 `FileMetaData` 并 push 到 `new_files_`。
- [db/version_edit.h:74-76](../db/version_edit.h#L74-L76) `RemoveFile`：插入到 `deleted_files_` set。
- [db/version_edit.h:78-81](../db/version_edit.h#L78-81) `EncodeTo`/`DecodeFrom`/`DebugString`。
- [db/version_edit.h:86](../db/version_edit.h#L86) `DeletedFileSet` 是 `std::set<std::pair<int, uint64_t>>`。
- [db/version_edit.h:88-101](../db/version_edit.h#L88-L101) 私有字段：`comparator_`、各类 number、标志位、compact_pointers_、deleted_files_、new_files_。
- [db/version_edit.cc:14-24](../db/version_edit.cc#L14-L24) `Tag` 枚举，这些 tag 值会写入磁盘，不能改。
- [db/version_edit.cc:26-40](../db/version_edit.cc#L26-L40) `Clear()` 重置所有字段。
- [db/version_edit.cc:42-85](../db/version_edit.cc#L42-L85) `EncodeTo`：按 tag + 字段格式追加到 dst。
- [db/version_edit.cc:87-94](../db/version_edit.cc#L87-L94) `GetInternalKey` 辅助函数：先读长度前缀 Slice，再 `DecodeFrom`。
- [db/version_edit.cc:96-104](../db/version_edit.cc#L96-L104) `GetLevel` 辅助函数：校验 level 范围。
- [db/version_edit.cc:106-204](../db/version_edit.cc#L106-L204) `DecodeFrom`：循环读取 tag，switch 解析；失败返回 Corruption。
- [db/version_edit.cc:206-256](../db/version_edit.cc#L206-256) `DebugString`：生成人类可读的版本变更描述。

### 设计精粹

1. **tag + varint 自描述格式**：新增字段只需加新 tag，向后兼容性好。
2. **Add/Remove 显式**：版本变更原子地表达为“删旧 + 加新”。
3. **FileMetaData 引用计数**：Version 之间共享文件元数据，复制 Version 成本低。

## 6.3 version_set.h：版本集合

文件 [db/version_set.h](../db/version_set.h)

### 核心设计

- `Version` 是内部类，通过双向循环链表组织；`VersionSet::current_` 指向最新版本。
- `VersionSet` 持有 `next_file_number_`、`manifest_file_number_`、`last_sequence_`、`log_number_` 等全局状态。
- 提供 `LogAndApply`、`Recover`、`PickCompaction`、`NeedsCompaction` 等核心接口。

### 逐行要点

- [db/version_set.h:15-26](../db/version_set.h#L15-L26) 头文件注释：Version 按 level 跟踪 Table 文件，VersionSet 维护所有版本；需要外部同步。
- [db/version_set.h:42-58](../db/version_set.h#L42-L58) `FindFile` 与 `SomeFileOverlapsRange` 工具函数。
- [db/version_set.h:60-165](../db/version_set.h#L60-L165) `Version` 类：
  - `Ref()`/`Unref()` 引用计数。
  - `files_[config::kNumLevels]` 每个 level 的 FileMetaData 列表。
  - `compaction_score_` / `compaction_level_` 由 `Finalize` 计算。
  - `file_to_compact_` / `file_to_compact_level_` 用于 seek compaction。
- [db/version_set.h:123-131](../db/version_set.h#L123-L131) `Version` 构造函数：初始化双向链表自环。
- [db/version_set.h:148-151](../db/version_set.h#L148-L151) `vset_`、`next_`、`prev_`、`refs_`。
- [db/version_set.h:153-154](../db/version_set.h#L153-L154) `files_` 数组，每个 level 一个 vector。
- [db/version_set.h:167-271](../db/version_set.h#L167-L271) `VersionSet` 类：
  - [db/version_set.h:169-170](../db/version_set.h#L169-L170) 构造函数：dbname、options、table_cache、comparator。
  - [db/version_set.h:181-182](../db/version_set.h#L181-L182) `LogAndApply`：把 edit 持久化到 MANIFEST 并安装为新 current。
  - [db/version_set.h:185](../db/version_set.h#L185) `Recover`：从 MANIFEST 恢复。
  - [db/version_set.h:188-191](../db/version_set.h#L188-L191) `current()` / `ManifestFileNumber()`。
  - [db/version_set.h:194-203](../db/version_set.h#L194-L203) `NewFileNumber()` 与 `ReuseFileNumber()`。
  - [db/version_set.h:206-209](../db/version_set.h#L206-L209) `NumLevelFiles` / `NumLevelBytes`。
  - [db/version_set.h:215-218](../db/version_set.h#L215-L218) `SetLastSequence` 单调递增。
  - [db/version_set.h:230-234](../db/version_set.h#L230-L234) `PickCompaction` 挑选 compaction。
  - [db/version_set.h:252-255](../db/version_set.h#L252-L255) `NeedsCompaction`：score >= 1 或存在 file_to_compact。
  - [db/version_set.h:296-315](../db/version_set.h#L296-L315) 私有成员：env_、dbname_、options_、icmp_、各种 number、descriptor_file_/descriptor_log_、dummy_versions_/current_、compact_pointer_。
- [db/version_set.h:318-389](../db/version_set.h#L318-L389) `Compaction` 类：
  - `level_`：从该 level 合并到 level+1。
  - `inputs_[2]`：level 和 level+1 的输入文件。
  - `grandparents_`：level+2 文件，用于 `ShouldStopBefore`。
  - `edit_`：本次 compaction 产生的版本变更。

### 设计精粹

1. **双向循环链表管理 Version**：current 总位于 `dummy_versions_.prev_`，旧 Version 通过引用计数延迟释放。
2. **外部同步**：`LogAndApply` 要求调用者持有锁，简化内部并发模型。
3. **compaction_score 与 file_to_compact 双触发**：size compaction + seek compaction。

## 6.4 MANIFEST 文件与 Recovery

文件 [doc/impl.md](../doc/impl.md) 与 [db/version_set.cc](../db/version_set.cc)

### 核心设计

- `CURRENT` 文件只有一行，记录当前 MANIFEST 文件名（如 `MANIFEST-000002`）。
- MANIFEST 本身是一个 log 文件（复用 `log::Writer`/`Reader`），每条记录是一个 `VersionEdit`。
- `Recover` 时读取 MANIFEST 所有记录，重放到一个 VersionEdit，再 Build 出当前 Version。

### 流程要点

- [doc/impl.md:44-55](../doc/impl.md#L44-L55) MANIFEST 与 CURRENT 文件说明。
- [doc/impl.md:158-165](../doc/impl.md#L158-L165) Recovery 流程：读 CURRENT → 读 MANIFEST → 清理过期文件 → 重放 WAL → 使用恢复的 sequence number。
- `VersionSet::LogAndApply`（[db/version_set.cc](../db/version_set.cc)）：
  1. 确保 MANIFEST 文件已打开（首次打开会写 snapshot）。
  2. 把 edit 追加写入 MANIFEST。
  3. `Sync` MANIFEST 到磁盘。
  4. 写入新的 CURRENT 文件（原子 rename）。
  5. 应用 edit 到内存 Version，并安装为 current。

### 设计精粹

1. **MANIFEST 是追加日志**：版本历史可回放，便于恢复。
2. **CURRENT 文件指针切换**：通过 rename 保证原子性，不会出现读到一半的新 manifest。
3. **写 MANIFEST 时短暂释放锁**：`LogAndApply` 在写文件时会释放 *mu，避免长时间阻塞写线程；写完后重新加锁再更新内存版本。

## 6.5 Compaction 触发策略

文件 [db/version_set.cc](../db/version_set.cc) 与 [doc/impl.md](../doc/impl.md)

### 核心设计

- **Size compaction**：每个 level L 的总大小限制为 `10^L MB`（L=1 为 10MB，L=2 为 100MB，…）。超过则触发。
- **Seek compaction**：当某个文件的 seek 次数达到 `allowed_seeks`（与文件大小相关），触发 compaction 以合并该文件。
- **L0 compaction**：level-0 文件数超过阈值（默认 4）即触发。

### 要点

- [doc/impl.md:28-42](../doc/impl.md#L28-L42) levels 大小限制与合并规则。
- [doc/impl.md:78-94](../doc/impl.md#L78-L94) compaction 选择 level L 的一个文件与 level L+1 中所有重叠文件合并。
- [doc/impl.md:96-102](../doc/impl.md#L96-L102) compaction 在 key 空间轮转，记录 compact_pointer_。
- `Finalize` 计算每个 level 的 `compaction_score_` 和 `compaction_level_`。

---

## 小结

版本控制层是 leveldb 的“大脑”：

- **VersionEdit + MANIFEST** 让元数据变更有迹可循、可恢复。
- **VersionSet** 把文件集合、compaction 触发、sequence number 等全局状态集中管理。
- **引用计数 + 双向链表** 让多线程快照读与后台 compaction 安全共存。

下一篇将深入到 `DBImpl`，把前面所有的组件串联起来：Open、Write、Get、BackgroundCompaction。

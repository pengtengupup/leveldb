# leveldb 源码逐行解析笔记

> 本系列文档以 leveldb 源码为主线，逐行分析其结构、设计理念与工程亮点。
> 笔记按模块组织，建议按编号顺序阅读；每篇都包含关键代码的行号链接。

## 已完成的笔记

1. [01 - 公共接口与基础类型](01-公共接口与基础类型.md)
   - Slice、Status、Options、Comparator、Env、DB、WriteBatch
2. [02 - 序列化与工具类](02-序列化与工具类.md)
   - coding、MutexLock、Arena、logging、Random
3. [03 - 内存数据结构](03-内存数据结构.md)
   - dbformat、SkipList、MemTable
4. [04 - WAL 日志系统](04-WAL日志系统.md)
   - log_format、log_writer、log_reader
5. [05 - SSTable 文件格式](05-SSTable文件格式.md)
   - format、BlockBuilder、TableBuilder、Table::Open/Read
6. [06 - 版本控制与 MANIFEST](06-版本控制与MANIFEST.md)
   - VersionEdit、VersionSet、Compaction、MANIFEST

## 待完成的笔记

7. **07 - DBImpl 与写入路径**
   - DBImpl 结构、Open、WriteBatch 写入、MakeRoomForWrite、Group Commit、Immutable MemTable 切换
8. **08 - 读取路径与迭代器**
   - DBImpl::Get、NewIterator、DBIter、MergingIterator、Snapshot
9. **09 - Compaction 全流程**
   - PickCompaction、DoCompactionWork、Builder、InstallCompactionResults、RemoveObsoleteFiles
10. **10 - Cache 与 Filter**
    - LRU Cache、TableCache、FilterBlockBuilder/Reader、Bloom Filter
11. **11 - Env 与可移植层**
    - include/leveldb/env.h、util/env_posix.cc、port/port.h
12. **12 - 测试、调试与工程实践**
    - util/testutil.h、helpers/memenv、corruption_test、benchmark
13. **13 - leveldb 设计精粹总结**
    - 架构原则、编码风格、可借鉴到日常 C++ 工程的模式

## 阅读建议

- 先通读官方文档 [doc/index.md](../doc/index.md)、[doc/impl.md](../doc/impl.md)、[doc/log_format.md](../doc/log_format.md)、[doc/table_format.md](../doc/table_format.md)。
- 每篇笔记中的代码链接都是可点击的，建议边看源码边读。
- 遇到不懂的宏或工具类，先回到 01/02 篇查阅。

## 贡献与迭代

这些笔记会随源码阅读进度持续补充。如果发现行号或解释有误，欢迎在对应文件旁直接修正。

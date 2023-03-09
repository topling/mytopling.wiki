### [English version](https://github.com/topling/mytopling-wiki-en/wiki/Compatibility-To-MyRocks)

# 与 MyRocks 的兼容性
1. MyTopling 与 MyRocks 几乎完全兼容，并且，为了兼容性，MyTopling 的引擎名称也仍然叫 rocksdb，数据库的变量名称仍然是 `rocksdb-xxxx`
1. MyTopling 新增了几个变量，并且有合理的默认值
1. 为了性能与稳定性，我们禁用了一些 MyRocks 特性

## MyTopling 新增的 MySQL 变量
变量名|变量类型|默认值|解释说明
------|-------|-----|-------
rocksdb_async_queue_depth|int|32|在 [MRR](https://dev.mysql.com/doc/refman/8.0/en/mrr-optimization.html) 中，异步 IO 的队列深度，设为 0 表示禁用异步 IO，MRR 是通过 DB::MultiGet 实现的
rocksdb_enable_auto_sort_sst|bool|true|该选项仅在 mytopling 的 json 配置中定义了 名为 `auto_sort` 的 TableFactory 时才有效
rocksdb_reuse_iter|bool|false|在同一 MySQL 连接中复用 Iterator 对象，但长寿的空闲连接会导致内存泄露，所以默认值为 false
rocksdb_bulk_load_subcompactions|int|7| bulk load & create index subcompactions

## MyTopling 环境变量
变量名|变量类型|默认值|解释说明
------|-------|-----|-------
TOPLING_SIDEPLUGIN_CONF|string|null|该变量必须设置，指定 ToplingDB json/yaml 配置文件路径
ALWAYS_LOCK_BY_GET|bool|false|仅内部调试用，用户不应设置该变量
BULK_LOAD_DEL_TMP|bool|true|是否删除 bulk load 过程中产生的临时 DB 目录，用于调试，查看日志
TOPLINGDB_CACHE_SST_FILE_ITER|bool|false|此为 ToplingDB 引擎变量，指定是否在 DB Iterator 中缓存 SST 的 Iterator，一般与 rocksdb_reuse_iter 配合使用
SidePluginRepo_DebugLevel|int|0|仅为调试用

## 环境变量 TOPLING_IO_PROVIDER
MyTopling 中 MRR 使用了 ToplingDB 中的 MultiGet, 其底层使用了异步 IO，该异步 IO 的实现方式有多种，默认为 uring, 可选值有:
<table>
<tr><th>sync</th><td>直接用 pread/pwrite</td></tr>
<tr><th>posix</th><td>posix aio</td></tr>
<tr><th>aio</th><td>linux native aio</td></tr>
<tr><th>uring</th><td>io uring</td></tr>
</table>

如果未定义该环境变量，并且内核很旧，默认值会变成 `posix`, 如果在很旧的内核定义了该环境变量为 uring, 我们会尊重用户的选择，认为这个旧内核 backport 了 io uring。

`posix` aio 在 glibc 中是通过线程池实现的，所以我们另有一个可选环境变量 `TOPLING_IO_POSIX_THREADS` 来指定线程数，glibc 中的默认值是 20 个线程。

## MyTopling 禁用的 MyRocks 特性
1. 用户通过 COMMENT 指定的自定义 CF 会被忽略，但是不影响 SQL 语句的语义
   * [Column Families on Partitioned Tables](https://github.com/facebook/mysql-5.6/wiki/Column-Families-on-Partitioned-Tables)
   * [Reverse Column Families (for descending scans)](https://github.com/facebook/mysql-5.6/wiki/Schema-Design#reverse-column-families-for-descending-scans)
      * ToplingZipTable 的 Iterator 反向遍历足够快，从而不需要这个功能
      * 需要注意的是，SQL 查询中如果对查询结果有顺序要求，需要明确指定 ASC 或 DESC
1. rocksdb_use_default_sk_cf, 该选项表示让 secondary index 使用一个单独的 CF
1. rocksdb_enable_tmp_table, 该选项表示让临时表也使用 rocksdb 引擎

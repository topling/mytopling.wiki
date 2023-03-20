## （一）前置依赖
```
sudo yum install libaio gflags libcurl
```
如果是支持 io uring 的 linux 内核，再安装 liburing：
```
sudo yum install liburing # 在支持 io uring 的 linux 内核上
```

## （二）单机部署
MyTopling 也可以单机运行，不使用共享存储模型，也不使用分布式 Compact。

解压下载的 tar 包：
```
sudo tar xzf mytopling-centos7.tar.gz -C /
```
该命令将 mytopling 安装到 /mnt/mynfs/opt，这只是一个目录而已，并非表示 mount 的新文件系统，其中 mynfs 也只是一个名字，并非必须是 nfs 文件系统。

安装好的 mytopling 目录配置如下：

目录 | 说明
-------------------|----
/mnt/mynfs/opt     | 程序与动态库安装目录，即通常所说的 PREFIX
/mnt/mynfs/datadir | MyTopling 数据目录
/mnt/mynfs/log-bin | MyTopling binlog 目录
/mnt/mynfs/wal     | MyTopling Write-Ahead-Log 目录
/mnt/mynfs/infolog | MyTopling infolog 目录

如需要修改这些配置，将脚本和配置中的 /mnt/mynfs 替换成目标位置:
```
/mnt/mynfs/opt/mytopling-scripts/replace-dir.sh /path/to/target
```
该脚本只会修改数据目录和日志目录，不修改 /mnt/mynfs/opt

<!--
## （三）关闭分布式 Compact
[mytopling-enterprise.json](https://github.com/topling/mytopling/blob/topling-8.0.28-2023-01-20-c75bf30d-public/mytopling-scripts/mytopling-enterprise.json) 位于安装目录下的 mytopling-scripts 子目录中，其中默认配置了分布式 Compact，并且所有 Level 都是压缩率优先的。

要关闭分布式 Compact，运行以下命令（目前默认已关闭）：
```bash
sed -i 's/"dcompact_min_level": 2/&0/' mytopling-enterprise.json
```
让 L2 和 L3 使用 light_zip，可以用很小的压缩率代价，显著提升 Compact 性能，运行以下命令：
```
sed -i 's/"sng", "sng",/& "light_dzip", "light_dzip",/' mytopling-enterprise.json
```
-->

## （三）启动 mytopling
```
# 使用 root 用户 启动脚本并自动切换到 mysql 启动 MyTopling 进程
sudo bash /mnt/mynfs/opt/mytopling-scripts/start-mysqld.sh
```

## （四）超大事务问题
MyTopling/MyRocks 的事务都是在内存中执行的，对于普通的大事务，例如几十几百 MB 的大事务，虽然不推荐，但一般也不会出问题。但是为了防止意料之外的 OOM，我们限制事务尺寸不得超过 2GB，这是个软限制，可以改大或者改小，但仍有 4GB 的硬性限制。

无论如何，大事务，特别是 1GB 以上的超大事务，都应该在业务中极力避免，如果实在无法避免，可以设置变量：
```
set rocksdb_commit_in_the_middle = "on";
```
从而不用在内存中完成整个事务然后再提交，而是在事务执行过程中，累积够一定的数据量就提交，这是不符合 SQL 标准的，但是它解决了 MyRocks 超大事务问题，例如数据加载时 `LOAD DATA INFILE ...`，或者超大 `INSERT INTO ...`，超大 `UPDATE ...`, `DELETE ...` 可能导致的 OOM 问题。

其缺陷是，因为在事务 commit 之前就已经提交了部分数据，从而在需要回滚的情况下，已提交的数据无法回滚，丧失了事务的 ACID 属性。也正因为如此，该参数默认是关闭的。


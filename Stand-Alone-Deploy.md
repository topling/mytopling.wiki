## 单机部署
MyTopling 也可以单机运行，不使用共享存储模型，也不使用分布式 Compact。

[mytopling-enterprise.json](https://github.com/topling/mytopling/blob/topling-8.0.28-2023-01-20-c75bf30d-public/mytopling-scripts/mytopling-enterprise.json) 位于安装目录下的 mytopling-scripts 子目录中，其中默认配置了分布式 Compact，并且所有 Level 都是压缩率优先的。

要关闭分布式 Compact，运行以下命令：
```bash
sed -i 's/"dcompact_min_level": 2/&0/' mytopling-enterprise.json
```
让 L2 和 L3 使用 light_zip，可以用很小的压缩率代价，换取较大的 Compact 性能，运行以下命令：
```
sed -i 's/"sng", "sng",/& "light_dzip", "light_dzip",/' mytopling-enterprise.json
```
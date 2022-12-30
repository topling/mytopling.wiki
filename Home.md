本文档旨在帮助用户在完成一个 ToplingDB 开源版的私有化部署。

用户需要自行解决代码库下载的网络问题以及共享存储的部署和挂载的问题。此外，开源版 ToplingDB 和企业版 ToplingDB 虽然具有相同的使用体验，二者有着显著的性能差距。


# 编译环境
本文档的演示环境使用 RedHat 系的 AlmaLinux 8.6 实机操作，兼容 Alibaba Cloud Linux 3 以及 Rocky Linux 8 。
由于 CentOS8 已停止支持，CentOS7 的依赖库过于陈旧。
建议使用 AlmaLinux 8 或 Rocky Linux 8。未在 RHEL9 系列的机器上测试。



首先，三台主机均挂载 NAS 到 /storage 上作为共享目录。

# 在编译机上下载代码并编译
编译主机建议使用 32 核心及以上的配置。此配置下，编译安装时间约 20 分钟。

``` bash
# 安装依赖
sudo yum config-manager --set-enabled powertools
sudo yum install -y liburing-devel git gcc-c++ gflags-devel libcurl-devel \
    libaio-devel cmake nfs-utils openssl-devel ncurses-devel libtirpc-devel \
    rpcgen bison libudev-devel
```
## 创建编译目录并下载代码

**本文中的任何变量不要在完全理解之前自行修改，否则不保证正确运行**

请勿随意修改 `BUILD_DIR` 和 `STORAGE_DIR` 的值，否则可能造成不可预料的后果。

请勿执行本文中提到的操作之外的任何操作，程序很可能无法正确运行。

``` bash
BUILD_DIR=/build     # 目录 /build 如需修改，相关引用请一起修改。修改 /build 很可能产生不可预料的后果
STORAGE_DIR=/storage # 请自行创建目录 /storage 并挂载共享存储，如需修改，相关引用请一起修改。修改 /storage 位置很可能产生不可预料的后果
TOPLINGDB_INSTALL_DIR=$STORAGE_DIR/toplingdb
sudo mkdir $BUILD_DIR && cd $BUILD_DIR
sudo chown $(whoami) $BUILD_DIR
ssh-keyscan -t rsa github.com >> ~/.ssh/known_hosts
cd $BUILD_DIR
git clone https://github.com/topling/toplingdb.git
cd toplingdb
git submodule update --init --recursive
# 由于 topling-rocks 里面为闭源 ToplingDB 企业版的代码。普通用户没有访问权限，会输出错误日志，忽略即可
make -j`nproc` DEBUG_LEVEL=0 shared_lib
# 编译安装
sudo make install-shared \
    PREFIX=$TOPLINGDB_INSTALL_DIR \
    LIBDIR=$TOPLINGDB_INSTALL_DIR/lib64
# 复制 dcompact 可执行文件
mkdir $STORAGE_DIR/dcompact/
cp $BUILD_DIR/toplingdb/build/*/rls/dcompact_worker.exe $STORAGE_DIR/dcompact/
```

## 下载 MyTopling 代码

``` bash
MYTOPLING_INSTALL_DIR=$STORAGE_DIR/mytopling
cd $BUILD_DIR
git clone https://github.com/topling/mytopling.git --depth 1
cd mytopling
git submodule update --init --recursive
```

## 编译 MyTopling

``` bash
export CXX_HOME=/usr
#生成编译文件
bash build.sh -DTOPLING_LIB_DIR=$TOPLINGDB_INSTALL_DIR/lib64 \
                -DCMAKE_INSTALL_PREFIX=$MYTOPLING_INSTALL_DIR
# 编译代码
cd build-rls
export LD_LIBRARY_PATH=`pwd`/lib:`pwd`/lib/plugin:plugin_output_directory
make -j`nproc`
sudo make install
# 复制配置文件
sudo cp -r $BUILD_DIR/mytopling/mytopling-scripts/ $STORAGE_DIR/
```

# 部署与运行

## 在 dcompact 服务器上启动 dcompact_worker 进程

**注意，本节在计算服务器 (dcompact) 上执行**

注意，本节前指令在编译机上执行，本节在计算服务器上执行，二者分属不同服务器
```bash
# 在计算服务器上运行如下指令
#安装依赖
sudo yum config-manager --set-enabled powertools
sudo yum install liburing gflags libcurl
# 启动计算进程
sudo bash /storage/mytopling-scripts/start-dcompact.sh
```

之后 **记录 dcompact-worker 的 ip 地址** , 下一小节要用

## 在数据库服务器 mytopling-instance-1 上
**注意，本小节在数据库服务器上执行**

目前假设集群中的每台主机都挂载了共享目录 `$STORAGE_DIR` 并且拥有正确的读写权限

MyTopling 与 ToplingDB 均部署安装在共享盘（一般是 NFS）`$STORAGE_DIR` 上，因此不需要在集群上的每台机器上分别安装

```bash
# 以下指令在运行数据库的机器上执行
# 安装依赖
sudo yum config-manager --set-enabled powertools
sudo yum install liburing gflags libcurl
```

## 创建程序运行用户并部署本地私有文件 (如日志文件目录)

```bash
STORAGE_DIR=/storage
INFO_LOG_DIR=/infolog
TOPLINGDB_INSTALL_DIR=$STORAGE_DIR/toplingdb
MYTOPLING_INSTALL_DIR=$STORAGE_DIR/mytopling
# 创建日志目录
sudo mkdir -p $INFO_LOG_DIR/stdlog
sudo cp $STORAGE_DIR/mytopling-scripts/{index.html,style.css} $INFO_LOG_DIR/
# 创建 MySQL 用户
sudo groupadd -g 27 mysql
sudo useradd mysql -u 27 -g 27 --no-create-home -s /sbin/nologin
chown mysql:mysql -R $INFO_LOG_DIR
```


## 运行数据库
## 初始化 MyTopling
```bash
# 部署程序和配置
export TOPLING_SIDEPLUGIN_CONF=$STORAGE_DIR/mytopling-scripts/mytopling-community.json
# 初始化数据库
export LD_LIBRARY_PATH=$TOPLINGDB_INSTALL_DIR/lib64/
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$MYTOPLING_INSTALL_DIR/lib/
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$MYTOPLING_INSTALL_DIR/lib/mysqlrouter
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$MYTOPLING_INSTALL_DIR/lib/mysqlrouter/private
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$MYTOPLING_INSTALL_DIR/lib/private/

export ROCKSDB_KICK_OUT_OPTIONS_FILE=1
mkdir $STORAGE_DIR/{log-bin,wal}
LD_PRELOAD=librocksdb.so $MYTOPLING_INSTALL_DIR/bin/mysqld \
    --initialize-insecure \
    --datadir=$STORAGE_DIR/mytopling-instance-1 \
    --skip-grant-tables
chown mysql:mysql -R $STORAGE_DIR/mytopling-instance-1
chown mysql:mysql -R $STORAGE_DIR/{mytopling-instance-1,log-bin,wal}
```

## 启动 MyTopling
 **注意** 先修改 `/storage/mytopling-scripts/mytopling-community.json`
 中的 `http_workers` 为你的计算服务器地址，否则不会激活分布式 Compact

 在 `/storage/mytopling-scripts/mytopling-community.json:` 中

 将 `http://10.0.0.1:8000` 修改为你的计算服务器的地址
 ```json
"http_workers": [
    "// 这里修改为 dcompact-worker 服务器的地址",
    "http://10.0.0.1:8000"
],
 ```
上面修改完之后, 启动 MyTopling:
```bash
# 使用 root 用户启动脚本并自动切换到 mysql 启动 MyTopling 进程
sudo bash /storage/mytopling-scripts/start-mysqld.sh

```

或者不想使用 root 执行脚本, 需要显式指定 mysql 用户

```bash
sudo ulimit -n 100000
chmod +x /storage/mytopling-scripts/start-mysqld.sh
su mysql -s /storage/mytopling-scripts/start-mysqld.sh
```

### 连接 mysql
```bash
# 连接 mysql
mysql -S /tmp/mysql.sock
```

# 其他信息
* 关于主从同步
    * 修改启动脚本中的 GTID mode 相关选项以及 server-id 后, MyTopling 可以直接作为从库，和经典 MySQL 主从同步表现相同
    * 如果让 MyTopling 作为主库, 标准 MySQL 作为从库，需要删除启动选项中的 `--binlog-ddl-only=ON`。注意：修改此选项会导致 binlog 体积增加，增加后的 binlog 大小将和经典 MySQL 的 binlog 大小相同。
    * MyTopling **支持 shared-everything 架构的主从同步**，此时主从同步不需要复制数据，相关配置文档正在编写中。
* 计算集群的弹性伸缩

dcompact 集群支持计算节点的弹性伸缩和 NAS 的动态挂载，但是需要配置 nginx 转发服务器并修改相关选项，相应文档编写中
* Grafana 相关指标监控

ToplingDB 社区版为 Rocksdb 提供了 Grafana 监控接口，用户可以 [自行配置监控](https://github.com/topling/rockside/wiki)
* 引擎 web 监控

按照本文档进行配置，用户可以访问 `http://mysql-instance-1-host:8000` 来查看引擎监控 [相关文档](https://github.com/topling/rockside/wiki/WebView)
* 首次连接后的操作

MySQL 初始化之后默认只能在本机使用 root 账户连接，用户需要自行创建用户供其他用户连接。相关事项请自行查看 MySQL 官方文档。


### [English version](https://github.com/topling/mytopling-wiki-en/wiki/Shared-Everything-With-Gluster)

本文档演示了使用 Gluster 创建三副本镜像卷，并在这个卷上创建一个 MyTopling Shared Storage 实例。
本章可以作为 [私有化部署](./Home.md) 的补充。

# 1. 运行环境
本文档的演示环境使用 RedHat 系的 AlmaLinux 8.6 实机操作，兼容 Rocky Linux 8 。
由于 CentOS8 已停止支持，CentOS7 的依赖库过于陈旧。
建议使用 AlmaLinux 8 或 Rocky Linux 8。未在 RHEL9 系列的机器上测试。

Alibaba Cloud Linux 删除了 centos-release-gluster* 安装 Gluster 需要自行配置软件源。

# 2. 安装 Gluster
本节可以作为 [私有化部署](Home) 环境的前置。完成本节操作后，可以提供一个挂载到 /nfs/mynfs 的共享盘。
## 2.1 准备硬件环境
* 四台安装了 AlmaLinux 8 的主机，内网互通，推荐万兆以上以太网互联
* 其中三台 (mytopling-instance-[1-3]) 拥有一块挂载到 /nvme1 的固态硬盘，硬盘格式化为 xfs
* 为内网 DNS 设置为如下内容:
```
<mytopling-instance-1 的 ip>  mytopling-instance-1.mytopling.in
<mytopling-instance-2 的 ip>  mytopling-instance-2.mytopling.in
<mytopling-instance-3 的 ip>  mytopling-instance-3.mytopling.in
<dcompact-instance-1  的 ip>   dcompact-instance-1.mytopling.in
```
如果没有 DNS 服务器，将上面内容添加到每一台主机的 /etc/hosts 下

注：如果没有特别说明，本文后文提到的三台主机特指 `mytopling-instance-1`，`mytopling-instance-2`，`mytopling-instance-3`
## 2.2 在 MyTopling 主机上安装 Gluster 并配置
在三台主机 (mytopling-instance\[1-3\]) 上分别执行以安装 Gluster 服务:
```bash
sudo yum install centos-release-gluster9 -y
# centos-release-gluster 引用了废弃源，因此需要替换
sudo sed -i "s|mirrorlist=|#mirrorlist=|g" /etc/yum.repos.d/CentOS-*
sudo sed -i 's|#baseurl=http://mirror.centos.org/$contentdir|baseurl=http://vault.centos.org/centos|g' /etc/yum.repos.d/CentOS-*
# 安装 Gluster
sudo yum install glusterfs-server glusterfs-fuse -y
# 启动 gluster 进程
sudo systemctl enable glusterd --now
sudo systemctl enable glusterfsd --now
```
安装好之后，在 mytopling-instance-1 上执行:
```bash
#只需要在 instance-1 上执行以下几条指令
#注意, 此时 instance-[1-3] 上的 ssd 应该已经挂载到 /nvme1 下，参见上一章，准备硬件环境
sudo gluster peer probe mytopling-instance-2.mytopling.in
sudo gluster peer probe mytopling-instance-3.mytopling.in
sudo gluster volume create mytopling-volume replica 3 \
        mytopling-instance-1.mytopling.in:/nvme1/gluster \
        mytopling-instance-2.mytopling.in:/nvme1/gluster \
        mytopling-instance-3.mytopling.in:/nvme1/gluster force
sudo gluster volume start mytopling-volume
```
此时新建的 Gluster 三副本镜像卷可用, 在三台主机上分别执行下面命令，执行将之挂载到 `/mnt/mynfs` 下:
```bash
#三台主机执行下述命令
sudo mkdir /mnt/mynfs -p
sudo mount -t glusterfs localhost:/mytopling-volume /mnt/mynfs
```
## 2.2 在 dcompact 主机上安装 Gluster 并配置
```bash
sudo yum install centos-release-gluster9 -y
# centos-release-gluster 引用了废弃源，因此需要替换
sudo sed -i "s|mirrorlist=|#mirrorlist=|g" /etc/yum.repos.d/CentOS-*
sudo sed -i 's|#baseurl=http://mirror.centos.org/$contentdir|baseurl=http://vault.centos.org/centos|g' /etc/yum.repos.d/CentOS-*
# 安装 Gluster-fuse
sudo yum install glusterfs-fuse -y
# 挂载共享存储
sudo mkdir /mnt/mynfs -p
# dcompact 端已开启 dynamic mount, 因此此行挂载命令不是必须的
# sudo mount -t glusterfs mytopling-instance-1.mytopling.in:/mytopling-volume /mnt/mynfs
```
此时运行环境等效于 [私有化部署](Home) 开篇要求的共享存储运行环境。
# 3. 编译安装 MyTopling
参见 [私有化部署](Home) 第二节，[在编译机上 clone 代码并编译](Home.md#2-在编译机上-clone-代码并编译)。
在编译机上挂载共享存储可以使用上一节 [在 dcompact 主机上安装 Gluster 并配置](#22-在-dcompact-主机上安装-gluster-并配置) 中的命令。
执行完成后，MyTopling 应该被安装到 `/mnt/mynfs/opt` 下。

注意，执行本文的流程**不要执行**[私有化部署](Home) 中**第二节之后的指令**，否则主从可能部署失败!

# 4. 配置运行环境
在**所有四台主机**上分别执行以安装依赖并创建数据库用户:
```bash
sudo yum config-manager --set-enabled powertools
sudo yum install libaio liburing gflags libcurl -y
sudo groupadd -g 27 mysql
sudo useradd mysql -u 27 -g 27 --no-create-home -s /sbin/nologin
```
# 5. 启动数据库
## 5.1 启动 dcompact 服务
在 dcompact-instance-1 上运行
```bash
# 在 dcompact 服务器启动计算进程
sudo bash /mnt/mynfs/opt/mytopling-scripts/cluster/start-dcompact-instance-1.sh
```
## 5.2 初始化主库并启动
在 mytopling-instance-1 上执行以初始化数据库:
```bash
export LD_LIBRARY_PATH=/mnt/mynfs/opt/lib
export ROCKSDB_KICK_OUT_OPTIONS_FILE=1
export TOPLING_SIDEPLUGIN_CONF=/mnt/mynfs/opt/mytopling-scripts/cluster/mytopling-insatnce-1.json
sudo mkdir -p /mnt/mynfs/{datadir,log-bin,wal}/mytopling-instance-1
sudo mkdir -p /mnt/mynfs/infolog/mytopling-instance-1/stdlog
sudo cp /mnt/mynfs/opt/mytopling-scripts/{index.html,style.css} /mnt/mynfs/infolog/mytopling-instance-1
sudo LD_LIBRARY_PATH=$LD_LIBRARY_PATH /mnt/mynfs/opt/bin/mysqld --initialize-insecure --skip-grant-tables \
    --datadir=/mnt/mynfs/datadir/mytopling-instance-1
sudo chown mysql:mysql -R /mnt/mynfs/{datadir,log-bin,wal,infolog}/mytopling-instance-1
```
在启动进程前，建议检测 dcompact 服务器的可用性:
```bash
curl http://dcompact-instance-1.mytopling.in:8000
```
应该返回一串 HTML 字符串

启动 MyTopling 数据库服务进程:
```bash
# 使用 root 用户 启动脚本并自动切换到 mysql 启动 MyTopling 进程
sudo bash /mnt/mynfs/opt/mytopling-scripts/cluster/start-mytopling-instance-1.sh
```
或者不想使用 root 执行脚本, 需要显式指定 mysql 用户
```bash
sudo ulimit -n 100000
sudo chmod +x /mnt/mynfs/opt/mytopling-scripts/start-mytopling-instance.sh
su mysql -s /mnt/mynfs/opt/mytopling-scripts/cluster/start-mytopling-instance-1.sh
```
启动成功后，创建同步用户。
```bash
# 这里使用 sync 使用低复杂度密码，生产环境请自行修改
/mnt/mynfs/opt/bin/mysql -u root -e "CREATE USER IF NOT EXISTS'sync'@'%'IDENTIFIED BY'sync';"
/mnt/mynfs/opt/bin/mysql -u root -e "GRANT SELECT, REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO'sync'@'%'"
/mnt/mynfs/opt/bin/mysql -u root -e "flush privileges"
```
## 4.3 初始化从库并启动:
注意，在初始化从库的过程中，不要对主库进行 DDL 操作，否则主从创建可能失败。
初始化第一台从库并启动:
```bash
sudo mkdir /mnt/mynfs/{datadir,infolog}/mytopling-instance-2 -p
sudo cp /mnt/mynfs/datadir/mytopling-instance-1/* /mnt/mynfs/datadir/mytopling-instance-2/ -r
sudo cp /mnt/mynfs/opt/mytopling-scripts/{index.html,style.css} /mnt/mynfs/infolog/mytopling-instance-2
sudo chown mysql:mysql -R /mnt/mynfs/{datadir,infolog}/mytopling-instance-2
sudo sed -i "/^server-uuid/cserver-uuid=`uuidgen`" /mnt/mynfs/datadir/mytopling-instance-2/auto.cnf
sudo /mnt/mynfs/opt/mytopling-scripts/cluster/start-mytopling-instance-2.sh
```
启动从库后，设置主从:
```bash
/mnt/mynfs/opt/bin/mysql -e "change master to MASTER_HOST='mytopling-instance-1.mytopling.in',MASTER_USER='sync',MASTER_PASSWORD='sync',MASTER_AUTO_POSITION=1"
/mnt/mynfs/opt/bin/mysql -e "start slave"
```
至此，第一个从库 (mytopling-instance-2) 设置完成，可以使用 `/mnt/mynfs/opt/bin/mysql -e "show slave status\G"` 查看从库运行状态。

现在初始化第二个从库 (mytopling-instance-3)：
```bash
sudo mkdir /mnt/mynfs/{datadir,infolog}/mytopling-instance-3 -p
sudo cp /mnt/mynfs/datadir/mytopling-instance-1/* /mnt/mynfs/datadir/mytopling-instance-3/ -r
sudo cp /mnt/mynfs/opt/mytopling-scripts/{index.html,style.css} /mnt/mynfs/infolog/mytopling-instance-2
sudo chown mysql:mysql -R /mnt/mynfs/{datadir,infolog}/mytopling-instance-3
sudo sed -i "/^server-uuid/cserver-uuid=`uuidgen`" /mnt/mynfs/datadir/mytopling-instance-3/auto.cnf
sudo /mnt/mynfs/opt/mytopling-scripts/cluster/start-mytopling-instance-3.sh
```
启动从库后，设置主从:
```bash
/mnt/mynfs/opt/bin/mysql -e "change master to MASTER_HOST='mytopling-instance-1.mytopling.in',MASTER_USER='sync',MASTER_PASSWORD='sync',MASTER_AUTO_POSITION=1"
/mnt/mynfs/opt/bin/mysql -e "start slave"
```
至此，第二个从库 (mytopling-instance-3) 设置完成。

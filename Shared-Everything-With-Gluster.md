本文档演示了使用 Gluster 创建三副本镜像卷，并在这个卷上创建一个 MyTopling shared nothing 的环境。
本章可以作为 [私有化部署](Home.md) 的补充。

# 1. 运行环境
本文档的演示环境使用 RedHat 系的 AlmaLinux 8.6 实机操作，兼容 Rocky Linux 8 。
由于 CentOS8 已停止支持，CentOS7 的依赖库过于陈旧。
建议使用 AlmaLinux 8 或 Rocky Linux 8。未在 RHEL9 系列的机器上测试。

Alibaba Cloud Linux 删除了 centos-release-gluster* 安装 Gluster 需要自行配置软件源。

# 2. 安装 Gluster
## 2.1 准备硬件环境
* 四台安装了 AlmaLinux 8 的主机，内网互通，推荐万兆以上以太网互联
* 其中三台拥有一块挂载到 /nvme1 的固态硬盘，硬盘格式化为 xfs
* 为内网 DNS 设置为如下内容:
```
<mytopling-instance-1 的 ip>  mytopling-instance-1.mytopling.in
<mytopling-instance-2 的 ip>  mytopling-instance-2.mytopling.in
<mytopling-instance-3 的 ip>  mytopling-instance-3.mytopling.in
<dcompact 服务器的 ip>        dcompact-1.mytopling.in
```
如果没有 DNS 服务器，将上面内容添加到 / etc/hosts 下

注：如果没有特别说明，本文后文提到的三台主机特指 `mytopling-instance-1`，`mytopling-instance-2`，`mytopling-instance-3`
## 2.2 在 MyTopling 主机上安装 Gluster 并配置
在三台主机 (mytopling-instance\[1-3\]) 上分别执行:
```bash
yum install centos-release-gluster9 -y
# centos-release-gluster 引用了废弃源，因此需要替换
sed -i -e "s|mirrorlist=|#mirrorlist=|g" /etc/yum.repos.d/CentOS-*
sed -i 's|#baseurl=http://mirror.centos.org/$contentdir|baseurl=http://vault.centos.org/centos|g' /etc/yum.repos.d/CentOS-*
# 安装 Gluster
yum install glusterfs-server glusterfs-fuse -y
# 启动 gluster 进程
systemctl enable glusterd --now
systemctl enable glusterfsd --now
```
安装好之后，在主机 1 上执行:
```bash
gluster peer probe \
    mytopling-instance-2.mytopling.in \
    mytopling-instance-3.mytopling.in
gluster volume create mytopling-volume replica 3 \
        mytopling-instance-1.mytopling.in:/nvme1/gluster \
        mytopling-instance-2.mytopling.in:/nvme1/gluster \
        mytopling-instance-3.mytopling.in:/nvme1/gluster force
gluster volume start mytopling-volume
```
此时新建的 Gluster 三副本镜像卷可用, 在三台主机上分别执行下面命令，执行将之挂载到 `/mnt/mynfs` 下:
```bash
mkdir /mnt/mynfs -p
mount -t glusterfs localhost:/mytopling-volume /mnt/mynfs
```
此时运行环境等效于 [私有化部署](Home) 开篇要求的共享存储运行环境
## 2.2 在 Dcompact 主机上安装 Gluster 并配置
```bash
yum install centos-release-gluster9 -y
# centos-release-gluster 引用了废弃源，因此需要替换
sed -i -e "s|mirrorlist=|#mirrorlist=|g" /etc/yum.repos.d/CentOS-*
sed -i 's|#baseurl=http://mirror.centos.org/$contentdir|baseurl=http://vault.centos.org/centos|g' /etc/yum.repos.d/CentOS-*
# 安装 Gluster-fuse
yum install glusterfs-fuse -y
# 挂载共享存储
mkdir /mnt/mynfs -p
mount -t glusterfs mytopling-instance-1.mytopling.in:/mytopling-volume /mnt/mynfs
```
# 3. 编译安装 MyTopling
参见 [私有化部署](Home) 第二节，` 在编译机上 clone 代码并编译 `。
在编译机上挂载共享存储可以使用上一节 ` 在 Dcompact 主机上安装 Gluster 并配置 ` 中的命令。
执行完成后，MyTopling 应该被安装到 `/mnt/mynfs/opt` 下。

注意，执行本文的流程 **不要执行** [私有化部署](Home) 中第 **二节之后的指令**，否则主从可能部署失败!

4. 部署 dcompact 主机

# 5. 启动主库
## 5.1 在四台主机上创建 MySQL 用户
在四每台主机上分别执行:
```bash
sudo groupadd -g 27 mysql
sudo useradd mysql -u 27 -g 27 --no-create-home -s /sbin/nologin
```
## 5.2 初始化主库并启动
在 mytopling-instance-1 上执行以初始化数据库:
```bash
export LD_LIBRARY_PATH=/mnt/mynfs/opt/lib
export ROCKSDB_KICK_OUT_OPTIONS_FILE=1
export TOPLING_SIDEPLUGIN_CONF=TOPLING_SIDEPLUGIN_CONF=/mnt/mynfs/opt/mytopling-scripts/cluster/mytopling-community-master.json
mkdir -p /mnt/mynfs/{datadir,log-bin,wal}/mytopling-instance-1
/mnt/mynfs/opt/bin/mysqld --initialize-insecure --skip-grant-tables \
    --datadir=/mnt/mynfs/datadir/mytopling-instance-1
chown mysql:mysql -R /mnt/mynfs/{datadir,log-bin,wal}/mytopling-instance-1
启动 MyTopling 数据库服务进程:
```bash
# 使用 root 用户 启动脚本并自动切换到 mysql 启动 MyTopling 进程
sudo bash /mnt/mynfs/opt/mytopling-scripts/cluster/start-mysqld-1.sh
```
或者不想使用 root 执行脚本, 需要显式指定 mysql 用户
```bash
sudo ulimit -n 100000
chmod +x /mnt/mynfs/opt/mytopling-scripts/start-mysqld.sh
su mysql -s /mnt/mynfs/opt/mytopling-scripts/cluster/start-mysqld-1.sh
```
启动成功后，创建同步用户。
```bash
mysql -S /tmp/mysql -e CREATE USER IF NOT EXISTS 'sync'@'%' IDENTIFIED BY 'sync';
mysql -S /tmp/mysql -e GRANT SELECT, REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'sync'@'%'
mysql -S /tmp/mysql -e flush privileges
```
## 4.3 初始化从库并启动:
注意，在初始化从库的过程中，不要对主库进行 DDL 操作，否则主从创建可能失败。
初始化从库并启动:
```bash
mkdir /mnt/mynfs/datadir/mytopling-instance-2
cp /mnt/mynfs/datadir/mytopling-instance-1/* /mnt/mynfs/datadir/mytopling-instance-2 -r
chown mysql:mysql -R /mnt/mynfs/{datadir,datadir}/mytopling-instance-2
sed -i "/^server-uuid/cserver-uuid=`uuidgen`" /mnt/mynfs/datadir/mytopling-instance-2/auto.cnf
/mnt/mynfs/opt/mytopling-scripts/cluster/start-mysqld-2.sh
```
启动从库后，设置主从:
```bash
获取主库的的 binlog 名字和偏移:
mysql -S /tmp/mysql -e "show master status;"
mysql -S /tmp/mysql -e "change master to MASTER_HOST='mytopling-instance-1.mytopling.in',MASTER_USER='sync',MASTER_PASSWORD='sync',MASTER_AUTO_POSITION=1"
```
至此，第一个从库 (mytopling-instance-2) 设置完成，可以使用 `mysql -S /tmp/mysql -e "show slave status\G"` 查看从库运行状态。

现在初始化第二个从库 (mytopling-instance-3)：
```bash
mkdir /mnt/mynfs/datadir/mytopling-instance-3
cp /mnt/mynfs/datadir/mytopling-instance-1/* /mnt/mynfs/datadir/mytopling-instance-3 -r
chown mysql:mysql -R /mnt/mynfs/{datadir,datadir}/mytopling-instance-3
sed -i "/^server-uuid/cserver-uuid=`uuidgen`" /mnt/mynfs/datadir/mytopling-instance-3/auto.cnf
/mnt/mynfs/opt/mytopling-scripts/cluster/start-mysqld-3.sh
```
启动从库后，设置主从:
```bash
获取主库的的 binlog 名字和偏移:
mysql -S /tmp/mysql -e "show master status;"
mysql -S /tmp/mysql -e "change master to MASTER_HOST='mytopling-instance-1.mytopling.in',MASTER_USER='sync',MASTER_PASSWORD='sync',MASTER_AUTO_POSITION=1"
```
至此，第二个从库 (mytopling-instance-3) 设置完成。

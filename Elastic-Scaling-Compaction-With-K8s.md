本文档演示了如何使用k8s实现远程Compact集群的弹性伸缩。 

## 1. 前置条件
1.已经部署好的 k8s

2.预定义的私有dns或写入hosts



## 2. 导入私有镜像

社区版用户可以使用
```bash
# 下载
docker save dcompact:latest | gzip > docker dcompact.tar.gz
docker save nginx-labour:latest | gzip > docker nginx-labour.tar.gz
```
在 docker-registry.mytopling.in 上执行:
```bash
# 在 docker-registry.mytopling.in 上执行:
docker load < dcompact.tar.gz
docker load < nginx-labour.tar.gz
```
企业版用户请联系客服获取镜像 tar 包导入 

## 3. 启动dcompact服务
```bash
kubectl -f mytopling-depoly/Elastic-Dcompact/k8s/dcompact-community.yaml
# 企业版用户使用
# kubectl -f mytopling-depoly/Elastic-Dcompact/k8s/dcompact-enterprise.yaml
```

## 4. 查看性能监控
服务启动后几分钟，可以查看效果
```bash
kubectl get hpa
```
应当打印形如:
```
NAME           REFERENCE                        TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
dcompact-hpa   Deployment/dcompact-deployment  3%/80%   2         10        2          38m
```
表示服务正常启动

如果 TARGETS 出现`<unknown>`字样可能是监控相关未安装

可以使用`kubectl -f mytopling-depoly/Elastic-Dcompact/k8s/metrics-server-components.yaml`安装HA相关服务


## 5.限制单个 POD资源使用量:
查看使用的 `dcompact-*.yaml`
删除容器中的注释:
```yaml
        #resources:
        #  limits:
        #    cpu: 16
        #    memory: 32G
```
上述配置中限制每个POD使用16个核心和32G内存，取消注释后，限制生效。将基于POD弹性伸缩

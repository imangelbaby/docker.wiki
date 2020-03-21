Docker常用指令
1.启动
docker start 容器名
2.删除
docker rm 容器名
3.停止所容器
docker stop $(docker ps -a -q) docker rm $(docker ps -a -q)
4.docker build -t 名称 .
Usage:docker build [OPTIONS] PATH | URL | -
OPTIONS:
-t ，--tag list  #构建后的镜像名称
-f， --file string #指定Dockerfiile文件位置
示例:
1，docker build .
2，docker build -t redis:v1 .
3，docker build -t redis:v2 -f /path/Dockerfile /path
一般常用第2种方式构建，我们在构建时都会切换到Dockerfile文件的目录下进行构建，所以不需要指定-f参 5.进入容器

docker network ls 查看默认的网络

第一步：运行 docker build -t redis-test .  #注意后面的点
第二步：设置 docker network create --subnet=192.168.1.0/24 redis-network

第二步： docker  run -itd -v /Users/apple/Downloads/docker/redis/master:/usr/src/redis -p6380:6379 --network=redis-network --ip=192.168.1.2  --name redis-master redis #运行主服务

第三步：docker  run -itd -v /Users/apple/Downloads/docker/redis/slave:/usr/src/redis -p6381:6379 --network=redis-network --ip=192.168.1.3  --name redis-slave redis #运行从服务

/usr/src/redis #路径是对应dockerfile

-d: 后台运行容器，并返回容器ID;
-i: 以交互模式运行容器，通常与 -t 同时使用;
-p: 端口映射，格式为:主机(宿主)端口:容器端口
-t: 为容器重新分配一个伪输入终端，通常与 -i 同时使用;
-V: 为容器挂载目录，比如 /usr/docker/data:/data 前者为数宿主机目录后者为容器内目录 --ip: 为容器制定一个固定的ip
--net: 指定网络模式
这样，我们创建了2个容器，来一起查看下结果 docker ps -a
查看容器ip地址
docker network inspect redis-network
第四步：docker exec -it redis-master /bin/bash  #进入主服务

第五步：docker exec -it redis-master /bin/bash  #进入从服务
第六步：SLAVEOF 192.168.1.2 6380 #从服务器运行，ip及端口是主服务器的
第七步：info replication 从服务器查看主从是否成功
master_link_ status: up #up配置成功，down失败

>  java 查询程序：[yuehai-tool-1.0-SNAPSHOT-jar-with-dependencies.jar](attachments/yuehai-tool-1.0-SNAPSHOT-jar-with-dependencies.jar)

# 1、docker 部署

1. 为防止容器意外停止后数据丢失，首先在宿主机创建目录：
	1. jar 包目录：`/home/docker/volumes/services/other/n2n-query-yuehai-tool/`
	2. 下载 java 工具类 [yuehai-tool-1.0-SNAPSHOT-jar-with-dependencies.jar](attachments/yuehai-tool-1.0-SNAPSHOT-jar-with-dependencies.jar) 放入其中
2. 使用 docker run 部署：

```shell
docker run -d \
-e TZ=Asia/Shanghai \
-v /home/docker/volumes/services/other/n2n-query-yuehai-tool:/container/path \
--network=container:n2n-supernode \
--restart=unless-stopped \
--name n2n-query-yuehai-tool \
openjdk:21 \
java -jar /container/path/yuehai-tool-1.0-SNAPSHOT-jar-with-dependencies.jar
```

3. 使用 `docker-compose.yml` 部署：

```yaml
# 定义所有要管理的服务（容器）
services:
    # 定义一个名为 n2n-query-yuehai-tool 的服务
    n2n-query-yuehai-tool:
        # 指定该服务使用的 Docker 镜像及其标签（版本）
        image: openjdk:21
        # 设置容器的固定名称，方便识别和管理
        container_name: n2n-query-yuehai-tool
        # 定义容器的重启策略：除非手动停止，否则总是在退出或宿主机重启时自动重启
        restart: unless-stopped
        # 设置网络模式，此容器将直接使用 n2n-supernode 服务的网络，共享同一个 IP 地址和端口空间
        # 请确保 n2n-supernode 这个容器名称正确
        network_mode: "service:n2n-supernode"
        # 定义环境变量
        environment:
            # 设置容器的时区为上海
            - TZ=Asia/Shanghai
        # 定义数据卷挂载规则
        volumes:
            # jar 包目录
            - /home/docker/volumes/services/other/n2n-query-yuehai-tool:/container/path
        # 指定容器启动时执行的命令：运行指定的 Jar 文件
        command: java -jar /container/path/yuehai-tool-1.0-SNAPSHOT-jar-with-dependencies.jar
```

# 2、ubuntu 直接安装

1. 创建目录：`/home/docker/volumes/services/other/n2n-query-yuehai-tool`，下载 java 工具类 [yuehai-tool-1.0-SNAPSHOT-jar-with-dependencies.jar](attachments/yuehai-tool-1.0-SNAPSHOT-jar-with-dependencies.jar) 放入其中
2. 安装 JDK 21；若是安装过程中让选择时区，第一次选择 5 是亚洲，第二次选择 69 是上海

```shell
apt install openjdk-21-jdk
```

3. 通过检查 Java 版本来验证是否成功安装了 JDK

```shell
java -version
```

4. 出现如下输出表示安装成功

```shell
root@734c23cee573:/# java -version
openjdk version "21.0.4" 2024-07-16
OpenJDK Runtime Environment (build 21.0.4+7-Ubuntu-1ubuntu224.04)
OpenJDK 64-Bit Server VM (build 21.0.4+7-Ubuntu-1ubuntu224.04, mixed mode, sharing)
root@734c23cee573:/# 
```

5. 进入 `/home/docker/volumes/services/other/n2n-query-yuehai-tool` 目录

```shell
cd /home/docker/volumes/services/other/n2n-query-yuehai-tool
```

6. 启动 jar：

```shell
nohup java -jar yuehai-tool-1.0-SNAPSHOT-jar-with-dependencies.jar >> yuehai-tool.log 2>&1 &
```

# 3、访问

1. 访问测试：http://ip:41900/static/n2n-edge-query.html

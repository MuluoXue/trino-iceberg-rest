  **中文文档**  |  **[English document](https://gitee.com/mliluo/trino-iceberg-rest/blob/master/README.en.md)**  

# Trino 和 Iceberg REST Catalog 演示项目

本项目提供了一个完整的演示环境，展示如何使用 Trino 查询通过 Iceberg REST Catalog 管理的数据湖表。项目包含了 MySQL 和 PostgreSQL 两种元数据存储后端的实现。


## 项目概述

此演示项目包含以下组件：

- **Trino**: 分布式 SQL 引擎，用于查询 Iceberg 表
- **Iceberg REST Catalog**: 提供 Iceberg 元数据管理的 REST 服务
- **MinIO**: S3 兼容的对象存储，用于存储数据文件
- **MySQL/PostgreSQL**: 存储 Iceberg 元数据的数据库

项目提供了两个版本：
- `trino-iceberg-rest-mysql`: 使用 MySQL 作为元数据存储
- `trino-iceberg-rest-postgres`: 使用 PostgreSQL 作为元数据存储

注意： mysql版本的iceberg-rest 是自己通过Dockerfile.iceberg 自己编译出来的，tabulario/iceberg-rest 默认是使用pg当做元数据的数据库的

## Docker images 下载
> 如果下载不下来可以使用
- 通过网盘分享的文件：trino.tar
  链接: https://pan.baidu.com/s/10H1tia_ottUUYm_efvkOqg?pwd=c7we
- 通过网盘分享的文件：tabulario-iceberg-rest-mysql.tar
  链接: https://pan.baidu.com/s/1nvRbkOA7c3G3fs4zDUm3Pg?pwd=bddy
- 通过网盘分享的文件：minio.tar
  链接: https://pan.baidu.com/s/1XeP_kqdVltV8YzmeqBw7hQ?pwd=mdb2
- 通过网盘分享的文件：minio_mc.tar
  链接: https://pan.baidu.com/s/1Hse-sRYQXcDYtyuo3hYU_Q?pwd=bjhc

Docker image 使用方式
   ```bash
# 按照顺序执行，每个执行后需要等待一会
sudo docker load -i iceberg-rest-mysql.tar
sudo docker load -i minio_mc.tar
sudo docker load -i minio.tar
sudo docker load -i trino.tar
   ```

## 环境要求

- Docker
- Docker Compose

## 快速开始

### MySQL 版本

1. 进入 MySQL 版本目录:
   ```bash
   cd trino-iceberg-rest-mysql
   ```

2. 启动服务:
   ```bash
   docker compose up -d
   ```

3. 初始化测试模式:
   ```bash
   docker exec -it trino trino -f /home/trino/test-schema.sql
   ```

### PostgreSQL 版本

1. 进入 PostgreSQL 版本目录:
   ```bash
   cd trino-iceberg-rest-postgres
   ```

2. 启动服务:
   ```bash
   docker compose up -d
   ```

3. 初始化测试模式:
   ```bash
   docker exec -it trino trino -f /home/trino/test-schema.sql
   ```

## 访问服务

启动完成后，可以通过以下地址访问各个服务：

- **Trino Web UI**: [http://localhost:8080](http://localhost:8080)
- **MinIO 控制台**: [http://localhost:9001](http://localhost:9001) (用户名: `admin`, 密码: `password`)
- **Iceberg REST API**: [http://localhost:8181](http://localhost:8181)

## 执行查询

连接到 Trino CLI 并执行查询：

```bash
docker exec -it trino trino
```

在 Trino CLI 中，您可以执行如下命令查看数据库和表：

```sql
SHOW CATALOGS;
SHOW SCHEMAS FROM iceberg;
SHOW TABLES FROM iceberg.test;
SELECT COUNT(*) FROM iceberg.test.customer;
```

## 架构图

以下是本项目的系统架构示意图：

```mermaid
graph TB
    subgraph "客户端"
        A[Trino CLI/Web UI]
    end
    
    subgraph "服务层"
        B[Trino]
        C[Iceberg REST Catalog]
    end
    
    subgraph "存储层"
        D[MySQL/PostgreSQL]
        E[MinIO (S3)]
    end
    
    A <-- SQL Query --> B
    B <-- Catalog API --> C
    C <-- Metadata --> D
    B <-- Data Access --> E
    C <-- Data Access --> E
```

## 项目特点

- **易于部署**: 使用 Docker Compose 一键部署整个环境
- **多后端支持**: 支持 MySQL 和 PostgreSQL 作为元数据存储
- **标准协议**: 使用 S3 协议进行对象存储访问
- **可扩展性**: 易于扩展和自定义配置
- **生产就绪**: 提供了类似生产环境的架构设计

## 配置说明

- **Trino 配置**: 位于 `trino/iceberg.properties`，配置了 Iceberg 连接器
- **REST Catalog 配置**: 在 `docker-compose.yml` 中通过环境变量配置
- **存储配置**: MinIO 作为本地 S3 兼容存储，用于存放数据文件

## 故障排除

1. 如果遇到连接问题，请确保所有容器都已正确启动：
   ```bash
   docker compose ps
   ```

2. 查看特定服务日志：
   ```bash
   docker compose logs rest
   docker compose logs trino
   docker compose logs minio
   ```

3. 如果初始化测试模式失败，可能是因为 Trino 容器尚未完全启动，请稍等片刻再重试。

## 清理环境

停止并清理所有容器和数据卷：

```bash
# 停止服务
docker compose down

# 删除数据卷（会清除所有数据）
docker compose down -v
```



## 参考资料

- [Trino 官方文档](https://trino.io/docs/current/index.html)
- [Apache Iceberg 官方文档](https://iceberg.apache.org/)
- [Iceberg REST Catalog](https://github.com/tabular/iceberg-rest-catalog)
- [MinIO 官方文档](https://docs.min.io/)

## 联系我
如果使用中有任何问题可随时联系我或提交issue

联系地址： https://www.muluov.com/contactMe


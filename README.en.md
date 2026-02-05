 **English document**  |  **[中文文档](https://gitee.com/mliluo/trino-iceberg-rest/blob/master/README.md)** 

# Trino and Iceberg REST Catalog Demo Project

This project provides a complete demonstration environment showing how to use Trino to query data lake tables managed by Iceberg REST Catalog. The project includes implementations for both MySQL and PostgreSQL as metadata storage backends.

## Project Overview

This demonstration project includes the following components:

- **Trino**: Distributed SQL engine for querying Iceberg tables
- **Iceberg REST Catalog**: REST service providing Iceberg metadata management
- **MinIO**: S3-compatible object storage for storing data files
- **MySQL/PostgreSQL**: Database storing Iceberg metadata

The project provides two versions:
- `trino-iceberg-rest-mysql`: Uses MySQL as metadata storage
- `trino-iceberg-rest-postgres`: Uses PostgreSQL as metadata storage

Note: The MySQL version of iceberg-rest is self-compiled through Dockerfile.iceberg, since tabulario/iceberg-rest defaults to using PostgreSQL as the metadata database.

## Docker Images Download
> If unable to download images, you can use the following
- Shared file via netdisk: trino.tar
  Link: https://pan.baidu.com/s/10H1tia_ottUUYm_efvkOqg?pwd=c7we
- Shared file via netdisk: tabulario-iceberg-rest-mysql.tar
  Link: https://pan.baidu.com/s/1nvRbkOA7c3G3fs4zDUm3Pg?pwd=bddy
- Shared file via netdisk: minio.tar
  Link: https://pan.baidu.com/s/1XeP_kqdVltV8YzmeqBw7hQ?pwd=mdb2
- Shared file via netdisk: minio_mc.tar
  Link: https://pan.baidu.com/s/1Hse-sRYQXcDYtyuo3hYU_Q?pwd=bjhc

Docker image usage:
   ```bash
# Execute in order, wait a moment after each command
sudo docker load -i iceberg-rest-mysql.tar
sudo docker load -i minio_mc.tar
sudo docker load -i minio.tar
sudo docker load -i trino.tar
   ```

## Prerequisites

- Docker
- Docker Compose

## Quick Start

### MySQL Version

1. Enter MySQL version directory:
   ```bash
   cd trino-iceberg-rest-mysql
   ```

2. Start services:
   ```bash
   docker compose up -d
   ```

3. Initialize test schema:
   ```bash
   docker exec -it trino trino -f /home/trino/test-schema.sql
   ```

### PostgreSQL Version

1. Enter PostgreSQL version directory:
   ```bash
   cd trino-iceberg-rest-postgres
   ```

2. Start services:
   ```bash
   docker compose up -d
   ```

3. Initialize test schema:
   ```bash
   docker exec -it trino trino -f /home/trino/test-schema.sql
   ```

## Access Services

After startup is complete, you can access the following services at these addresses:

- **Trino Web UI**: [http://localhost:8080](http://localhost:8080)
- **MinIO Console**: [http://localhost:9001](http://localhost:9001) (Username: `admin`, Password: `password`)
- **Iceberg REST API**: [http://localhost:8181](http://localhost:8181)

## Execute Queries

Connect to Trino CLI and execute queries:

```bash
docker exec -it trino trino
```

In the Trino CLI, you can execute the following commands to view databases and tables:

```sql
SHOW CATALOGS;
SHOW SCHEMAS FROM iceberg;
SHOW TABLES FROM iceberg.test;
SELECT COUNT(*) FROM iceberg.test.customer;
```

## Architecture Diagram

Here is the system architecture diagram for this project:

```mermaid
graph TB
    subgraph "Client"
        A[Trino CLI/Web UI]
    end
    
    subgraph "Service Layer"
        B[Trino]
        C[Iceberg REST Catalog]
    end
    
    subgraph "Storage Layer"
        D[MySQL/PostgreSQL]
        E[MinIO (S3)]
    end
    
    A <-- SQL Query --> B
    B <-- Catalog API --> C
    C <-- Metadata --> D
    B <-- Data Access --> E
    C <-- Data Access --> E
```

## Project Features

- **Easy Deployment**: One-click deployment of the entire environment using Docker Compose
- **Multi-backend Support**: Supports both MySQL and PostgreSQL as metadata storage
- **Standard Protocols**: Uses S3 protocol for object storage access
- **Scalability**: Easy to extend and customize configurations
- **Production Ready**: Provides architecture design similar to production environments

## Configuration Notes

- **Trino Configuration**: Located at `trino/iceberg.properties`, configures the Iceberg connector
- **REST Catalog Configuration**: Configured through environment variables in `docker-compose.yml`
- **Storage Configuration**: MinIO serves as local S3-compatible storage for data files

## Troubleshooting

1. If encountering connection issues, ensure all containers have started correctly:
   ```bash
   docker compose ps
   ```

2. View specific service logs:
   ```bash
   docker compose logs rest
   docker compose logs trino
   docker compose logs minio
   ```

3. If initializing test schema fails, it may be because the Trino container hasn't fully started yet. Wait a moment and try again.

## Clean Up Environment

Stop and clean up all containers and volumes:

```bash
# Stop services
docker compose down

# Remove volumes (will erase all data)
docker compose down -v
```


## References

- [Trino Official Documentation](https://trino.io/docs/current/index.html)
- [Apache Iceberg Official Documentation](https://iceberg.apache.org/)
- [Iceberg REST Catalog](https://github.com/tabular/iceberg-rest-catalog)
- [MinIO Official Documentation](https://docs.min.io/)

## Contact Me
If you have any questions during use, feel free to contact me or submit an issue.

Contact: https://www.muluov.com/contactMe
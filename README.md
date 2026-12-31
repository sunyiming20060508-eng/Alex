# 邻里生活 · 后端单体归档 (`backend`)

> 本目录为早期 Spring Boot 单体版本，仅作归档参考。当前微服务版与全栈代码维护在主仓库的 `backend-cloud/`（对应 GitHub 公开仓库 `linli-life-platform`）。

技术栈：JDK 17、Spring Boot 3.3.5、MyBatis 3.0.4、MySQL 8、Redis。

## 依赖服务

需要运行 MySQL 8（默认库名 `life_service`，表结构由 `src/main/resources/db/migration/` 初始化）和 Redis。

如果在完整工作区中使用 Docker Compose 启动依赖：

```powershell
cd ..\infra
Copy-Item .env.example .env   # 填写数据库与 Redis 密码
docker compose up -d mysql redis
```

## 环境变量

`src/main/resources/application.yml` 中的敏感配置均通过 `${ENV_NAME:默认值}` 读取，不写入真实密钥。本地运行前至少需配置数据库连接密码（`MYSQL_PASSWORD`）。

常用环境变量：

- 数据库：`MYSQL_HOST`、`MYSQL_PORT`、`MYSQL_DATABASE`、`MYSQL_USERNAME`、`MYSQL_PASSWORD`
- 缓存：`REDIS_HOST`、`REDIS_PORT`、`REDIS_PASSWORD`
- 服务与上传：`SERVER_PORT`、`UPLOAD_DIR`、`UPLOAD_PUBLIC_PREFIX`、`UPLOAD_MAX_SIZE_MB`

## 启动

```powershell
$env:MYSQL_PASSWORD = "<你的数据库密码>"
mvn clean spring-boot:run
```

如在 IDE 中直接启动 `LifeServiceApplication`，同样需要在运行配置中注入 `MYSQL_PASSWORD` 等环境变量。

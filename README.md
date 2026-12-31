# 邻里生活 · 早期单体后端归档

> [!NOTE]
> 本仓库保留的是「邻里生活」最早期的 Spring Boot 单体后端原型，目前已停止更新，仅作项目演进归档。  
> 完整的 Spring Cloud 微服务后端、Vue 3 前端与 Java/Python 双轨 AI 导购请前往主仓库查看：  
> **[sunyiming20060508-eng/linli-life-platform](https://github.com/sunyiming20060508-eng/linli-life-platform)**

---

## 演进说明

项目最初从单库单体起步，验证门店、领券、订单与探店社区的基础业务闭环；随后拆分到独立微服务架构（网关、7 个 Java 服务、6 个独立 MySQL 库、Elasticsearch 8、RabbitMQ、Seata AT、Sentinel 与双轨 AI 导购），相关代码与实测文档统一维护在 [linli-life-platform](https://github.com/sunyiming20060508-eng/linli-life-platform)。

- **技术栈**：JDK 17、Spring Boot 3.3.5、MyBatis 3.0.4、MySQL 8、Redis、Flyway

---

## 如需本地运行本归档版本

### 1. 准备依赖服务

本地启动 MySQL 8（库名默认 `life_service`，表结构由 `src/main/resources/db/migration/` 下的迁移脚本初始化）与 Redis。

### 2. 配置环境变量

`src/main/resources/application.yml` 中所有敏感项均通过 `${ENV_NAME:默认值}` 读取，仓库内不包含真实口令。运行前至少配置 `MYSQL_PASSWORD`：

| 类别 | 支持的环境变量 |
|---|---|
| MySQL | `MYSQL_HOST`、`MYSQL_PORT`、`MYSQL_DATABASE`、`MYSQL_USERNAME`、`MYSQL_PASSWORD` |
| Redis | `REDIS_HOST`、`REDIS_PORT`、`REDIS_PASSWORD` |
| 服务与文件上传 | `SERVER_PORT`、`UPLOAD_DIR`、`UPLOAD_PUBLIC_PREFIX`、`UPLOAD_MAX_SIZE_MB` |

### 3. 启动

```powershell
$env:MYSQL_PASSWORD = "<你的数据库密码>"
mvn clean spring-boot:run
```

在 IDE 中直接运行 `LifeServiceApplication` 时，同样需要在运行配置中注入 `MYSQL_PASSWORD` 等环境变量。

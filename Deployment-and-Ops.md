# Deployment and Ops

> 三种部署方式 + 备份恢复 + 验证。完整版见仓库 `README.md` 和 `docs/deploy/`,本 wiki 是浓缩版。

## 三种部署

| 场景 | 方式 | 适合 |
|---|---|---|
| 本机开发 | `make dev-db` + `make dev-backend` + `make dev-frontend` | 开发者 |
| 家庭服务器 / NAS | [Docker Compose 私有部署](#docker-compose-私有部署) | 想掌控数据 |
| 不想运维 | [CloudBase 云托管](#cloudbase-云托管) | 想一键跑起来 |

---

## Docker Compose 私有部署

### 硬件建议

- CPU 2 核+
- 内存 4 GB+
- 磁盘 20 GB+(数据库 + 文件存储,按物品数估算)

### 部署

```bash
git clone https://github.com/KeroroC/zija.git
cd zija
cp .env.example .env
# 必改:
#   ZIJA_POSTGRES_PASSWORD / ZIJA_DB_PASSWORD   设强随机且一致
#   ZIJA_PROFILES_ACTIVE=prod                    生产模式(关 Swagger;Secure Cookie 由 TLS 自动决定)

docker compose --env-file .env up -d --build
docker compose ps        # 三个服务都应该 healthy
```

### 必读配置

| 变量 | 说明 |
|---|---|
| `ZIJA_PROFILES_ACTIVE=prod` | **生产必设** |
| `ZIJA_POSTGRES_PASSWORD` / `ZIJA_DB_PASSWORD` | 强随机 + 一致 |
| `ZIJA_DB_URL` | 保持 `postgres:5432`(Compose 服务名) |
| TLS 反代 | 知家**不处理** TLS 终止;前置 Nginx / Caddy / Traefik,透传 `X-Forwarded-Proto: https`、下发 HSTS |

### 升级

```bash
git pull
docker compose --env-file .env up -d --build
```

数据库迁移由 Flyway 启动时自动应用,**不要**手工跑。

### 数据卷

| 卷名 | 容器路径 | 用途 |
|---|---|---|
| `postgres-data` | `/var/lib/postgresql/data` | PostgreSQL 数据 |
| `zija-files` | `/var/lib/zija/files` | 用户上传文件 |

> 想直接挂在宿主机目录(便于备份)就改 `compose.yaml` 为 bind mount。

---

## CloudBase 云托管

适合不想运维的家庭用户。**单容器 = PostgreSQL + Spring Boot + nginx + 前端静态**,前后端同源同域,无需外部数据库 / VPC / CORS。

- Dockerfile:`Dockerfile.cloudbase`(仓库根)
- 配置:`deploy/cloudbase/default.conf` + `entrypoint.sh`

### ⚠️ 镜像必须是 linux/amd64

CloudBase 节点是 amd64。Apple Silicon 上 `docker build` 默认产 arm64,推送后 pod 拉镜像失败(`ImagePullBackOff: no match for platform`)。

两条路径:

- **方式 A(推荐):云端构建** — 把源码交给 CloudBase 平台,平台用 amd64 构建
- **方式 B:本地交叉构建** — `docker buildx build --platform linux/amd64 --provenance=false -f Dockerfile.cloudbase -t <镜像地址>:<版本号> --push .`。Apple Silicon 走 QEMU,**单次 20-40 分钟**

### 部署步骤

1. CloudBase 环境开「云托管(CloudRun)」(体验版套餐不含,需手动开)
2. 服务配置:
   - 构建上下文 = 仓库根
   - Dockerfile = `Dockerfile.cloudbase`
   - 服务端口 = 8080
   - 规格:CPU 1 / 内存 2 GB / 最小实例 1 / 最大实例 3
3. 环境变量:
   ```
   ZIJA_DB_URL=jdbc:postgresql://127.0.0.1:5432/zija
   ZIJA_DB_USERNAME=postgres
   ZIJA_DB_PASSWORD=postgres
   ZIJA_DB_NAME=zija
   ZIJA_VERSION=cloudbase
   ZIJA_FILE_STORAGE_PATH=/var/lib/zija/files
   MANAGEMENT_HEALTH_MAIL_ENABLED=false
   ```
4. 部署完访问公网域名,自动跳 `/bootstrap` 初始化

### 数据持久化

| 场景 | 数据是否丢 |
|---|---|
| 重部署 / 发新镜像 | **不丢**(实测 `bootstrap` 返 409,`installationId` 不变) |
| 新建实例(节点维护、缩容到 0 后重拉、跨可用区调度) | **丢**(新实例全新磁盘) |
| 环境被删 | **丢** |

> 想要后两种情况也不丢 → 服务配置 `VolumesConf` 把 CFS 卷挂到 `/var/lib/zija/postgresql/data` 与 `/var/lib/zija/files`(同源也可共用)。

---

## 备份与恢复

知家备份**不走应用内部**,宿主机脚本驱动,产物是自包含目录。

### 备份

```bash
make backup-test
```

走 `scripts/backup.sh`:

1. Postgres 容器内 `pg_dump --format=custom` → `db.dump`
2. 从 `flyway_schema_history` 读 schema 版本
3. `/api/v1/system/info` 拿应用版本
4. 遍历 `stored_file` 表从文件卷拷文件
5. 计算 SHA256
6. 生成 `manifest.json`,原子移到最终目录

```
backups/backup_<short-id>_<UTC时间戳>/
  db.dump
  files/
  manifest.json
```

`manifest.json` 关键字段:`schemaVersion` / `appVersion` / `backupId` / `createdAt` / `db.sha256` / `db.byteSize` / `files.checkedCount` / `files.entries[]`(每文件 `storageKey` + `sha256` + `byteSize`) / `files.orphanCount`。

### 恢复验证

```bash
make restore-smoke
```

`scripts/restore.sh` 在**临时空栈**里完成恢复并自动验证(不污染生产栈):

1. 定位 `./backups/` 最新备份目录
2. 独立 Compose 项目(`zija-restore-<timestamp>`)起空 postgres
3. `pg_restore --clean --if-exists`
4. 文件卷拷回
5. 起 web,等 `/actuator/health` 200
6. **三重验证**:
   - `/api/v1/system/info` 的 `version` == manifest `appVersion`
   - `/api/v1/files/integrity-report` 的 `missingCount` / `hashMismatchCount` 均为 0,`checkedCount` == manifest `files.checkedCount`
   - `/api/v1/inventory/consistency-report` 的 `discrepancies` 数组长度为 0
7. 自动清理临时 Compose(含卷)

验证用备份里的 owner 账户登录(默认 `owner@test.com`,密码 `ZIJA_OWNER_PASSWORD`,默认 `TestPass123!`)。

### 真实环境恢复

`make restore-smoke` 是**验证备份**用的。真实恢复:

```bash
docker compose down -v
# 准备 .env(从备份保管处取回)
docker compose up -d postgres
docker compose cp backups/<dir>/db.dump postgres:/tmp/db.dump
docker compose exec -T postgres pg_restore --clean --if-exists \
  -U "${ZIJA_POSTGRES_USER:-zija}" -d "${ZIJA_POSTGRES_DB:-zija}" /tmp/db.dump

docker run --rm \
  -v "$(pwd)/backups/<dir>/files:/src:ro" \
  -v "zija_zija-files:/dst" \
  alpine sh -c 'cp -r /src/. /dst/'

docker compose up -d
curl -sf http://localhost:<port>/actuator/health
```

### 注意事项

- ⚠️ **.env 不在备份里**,自己保管
- ⚠️ 恢复等价全员强制重登(session 表被 `--clean` 清空)
- ⚠️ v1 **只支持** 同版本备份 → 空环境恢复,**不支持** 跨版本升级恢复(ADR-007)
- 备份不阻塞业务,`pg_dump` 一致性快照

---

## 所有者恢复

忘记密码 / 账户被锁:

```bash
make recover-owner
```

容器内以非 Web 模式跑,终端输出一次性恢复链接(`/owner-recovery#token=...`,**15 分钟有效**)。访问后重置密码,旧会话立即失效。

---

## 验证部署

```bash
make verify              # 完整:布局 + 所有测试 + 生产构建 + git diff --check
make compose-smoke       # Compose 全栈健康检查(创建 + 自动清理)
make e2e-smoke           # Playwright 浏览器烟囱测试
```

- `make verify` → 开发者、CI
- `make compose-smoke` → 部署后快速验证

---

## 故障排除起点

| 现象 | 先看 |
|---|---|
| 服务起不来 | `docker compose logs app --tail=50` |
| 健康检查超时 | `/actuator/health` 里的具体子项 |
| 数据库连接错 | `.env` 里 `ZIJA_DB_URL` / `ZIJA_DB_PASSWORD` 是否一致 |
| 备份恢复失败 | `scripts/restore.sh` 输出,对照 `docs/deploy/backup-restore.md` 错误码表 |
| TLS cookie 不带 Secure | 反代有没有透传 `X-Forwarded-Proto: https` |
| CloudBase 拉镜像失败 | 平台是 amd64,你是不是 arm64 推上去的 |
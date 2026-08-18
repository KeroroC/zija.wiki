# API Conventions

> 所有业务端点 `/api/v1`,错误用 RFC 7807 Problem Details,稳定 `errorCode` + `requestId` + 字段级校验错误。

## 路径与版本

- 前缀:`/api/v1`(业务)
- `/actuator/health` — 健康检查(免登录)
- Swagger UI:`ZIJA_PROFILES_ACTIVE != prod` 时启用

## 认证与 CSRF

| 端点 | 公开/鉴权 |
|---|---|
| `POST /api/v1/auth/login` | 公开 |
| `GET /api/v1/auth/csrf` | 公开(拿 CSRF token) |
| `POST /api/v1/household/bootstrap` | 仅未初始化时开放 |
| `GET /api/v1/household/status` | 公开 |
| `POST /api/v1/household/invitations/*/inspect` | 公开 |
| `POST /api/v1/household/invitations/*/redeem` | 公开 |
| `POST /api/v1/owner-recovery/*` | 公开 |
| `GET /api/v1/system/info` | 公开 |
| Swagger UI、actuator health | 公开 |
| **其它一切** | **必须登录** |

- 会话:`ZIJA_SESSION` Cookie(HttpOnly + SameSite=Lax;Secure 由 TLS 反代透传 `X-Forwarded-Proto: https` 后自动带)
- 密码修改后所有会话失效
- CSRF:登录后 `GET /api/v1/auth/csrf` 拿 token,写请求带 `X-XSRF-TOKEN` 头
- 邀请 Token 放 URL **fragment**(`#token=...`),不进入 Nginx 访问日志

## 请求标识

- 每次请求分配 `X-Request-Id`(UUID)
  - 客户端传了就用,校验安全性(防止注入)
  - 没传或传了非法值,后端生成
- 响应头、MDC 日志、错误响应体都带同一个 ID

## 错误格式(RFC 7807)

```json
{
  "type": "https://zija/problems/inventory/insufficient-stock",
  "title": "Insufficient stock",
  "status": 409,
  "detail": "Lot lot-abc at location loc-xyz has only 3, cannot deduct 5",
  "instance": "/api/v1/inventory/movements",
  "errorCode": "INVENTORY_INSUFFICIENT_STOCK",
  "requestId": "550e8400-e29b-41d4-a716-446655440000",
  "fieldErrors": [
    { "field": "quantity", "code": "NotNull", "message": "must not be null" }
  ]
}
```

| 字段 | 含义 |
|---|---|
| `type` | 稳定 URI,定位问题类 |
| `title` | 短描述(国际化友好) |
| `status` | HTTP 状态码 |
| `detail` | 人话(本请求具体怎么了) |
| `instance` | 出错的 endpoint |
| `errorCode` | **稳定**,客户端以此编程 |
| `requestId` | **必须**回显,用于日志关联 |
| `fieldErrors` | 校验失败时填 |

### 常用错误码

| HTTP | 场景 |
|---|---|
| 400 | 请求体非法 / 字段校验失败 |
| 401 | 未登录 / 会话失效 |
| 403 | 已登录但权限不足 |
| 404 | 资源不存在 |
| 409 | 库存不足 / 唯一键冲突 / 状态机非法 |
| 422 | 语义非法(类型对但业务规则拒) |
| 429 | 限流 |
| 500 | 未捕获的内部错误(始终附 `requestId`) |

## 模块 → 端点速查

| 模块 | 端点前缀 |
|---|---|
| `system` | `/api/v1/system`、`/actuator` |
| `identity` | `/api/v1/auth`、`/api/v1/users` |
| `household` | `/api/v1/household`、`/api/v1/owner-recovery` |
| `catalog` | `/api/v1/catalog`、`/api/v1/items` |
| `location` | `/api/v1/locations` |
| `file` | `/api/v1/files`、`/api/v1/attachments` |
| `inventory` | `/api/v1/lots`、`/api/v1/inventory`、`/api/v1/stocktakes` |
| `reminder` | `/api/v1/reminders`、`/api/v1/reminder-rules` |
| `reporting` | `/api/v1/reports`、`/api/v1/search`、`/api/v1/exports` |
| `ai` | `/api/v1/ai/qa`、`/api/v1/ai/knowledge-sources` |

## 幂等性

- 写外部触发的端点(流水创建、邀请创建等)接受 `Idempotency-Key` 请求头
- 服务端 24h 内同 key 同结果返回,不重复执行
- 库存扣减独立守护:幂等 + `SELECT ... FOR UPDATE`

## 列表分页

- Spring Data 风格 `?page=0&size=20&sort=updatedAt,desc`
- 响应包含 `content`、`totalElements`、`totalPages`、`page`、`size`
- 大列表(报表)用游标分页,见具体端点

## 导出

- `GET /api/v1/exports/<entity>.csv?filter=...`
- 当前筛选或全集
- Content-Type: `text/csv; charset=utf-8`,带 UTF-8 BOM
- **只导出,不导入**(阶段六交付边界)

## 完整性报告(Owner only)

```
GET /api/v1/files/integrity-report
→ { checkedCount, missingCount, hashMismatchCount, ... }

GET /api/v1/inventory/consistency-report
→ { discrepancies: [...] }
```

`make restore-smoke` 自动调用这两个端点验证备份。

## OpenAPI

- `ZIJA_PROFILES_ACTIVE != prod` 时挂 Swagger UI(`/swagger-ui.html`)
- 自动从 controller 注解生成
- `OpenApiContractTest` 守护契约稳定性

## 调试

| 现象 | 起点 |
|---|---|
| 500 找不到原因 | 拿响应里的 `requestId`,`grep <requestId>` 后端日志(MDC 自动带上) |
| 401 但明明登录了 | 检查 `ZIJA_SESSION` Cookie 是否被反代剥离,或者 SameSite=Strict 下跨站失败 |
| CSRF 失败 | `GET /api/v1/auth/csrf` 重拿,所有写请求带 `X-XSRF-TOKEN` |
| 错误格式不对 | 看是否被前端 `getJson<T>()` 拦截(底层应该是 RFC 7807) |
# Module Map

> 9 个业务模块,每个一个根包 `com.zija.<module>` + `internal/` 子包。模块根包即公开 Api,`internal` 默认对其它模块不可见。决策详见 [ADR-011](../blob/main/docs/adr/011-modular-monolith-and-module-boundaries.md)。

## 速查表

| 模块 | 包 | 职责 | 依赖 |
|---|---|---|---|
| `system` | `com.zija.system` | 健康检查、安装信息、审计日志基础 | — |
| `identity` | `com.zija.identity` | 认证、用户、会话 | `system` |
| `household` | `com.zija.household` | 家庭管理、bootstrap、邀请、所有者恢复 | `identity`, `system` |
| `catalog` | `com.zija.catalog` | 物品分类、品目 | `household`, `file` |
| `location` | `com.zija.location` | 存储位置、位置归档 | `household` |
| `file` | `com.zija.file` | 文件存储、附件挂载、回收站、永久删除、文件完整性 | `household`, `system` |
| `inventory` | `com.zija.inventory` | 批次、库存位、流水(事实来源)、盘点、幂等性、一致性检查 | `household`, `catalog`, `location`, `file` |
| `reminder` | `com.zija.reminder` | 提醒规则、提醒任务、提醒通知、定时 reconcile | `household`, `catalog`, `inventory`, `system` |
| `reporting` | `com.zija.reporting` | 读模型投影、查询端口、CSV 导出 | `household`, `catalog`, `location`, `inventory`, `system` |
| `ai` | `com.zija.ai` | AI 提供方抽象、Spring AI 适配、家庭问答 | 各方只读查询端口 |

> 注:`ai` 模块在 [ADR-020](../blob/main/docs/adr/020-ai-readonly-boundary-and-answer-grounding.md) 起开始收紧,只通过只读查询端口消费家庭事实,不能直接修改业务。

---

## 包结构(每个模块都一样)

```
com.zija.<module>/
  <Module>Api.java          # 唯一公开接口
  package-info.java         # @ApplicationModule(allowedDependencies=...)
  internal/                 # 实现 —— 其它模块不可见
    <Module>Controller.java
    <Module>Service.java
    persistence/            # Mapper、Entity、XML —— 严格模块内
```

---

## 各模块细节

### `system`

- `/actuator/health`、`/api/v1/system/info`(安装 ID、应用版本、模式)
- 审计日志基础(谁、什么时候、做了什么、目标 ID)
- 决定应用版本是否被用于备份兼容性判断

### `identity`

- 会话型登录:`POST /api/v1/auth/login` + `GET /api/v1/auth/csrf`
- 用户 CRUD、密码改完强制全部会话失效
- 角色:OWNER > ADMIN > MEMBER(权限决策点不在本模块,在 controller 用注解判别)

### `household`

- 家庭初始化 `POST /api/v1/household/bootstrap`(只在未初始化时开放)
- 家庭状态查询
- 邀请:创建 → 一次性 URL(Token 放 URL fragment,不进 Nginx 日志) → 兑换
- 所有者恢复:宿主机命令 `make recover-owner`,生成 15 分钟有效链接

### `catalog`

- 物品(Item):描述「是什么」,可复用
- 归档(archived):用业务状态字段,不删行
- 批量导入预留接口

### `location`

- 存储位置(Location)
- 归档:被引用批次计数 > 0 时禁止归档
- 与物品/批次的弱关联通过批次上的 `location_id`

### `file`(ADR-019)

- 附件(Attachment):任一时刻恰好挂在家庭/物品/批次之一
- 改挂(Remount):换挂载点不重传
- 回收站:删除后保留期内可恢复,到期物理删除,也可主动永久删除
- 封面(Cover):某物品上选定的图片附件,任一时刻至多一个
- 完整性报告:`GET /api/v1/files/integrity-report`(仅 Owner)

### `inventory`(ADR-013/014)

- 批次(Lot):某次购入或独立资产;独立到期、独立库存
- 库存位(Stock Position):某批次在某位置的当前数量,**事实来源**
- 流水(Movement):入库 / 领用 / 报损 / 盘点调整 / 移位 / 冲正 —— **只追加**
- 库存扣减:`SELECT ... FOR UPDATE`,**不用**乐观锁插件
- 幂等键:外部触发走幂等键去重
- 一致性检查:`GET /api/v1/inventory/consistency-report` 验证 `库存位数量 = Σ(入库 - 领用 - 报损 ± 调整 - 移位)` 是否成立
- 盘点(Stocktake):盘出当前数 → 系统生成盘点调整流水

### `reminder`(ADR-016)

- 提醒规则(按物品:低库存阈值;按批次:过期天数窗)
- 提醒任务:reconcile 在事务后建立/刷新/自动关闭,字段:
  - `kind` ∈ {EXPIRY, LOW_STOCK}
  - `status` ∈ {OPEN, SNOOZED, DONE, IGNORED}
  - **任务快照**:建立/刷新那一刻的剩余数量、阈值、提醒窗(物品名不属于快照,展示时从品目读)
- 通知:定时扫描 `OPEN` 任务发送 digest,**时区锁定 `Asia/Shanghai`**

### `reporting`(ADR-004/005)

- **查询端口**:模块 Api 暴露的只读方法,外部模块调用拿事实数据,**不暴露实体/Mapper**
- **投影**:订阅他模块公开事件后,在事务提交后写入的自有扁平读模型表;允许短时间最终一致
- **投影重建**:首次构建、事件丢失补齐、schema 变更后;依赖源模块暴露的拉取/快照端口
- **导出**:CSV,按当前筛选或全集,**只导出,不导入**(阶段六交付边界)
- **全局搜索**:跨物品/品牌/标签/批次号/序列号/位置名的中文子串匹配,**不承诺拼音/语义**

### `ai`(ADR-020 起)

- **只读边界**:AI 模块只通过其他模块的查询端口读家庭事实
- **回答依据(Answer Grounding)**:家庭事实回答 → 标数据来源 + 查询时间;知识来源回答 → 标附件 + 挂载对象 + 内容定位;两者冲突必须分别展示
- **不补答**:缺少可靠依据或来源过期时,明确说"不知道",**不用**模型常识或联网搜索补
- **审计**:最小行为记录(成员、时间、请求 ID、结果、提供方、依据数量),**不保存**问题/回答/上下文

---

## 新增模块的标准动作

1. 创建 `com.zija.<module>` 包 + `internal/` 子包
2. 在根包放 `<Module>Api` 接口,所有跨模块可见的类型都在根包
3. `package-info.java` 加 `@ApplicationModule(allowedDependencies = {"x", "y"})`
4. 写 `ModularityTests`(已有 CI 守护,新模块会被自动检查)
5. 实体/Mapper/XML 全部进 `internal/persistence/`,绝不暴露
6. 公开 DTO 用 record;领域事件字段**只能追加不可删**

详见 [Development](Development#模块化-monolith)。
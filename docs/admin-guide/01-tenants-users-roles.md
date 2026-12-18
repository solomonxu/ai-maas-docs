# 租户、用户与角色

[简体中文](./01-tenants-users-roles.md) | [English](./01-tenants-users-roles.en.md)

> 适用对象：平台管理员（`PLATFORM_ADMIN`）与租户管理员（`TENANT_ADMIN`）
> 前置条件：已登录；平台管理员可跨租户操作，租户管理员仅能查看和管理本租户；首次登录或密码被重置后需先完成改密。
> 风险级别：高（涉及账号启停、角色授权、密码重置与租户生命周期）
> 验证版本：基于当前仓库代码与接口核对（2026-12-15）

## 概述

管理面板中的账号与权限能力由前端 `/admin/**` 页面与 `admin-service`（`/api/v1/admin/**`）共同提供，覆盖三类对象：

- **租户（Tenant）**：平台内隔离单元，承载编码、登录域名、名称、描述、默认角色与预留配额 JSON；默认租户 ID 为 `0`。
- **用户（AdminUser）**：登录账号，归属于某个租户，可关联一个或多个角色；支持启用/停用、软删除、重置密码与首次登录强制改密。
- **角色（Role）**：包含系统内置角色与租户自定义角色；权限以 JSON 表示「模块 → 操作」集合，可在权限矩阵中勾选。

内置角色码固定为 `PLATFORM_ADMIN`、`TENANT_ADMIN`、`TRAINER`、`OBSERVER`，系统内置角色位于默认租户（`tenantId=0`），不可删除。租户自定义角色按租户维护，角色码在租户内唯一。

权限级拦截总开关为系统设置项 `security.permission_enabled`，**默认关闭**；开启后网关按角色权限向业务服务下发拦截头，服务侧对标注 `@RequirePermission` 的接口校验「模块×操作」，平台管理员始终放行。


![租户管理](../images/admin-guide/zh/tenants.png)

*图 1：租户管理*

![用户管理](../images/admin-guide/zh/users.png)

*图 2：用户管理*

## 入口

- 前端入口：左侧菜单或用户菜单中的「管理面板」→ `/admin`；仅 `PLATFORM_ADMIN` / `TENANT_ADMIN` 显示入口。
- 页面路由：
  - 概览：`/admin/overview`
  - 租户管理：`/admin/tenants`（仅平台管理员可见）
  - 用户管理：`/admin/users`
  - 角色管理：`/admin/roles`
  - 智伴模型：`/admin/assistant`
  - GPU 策略：`/admin/policies`
  - 计量与配额：`/admin/usage`
  - 审计日志：`/admin/audit`
  - 体验审计：`/admin/model-audit`
- 本页相关接口：
  - 租户：`GET/POST /api/v1/admin/tenants`、`GET /api/v1/admin/tenants/{id}`、`PUT /api/v1/admin/tenants/{id}`、`PUT /api/v1/admin/tenants/{id}/status?status=`、`DELETE /api/v1/admin/tenants/{id}`、`GET /api/v1/admin/tenants/options`
  - 用户：`GET/POST /api/v1/admin/users`、`GET /api/v1/admin/users/{id}`、`PUT /api/v1/admin/users/{id}`、`PUT /api/v1/admin/users/{id}/status?status=`、`POST /api/v1/admin/users/{id}/reset-password`、`DELETE /api/v1/admin/users/{id}`、`PUT /api/v1/admin/users/{id}/roles`
  - 角色：`GET/POST /api/v1/admin/roles`、`GET/PUT/DELETE /api/v1/admin/roles/{id}`、`GET /api/v1/admin/permissions`
  - 自助改密：`POST /api/v1/admin/me/password`
  - 登录：`POST /api/v1/auth/token`（`username`、`password`、可选 `tenantCode`/`tenantDomain`、`remember`）

## 操作步骤

### 1. 租户管理（仅平台管理员）

1. 进入「管理面板 → 租户管理」；列表按关键字搜索，可查看编码、域名、名称、描述、状态，分页大小默认 10 并在本地记忆。
2. 点击「新建租户」，填写 `code`（必填，最大 64，租户内唯一）、`domain`（可空，保存时自动去空格并转小写，全局唯一）、`name`（必填，最大 128）、`description`、`defaultRole`（可选内置或自定义角色码）。
3. 列表行可执行「详情」「编辑」「停用/启用」「删除」：
   - 编辑可改名称、域名、描述、默认角色与状态（`active` / `disabled`）。
   - 停用后该租户用户无法通过租户编码或域名登录；`id=0` 的默认租户不可停用、不可删除。
   - 删除为软删除，操作前需二次确认。
4. 需要清理登录域名时，编辑时把域名留空并保存。

### 2. 用户管理（平台管理员与租户管理员）

1. 进入「管理面板 → 用户管理」；可按所属租户筛选平台管理员可见的租户范围，按登录名搜索。
2. 点击「新建用户」，填写：
   - `username` 登录名（必填，最大 64，同租户内唯一）；
   - `tenantId` 所属租户（编辑时不可改；租户管理员固定为本租户）；
   - `displayName`、`email`、`description`；
   - `password` 初始密码（前端校验至少 8 位，后端要求 8–64 位）；
   - `roles` 角色勾选（加载当前租户及内置角色列表）。
3. 新建成功后用户状态为 `active`，`mustChangePassword=true`；用户首次登录会被强制弹出改密对话框，未改密前网关仅放行 `/api/v1/auth/**` 与 `/api/v1/admin/me/**`。
4. 列表行操作：
   - 「详情」查看租户、角色、状态、`isPlatformAdmin`、`mustChangePassword`、最后登录时间、创建时间。
   - 「编辑」修改显示名、邮箱、描述、状态与角色；状态或角色变更会请求网关撤销该用户 refresh 会话。
   - 「重置密码」输入新密码（至少 8 位），后端重置为 `mustChangePassword=true` 并撤销现有会话。
   - 「停用/启用」切换 `active` / `disabled`；停用后登录失败，已有会话被撤销。
   - 「删除」为软删除并撤销会话。
5. 未勾选任何角色时，后端按租户 `defaultRole` 回退；租户未配置默认角色则使用 `OBSERVER`。
6. 后端接口 `POST /api/v1/admin/users` 接受 `platformAdmin` 布尔字段，但当前前端新建/编辑弹窗未暴露该开关；需要核对平台管理员标记时以用户详情中的「平台管理员」及实际 JWT 角色为准。

### 3. 角色与权限矩阵

1. 进入「管理面板 → 角色管理」；平台管理员顶部显示租户选择器，默认选中默认租户 `0`（仅内置角色）；租户管理员固定本租户。
2. 新建自定义角色时，平台管理员必须先在租户选择器选中目标租户（`tenantId > 0`）。填写 `code`（保存时转大写，租户内唯一）、`name`、`description`，并在权限矩阵中勾选模块与操作，保存为权限 JSON。
3. 列表行可查看详情、编辑（名称、描述、权限 JSON）和删除自定义角色；系统内置角色（`isSystem=true`）不显示删除按钮，后端也会拒绝删除。
4. 内置角色默认权限预置如下（可通过接口/矩阵查看与调整用户实际绑定角色）：

| 角色码 | 默认权限要点 |
|---|---|
| `PLATFORM_ADMIN` | 全部权限 `{"*":["*"]}`，平台管理员始终放行 |
| `TENANT_ADMIN` | `tenant: read/update`、`user: create/read/update/delete`、`training: create/read/update/pause/delete`、`inference: create/read/update/wake/release/delete`、`gpu: read/release`、`quota: read/update`、`dataset: upload/read/delete`、`assistant: call/read_history/delete_history` |
| `TRAINER` | `training: create/read/update/pause/delete`、`dataset: upload/read/delete`、`inference: read`、`gpu: read`、`quota: read`、`assistant: call/read_history` |
| `OBSERVER` | `training: read`、`inference: read`、`gpu: read`、`quota: read`、`assistant: call/read_history` |

权限目录（`GET /api/v1/admin/permissions`）当前包含模块：`tenant`、`user`、`training`、`inference`、`imagegen`、`gpu`、`quota`、`dataset`、`assistant`、`node`；各模块操作以接口返回为准。

### 4. 开启/关闭权限级拦截

1. 使用管理员账号进入「设置 → 安全」，仅管理员可见该分组。
2. 打开「开启权限级拦截」开关时会出现二次确认，提示先确认各角色权限已配置；确认后更新 `security.permission_enabled=true`。
3. 网关查询角色生效权限并缓存约 10 秒；如 admin-service 查询失败按 fail-closed 处理（开启拦截且无权限）；平台管理员不受拦截。
4. 关闭时再次切换开关即可恢复默认放行行为。

### 5. 修改本人密码

1. 进入「设置 → 账户安全」点击「修改密码」，或首次登录/被重置密码后按强制弹窗操作。
2. 输入旧密码、新密码与确认密码；新密码至少 8 位且不超过 64 位（前端提示 6 位仅为本地下限，最终以后端 8 位校验为准）。
3. 保存成功后 `mustChangePassword` 清零并撤销当前账号会话；强制改密场景会退出登录并回到登录页。

## 字段与权限

| 字段/权限 | 说明 | 默认值 | 风险 |
|---|---|---|---|
| 租户 `code` / `domain` | 租户编码与登录域名；登录解析优先级为编码 > 域名 > 默认租户 ID | 无 / 可空 | 域名重复或错误会阻断对应租户登录 |
| 租户 `status` | `active` / `disabled` | `active` | 停用后租户用户无法登录；默认租户不可停用 |
| 租户 `defaultRole` | 新用户未指定角色时的默认角色码 | 空 | 未配置时回退 `OBSERVER` |
| `quotaJson` | 租户配额 JSON 预留字段 | 空 | 当前配额编辑在「管理面板 → 计量与配额」维护 |
| 用户 `username` | 登录名，同租户唯一 | 无 | 创建后不可修改 |
| 用户 `status` | `active` / `disabled` | `active` | 改为 `disabled` 立即撤销会话并拒绝登录 |
| `mustChangePassword` | 是否强制改密 | 新建/重置后为 `true` | 为真时仅放行鉴权与改密接口 |
| `isPlatformAdmin` | 平台管理员标记 | 否 | 与 JWT 角色共同影响管理范围；系统保护最后一个平台管理员 |
| 角色 `code` | 角色码，自定义角色保存时转大写 | 无 | 租户内唯一；不可修改 |
| 角色 `permissions` | 模块→操作数组的 JSON | `{}`（新建为空矩阵） | 仅在权限拦截开启时生效；配错会导致 403 |
| `security.permission_enabled` | 权限拦截总开关 | `false` | 开启前必须核对角色权限；查询 admin-service 失败按 fail-closed |
| `ADMIN_INITIAL_PASSWORD` | 首次启动播种平台管理员 `admin` 的初始密码 | 无（必填，至少 8 位且不得为 `admin`） | 密码过弱会导致服务启动失败；首次登录强制改密 |

权限说明：租户接口要求 `PLATFORM_ADMIN`；用户与角色管理接口要求 `PLATFORM_ADMIN` 或 `TENANT_ADMIN`；租户管理员操作自动限定本租户。角色与租户/用户变更会写入审计日志（`/admin/audit`）。

## 验证结果

- 新建租户后列表出现该编码与状态 `active`；重复编码或域名返回参数错误；默认租户 `0` 停用/删除被拒绝。
- 新建用户后状态为 `active`、`mustChangePassword=true`；使用新账号登录会弹出强制改密，改密后进入系统。
- 停用用户后使用该账号登录失败；已有会话调用业务接口返回 401/403；重新启用后可再次登录。
- 重置密码后旧密码失效，新密码登录后仍要求改密；审计日志可见 `reset-password`、`enable`、`disable`、`delete`、`update`、`create` 等动作。
- 删除自定义角色后列表消失；系统内置角色无删除入口且接口返回「系统内置角色不可删除」。
- 权限拦截开启后，未授予 `assistant:call` 的非平台管理员调用智伴接口返回 403；平台管理员仍可调用。可通过 `GET /api/v1/admin/permissions` 与角色详情核对矩阵。
- 最后一个平台管理员被禁用/删除时返回保护错误；租户用户登录时可选择填写 `tenantCode` 或 `tenantDomain` 切换到非默认租户。

## 风险与回滚

- **停用租户/用户**会立即阻断登录并撤销会话；恢复时重新启用即可，但需确认租户默认角色与域名未被修改。
- **软删除租户/用户**不会物理清除数据；若需恢复，应由数据库管理员按审计记录评估恢复，平台界面无回收站。
- **重置密码/角色变更/状态变更**都会触发会话撤销；用户需要重新登录，批量操作前应通知相关人员。
- **权限级拦截**配置不当会造成大面积 403；先核对各角色权限矩阵，必要时立即关闭 `security.permission_enabled` 回滚到放行模式。
- **最后一个平台管理员**受到保护；变更平台管理员前请保留至少两个可用平台管理员账号，避免无法管理平台。
- 初始管理员密码与加密密钥（`MAAS_SECRET_KEY` 等）属于部署敏感配置，修改后需按部署文档重启相关服务；不要把真实密码或 Token 写入文档或工单。
- 操作记录可在 `/admin/audit` 按动作/资源查询；涉及权限问题可结合网关与服务日志排查。

## 相关文档

- [部署环境变量规范](../ref/deploy-env.md)
- 用户手册：管理面板
- 安全基线记录
- [通知与审计](./07-notifications-and-audit.md)
- [系统设置](./02-system-settings.md)
- [部署常见问题](../ref/deployment-faq/README.md)

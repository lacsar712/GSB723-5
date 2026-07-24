# 管理员登录鉴权机制代码分析

## 鉴权链路

### 1. 登录入口 —— `POST /api/auth/admin/login`

登录流程位于 [auth.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/auth.py#L21-L76) 的 `admin_login` 函数，完整步骤如下：

1. **请求解析**：通过 `LoginPayload.model_validate` 解析 JSON 请求体中的 `username` 和 `password`，同时从 `X-Forwarded-For` 头（降级为 `request.remote_addr`）提取客户端 IP。
2. **用户查询**：以 `username` 为条件查询 `Admin` 表。若用户不存在，写入一条失败审计记录（reason="用户不存在"），返回 401 "用户名或密码错误"。
3. **锁定检查**：若 `admin.locked_until` 存在且晚于当前北京时间（`beijing_now()`），写入审计记录（reason="账号已锁定"），返回 423 并提示具体解锁时间。
4. **密码校验**：调用 [security.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/security.py#L17-L21) 的 `verify_password`，使用 `bcrypt.checkpw` 对提交密码与数据库中的 `password_hash` 进行比对。若 `bcrypt` 抛出 `ValueError`（如哈希格式非法），则返回 `False`。
5. **成功处理**：密码验证通过后，重置 `failed_login_attempts = 0`、`locked_until = None`，并更新 `last_login_at`。

### 2. Token 与 CSRF 的生成

登录成功后，在 [auth.py#L54-L58](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/auth.py#L54-L58) 中生成两类凭证：

- **CSRF Token**：调用 [security.py#L24-L25](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/security.py#L24-L25) 的 `generate_csrf_token()`，通过 `secrets.token_urlsafe(24)` 生成 24 字节的 URL 安全随机字符串。
- **JWT Access Token**：调用 `flask_jwt_extended.create_access_token`，参数如下：
  - `identity=str(admin.id)`
  - `additional_claims={"role": "admin", "admin_id": admin.id, "csrf": csrf_token}`
  - 有效期由 [config.py#L15](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/config.py#L15) 的 `JWT_ACCESS_TOKEN_EXPIRES` 控制，默认为 **12 小时**。

最终响应体将 `access_token`、`csrf_token` 和管理员基本信息一并返回给前端。

### 3. Token 与 CSRF 的消费

**前端侧**（[auth.js](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/frontend/src/services/auth.js) + [http.js](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/frontend/src/services/http.js)）：

- 登录成功后，`saveAuth()` 将 `access_token` 和 `csrf_token` 存入 `localStorage`（键名分别为 `portal_admin_token` 和 `portal_admin_csrf`）。
- Axios 请求拦截器统一处理：
  - 所有请求自动附带 `Authorization: Bearer <access_token>` 头。
  - 仅对 `POST`/`PUT`/`PATCH`/`DELETE` 请求自动附加 `X-CSRF-Token: <csrf_token>` 头。

**后端侧**（[admin_required](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/security.py#L49-L67) 装饰器）：

装饰器接受 `require_csrf` 参数（默认 `False`），执行两层校验：

1. **JWT 校验**：调用 `verify_jwt_in_request()` 从 `Authorization` 头解析并验证 JWT 签名与有效期；随后通过 `get_jwt()` 获取 claims，必须满足 `claims["role"] == "admin"`，否则返回 403。
2. **CSRF 校验**：当 `require_csrf=True` 且请求方法为写操作（POST/PUT/PATCH/DELETE）时，读取 `X-CSRF-Token` 头，与 JWT claims 中嵌入的 `csrf` 值做**字符串相等比对**，不匹配则返回 403 "CSRF 校验失败"。

各路由对装饰器的使用模式：
- **GET/查询类接口**（如 `GET /api/admin/pages`、`GET /api/auth/admin/me`）使用 `@admin_required()`，仅校验 JWT 身份。
- **写操作接口**（创建/更新/删除页面、用户、设置）使用 `@admin_required(require_csrf=True)`，额外要求 CSRF 校验。

### 4. 业务页面数据 API 的鉴权差异

[data_api.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/data_api.py#L31-L42) 的 `_authorize_page` 采用与管理员 JWT 完全不同的双通道鉴权策略：

1. **Admin 旁路**：首先以 `optional=True` 模式调用 `verify_jwt_in_request`，若请求携带了有效的管理员 JWT 且 `role == "admin"`，则直接放行，无需任何其他凭证。此路径**不做 CSRF 校验**。
2. **Page Token 校验**：若 JWT 校验失败或不存在（异常被 `except Exception: pass` 吞没），则降级为读取请求头 `X-Page-Token`，将其做 SHA-256 哈希后与 `BusinessPage.api_token_hash` 字段比对，不匹配则返回 401。

Page Token 在管理员创建业务页面时由 [admin_pages.py#L137](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/admin_pages.py#L137) 生成：`secrets.token_urlsafe(32)` 产生 32 字节随机值，经 `hash_token`（SHA-256）哈希后入库，明文 Token 仅在创建/重置时返回一次。

**核心差异总结**：

| 维度 | 管理员 JWT 鉴权（admin_required） | 业务页面鉴权（_authorize_page） |
|------|-----------------------------------|--------------------------------|
| 凭证来源 | Authorization: Bearer 头 | 优先 JWT，降级为 X-Page-Token 头 |
| 角色/权限检查 | claims["role"] == "admin" | admin 直接通过；否则比对 token 哈希 |
| CSRF 保护 | require_csrf=True 时对写操作生效 | **无** CSRF 校验 |
| Token 过期 | JWT 12 小时有效期 | Page Token 永不过期（需手动重置） |
| 异常处理 | JWT 无效直接抛出 401/422 | JWT 异常被静默吞没，降级尝试 page_token |

---

## 失败处理与锁定

### 失败计数与锁定触发

登录失败处理逻辑位于 [auth.py#L39-L48](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/auth.py#L39-L48)：

1. 密码校验失败后，`admin.failed_login_attempts` 原子自增 1。
2. 若自增后的值 `>= current_app.config["MAX_LOGIN_ATTEMPTS"]`，则设置 `admin.locked_until = now + timedelta(minutes=current_app.config["LOGIN_LOCK_MINUTES"])`，并将审计 reason 标记为"连续登录失败，账号已临时锁定"。
3. 无论是否触发锁定，均返回 401 "用户名或密码错误"（注意：锁定触发时仍返回 401 而非 423；423 仅在**下次请求**命中锁定检查时才会返回）。

阈值配置在 [config.py#L33-L34](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/config.py#L33-L34)：
- `MAX_LOGIN_ATTEMPTS`：默认 **5 次**，可通过环境变量覆盖。
- `LOGIN_LOCK_MINUTES`：默认 **15 分钟**，可通过环境变量覆盖。

### 锁定时长与解锁条件

锁定状态通过 `Admin.locked_until` 字段（[models.py#L22](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/models.py#L22)，`DateTime` 类型，可空）记录。解锁有两种途径：

1. **时间过期自动解锁**：在 [auth.py#L34](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/auth.py#L34) 中，判断条件为 `admin.locked_until and admin.locked_until > now`。当 `locked_until` 早于等于当前时间时，锁定状态视为解除，允许继续登录尝试。
2. **成功登录手动解锁**：在 [auth.py#L50-L51](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/auth.py#L50-L51) 中，密码验证通过后立即将 `failed_login_attempts` 重置为 0、`locked_until` 置为 `None`。

### 一个值得关注的行为细节

锁定时间过期后，`failed_login_attempts` 字段**不会被清零**。例如：用户连续失败 5 次被锁定 15 分钟，15 分钟后锁定解除，但 `failed_login_attempts` 仍为 5。此时用户只需再输错 **1 次**密码，就会再次满足 `>= 5` 的条件被立即重新锁定。只有成功登录才会重置计数器。

### 审计记录

每次登录尝试（无论成功或失败、无论用户是否存在）均通过 `_record_login_audit` 写入 `login_audit` 表，记录 `username`、`success`、`reason`、`ip_address` 和时间戳，见 [models.py#L87-L95](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/models.py#L87-L95)。

---

## 潜在风险

| 风险点 | 触发条件 | 影响范围 | 相关文件路径 |
|--------|---------|---------|-------------|
| 用户枚举信息泄露 | 攻击者尝试登录一个已存在且被锁定的用户名时，收到 423 响应（含解锁时间）；而不存在的用户名或密码错误均返回 401。攻击者可据此区分"用户名存在"与"用户名不存在" | 可枚举系统中所有有效的管理员用户名，为暴力破解提供目标 | [auth.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/auth.py#L29-L37) |
| 并发登录计数竞态 | 多个登录请求并发到达同一账号时，未使用行级锁（`SELECT FOR UPDATE`）或乐观锁，多个事务可能读取到相同的 `failed_login_attempts` 值并各自写回，导致计数丢失（实际尝试 N 次但计数器只加了 1） | 暴力破解时失败计数可能被低估，延缓或跳过锁定触发，削弱防暴力破解能力 | [auth.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/auth.py#L39-L48) |
| 锁定过期后计数器未重置 | `locked_until` 过期后 `failed_login_attempts` 保持原值（如 5），用户下次输错一次密码即被立即重新锁定，无缓冲窗口 | 合法用户在短暂锁定过期后极易被再次锁定，体验极差；严格来说是可用性风险但非安全漏洞 | [auth.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/auth.py#L34-L43) |
| X-Forwarded-For IP 伪造 | 代码直接信任 `X-Forwarded-For` 头获取客户端 IP，未校验请求是否来自受信任的反向代理 | 审计日志中 IP 地址可被任意伪造；若未来基于 IP 做限流/封禁，可被轻易绕过 | [auth.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/auth.py#L24) |
| 默认硬编码密钥 | 当环境变量未设置时，`SECRET_KEY`、`JWT_SECRET_KEY`、`ENCRYPTION_KEY` 均使用代码中硬编码的默认值 | 任何知晓源码的人均可伪造任意管理员 JWT、解密数据库中加密的敏感字段（如数据库密码） | [config.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/config.py#L9-L28) |
| CSRF Token 随 JWT 长期有效且不可轮换 | CSRF Token 以 claim 形式嵌入 JWT，有效期等同于 JWT 的 12 小时，期间无法单独刷新；一旦 JWT 泄露，CSRF Token 也随之泄露 | 窃取到 JWT 的攻击者可同时获得 CSRF Token，对管理员写操作的 CSRF 防护完全失效 | [auth.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/auth.py#L54-L58), [security.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/security.py#L58-L61) |
| Token 存储于 localStorage | 前端将 JWT 和 CSRF Token 持久化在 `localStorage` 中，而非 httpOnly Cookie | 一旦前端存在 XSS 漏洞，攻击者可通过 JavaScript 直接读取两个 Token，完全劫持管理员会话 | [auth.js](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/frontend/src/services/auth.js#L1-L15) |
| _authorize_page 宽泛异常吞没 | `_authorize_page` 使用 `except Exception: pass` 无差别吞没 JWT 验证过程中的所有异常（包括但不限于签名过期、签名无效、格式错误），随后降级为 page_token 校验 | 可能掩盖 JWT 配置错误或库版本问题导致的认证异常；若管理员 JWT 泄露但已过期，攻击者仍可用 page_token 绕过（需同时持有 page_token） | [data_api.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/data_api.py#L32-L38) |
| 已禁用业务页面仍可访问数据 | `_authorize_page` 不检查 `BusinessPage.status` 字段，即使页面已被管理员设置为 `disabled`，其数据 API 仍然完全开放 | 管理员禁用页面的操作无法阻止数据被读写，禁用功能形同虚设 | [data_api.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/data_api.py#L31-L42) |
| Page Token 无过期机制 | Page Token 经 `secrets.token_urlsafe(32)` 生成后永久有效，除非管理员手动调用重置接口；无自动过期、无滑动窗口 | Token 一旦泄露（如日志、前端页面源码、网络抓包），攻击者可无限期访问该业务页面全部数据，直到管理员发现并重置 | [admin_pages.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/admin_pages.py#L137), [data_api.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/data_api.py#L40-L42) |
| 业务数据 API 写操作无 CSRF 防护 | 数据 API 的 POST/PUT/PATCH/DELETE 接口通过 `_authorize_page` 鉴权，而该函数完全不执行 CSRF 校验；管理员通过浏览器访问这些接口时仅依赖 JWT | 若管理员在登录状态下访问恶意网站，后者可通过跨站请求伪造直接篡改业务页面数据 | [data_api.py](file:///d:/work/document/bytecode/GSB/label-3794/GSB723-5/backend/app/routes/data_api.py#L59-L103) |

# Web 应用提示词三　Node.js 后端

[课程目录](../index.md#web-应用提示词) · [第 18 节](../04-web/18-express.md) · 搭配 [React 前端](react.md)

复制「开发任务」到「交付验收」的全部内容。选择这一套即可完成后端，不必同时部署 Python 版。

## 开发任务

请在 `backend-node/` 实现科研任务查询 API，使用受支持的 Node.js LTS、Express.js、JavaScript ES Modules、Mongoose 和 MongoDB。与 React 前端同源部署。使用原生进程，不使用 Docker。交付完整源码、package-lock.json、配置样例、数据库初始化与迁移、测试数据、自动化测试、启动脚本和中文 README.md。

### 前后端接口约定

浏览器只请求同源的 `/api`。开发时由 Vite 转发，UAT 和生产由 Nginx 转发，路径保留 `/api`。一次只接一套后端。前端只拿会话 Cookie 和 CSRF 令牌，OAuth 访问令牌只保存在服务端。

| 环境 | 浏览器入口示例 | Flask 上游 | Express 上游 |
| --- | --- | --- | --- |
| development | `http://127.0.0.1:5173` | `127.0.0.1:8000` | `127.0.0.1:3000` |
| UAT（`uat`） | `https://uat.example.org:8443` | `127.0.0.1:8100` | `127.0.0.1:3100` |
| production | `https://app.example.org:443` | `127.0.0.1:8200` | `127.0.0.1:3200` |

真实域名、证书和登录服务参数由部署者配置。环境间隔离配置、会话和数据。下列 JSON 字段区分大小写。成功时直接返回约定的对象，不加额外包装。

| 方法及路径 | 行为与返回值 |
| --- | --- |
| `GET /api/auth/login` | 唯一免登录入口。浏览器整页跳转，同一路径接收 OAuth 回调。成功后跳回 `/tasks`，拒绝授权时转到 `/login?error=denied`。 |
| `GET /api/me` | 返回 `{"user_id":"U07","display_name":"演示用户","group_id":"G07","csrf_token":"示例值"}`。响应禁止缓存。 |
| `GET /api/tasks?page=1&page_size=20&status=done` | 按当前用户所属小组分页，状态可省略。默认第 1 页、每页 20 条，上限 100 条。按 `task_id` 升序，返回 `{"items":[{"task_id":"R07","status":"done"}],"total":1,"page":1,"page_size":20}`。 |
| `GET /api/tasks/R07` | `R07` 是路径参数，返回 `{"task_id":"R07","status":"done"}`。`R06` 返回 `200` 和 `failed`。不存在或不属于本组的 `R99` 返回 `404`。 |
| `POST /api/telemetry` | 一次一个事件，例如 `{"event":"task_query","route":"/tasks/:task_id","duration_ms":82,"status_code":200,"request_id":"req-demo-07"}`。受理后返回 `204`。 |
| `POST /api/auth/logout` | 校验后销毁会话、清除 Cookie，返回 `204`，无响应体。 |

规定任务编号为 1 至 12 位大写英文字母或数字，状态限 `pending`、`running`、`done`、`failed`。禁止从请求中指定所属小组。两个 POST 都要附带 `X-CSRF-Token`。每个 API 响应都要有 `X-Request-ID`，例如 `req-demo-07`。

统一错误体为 `{"error":{"code":"task_not_found","message":"未找到任务"},"request_id":"req-demo-07"}`，请求编号与响应头一致。约定 `400 invalid_request`、`401 unauthenticated`、`403 forbidden`、`404 task_not_found`、`429 rate_limited`、`500 internal_error` 和 `503 service_unavailable`。任务执行失败属于可查询的业务状态。

登录使用 OAuth 2.0 授权码流程、PKCE S256 和 OpenID Connect（OIDC）。除精确的 `GET /api/auth/login` 外，所有 API 请求都经过后端认证拦截器，包括当前用户、遥测和退出。无有效会话直接返回 `401`。有会话时，后端每次向授权服务发送一次访问令牌内省请求，不缓存结果。浏览器不另发一次 `/api/me` 来替代逐次认证。

### 模块和请求生命周期

使用 `createApp()` 组装中间件和路由，`server.js` 单独负责连接检查、监听和优雅停机。JS 文件名用小写下划线，函数和局部变量用小驼峰，模型类使用大驼峰单数名，例如 `User`、`Task` 和 `UserSession`。

```text
src/
  app.js、server.js
  config/          base.js、development.js、uat.js、production.js
  models/          user.js、task.js、user_session.js
  controllers/     auth_controller.js、user_controller.js、task_controller.js、telemetry_controller.js
  routers/         auth_router.js、user_router.js、task_router.js、telemetry_router.js
  services/        auth_service.js、user_service.js、task_service.js
  repositories/    user_repository.js、task_repository.js、session_repository.js
  middleware/      request_context.js、auth_filter.js、error_handler.js
  common/          database.js、oauth_client.js、logger.js、validators.js
migrations/        集合校验、索引变更和回退
scripts/           启动和开发数据初始化
tests/             单元、数据库与接口测试
```

- 在注册业务 Router 之前，按顺序挂载请求编号、访问日志、会话和全局认证中间件，再处理受限 JSON 请求体、CSRF 与业务路由。最后注册 404 和四参数错误中间件。明确处理异步错误。请求结束或中途断开时，访问日志只写一次。
- 当前用户放在请求上下文，禁止进程级全局变量。会话由 MongoDB 共享存储，禁止在 UAT 和生产使用 MemoryStore。数据库连接池在进程内复用，收到 SIGTERM 时停止接单，等待在途请求结束并关闭连接。
- 只允许预定义字段和基本类型，拒绝把客户端对象当作过滤条件、操作符或排序表达式。服务层从当前用户得到 group_id，仓储层显式构造条件和返回投影，禁止把 `_id`、`__v` 或会话字段作为业务响应返回。

### MongoDB 约束

数据库使用单数名 `research_task`，三套环境使用隔离实例或部署位置。集合名使用复数，所有集合名和持久化字段名采用英文小写和下划线。显式指定 collection 和时间字段 created_at、updated_at，避免拼写依赖自动复数化。保留 MongoDB 的 `_id`，业务编号另设字段。使用 UTC 日期。

| 集合名 | 必需约束 |
| --- | --- |
| `research_groups` | group_id 唯一且必填，group_name 非空。 |
| `users` | user_id 唯一，issuer 与 subject 联合唯一。group_id、display_name、is_active 必填，按 group_id 建索引。 |
| `tasks` | group_id 与 task_id 联合唯一。task_id 限 1 至 12 位大写英文字母或数字，status 为必填枚举。另建 group_id、status、task_id 联合索引。 |
| `user_sessions` | session_id_hash 唯一，user_id、token_ciphertext、csrf_token_hash、expires_at 必填。为 expires_at 建 TTL 索引，每次读会话仍主动检查过期时间。 |

必要时为登录前的短期授权事务单独建集合。用服务端会话秘密派生 CSRF 令牌，或加密保存可恢复的令牌，支持页面刷新。Mongoose Schema 和数据库端 JSON Schema 同步限制类型、必填、长度和枚举。用数据库唯一索引处理并发冲突，更新操作开启校验。服务层校验用户与组的引用，使用停用策略防止孤立数据，不假定 MongoDB 会执行关系型外键约束。用独立的迁移命令管理集合和索引，禁止生产启动时自动删除或重建索引。提供幂等的开发数据命令，生成 G07、演示用户、R06 与 R07。

### 登录、拦截器与权限

1. 使用成熟的 OAuth/OIDC 客户端库。各环境单独登记固定的外部回调地址。登录路径不带回调参数时才发起授权。把随机 state、nonce 和 PKCE verifier 短时保存在与浏览器绑定的服务端登录事务中。回调校验并一次性消费 state，拒绝过期、重复、缺参或矛盾的响应。拒绝授权时不要循环登录。
2. 服务端换取令牌并校验 ID Token 的签名、签发者、受众、有效期和 nonce。用 `issuer + subject` 查找已启用的本地用户，由用户记录决定所属小组。未预先授权的账号拒绝登录。登录成功后轮换会话 ID。禁止使用密码模式和自行实现签名算法。
3. 浏览器只保存随机、不透明的会话 ID。Cookie 设置 HttpOnly、SameSite=Lax、Path=/，不设置 Domain。UAT 和生产必须使用 HTTPS、Secure。仅本机回环开发可按实际协议调整。服务端共享会话存储，加密保存令牌，设置空闲和绝对过期时间，令牌到期后要求重新登录。不得把令牌放入前端、URL 或日志。
4. 全局拦截器默认拒绝访问。精确核对方法和路径，禁止用前缀放行，关闭会绕过拦截器的自动 OPTIONS 响应。受保护请求按 RFC 7662 向配置的 HTTPS 内省端点发送经客户端认证的表单 POST，携带 access_token 的值作为 token。设置超时，禁止重试、重定向和跨请求缓存。使用独立 HTTP 客户端，避免触发自身拦截器。
5. 只接受布尔值 `active=true`。约定身份服务返回 `iss`、`aud`、`sub`、`exp`、`scope`，逐项核对签发者、资源受众、会话主体和有效期。令牌失效清会话并返回 401，用户停用或缺少任务查询所需的 `tasks:read` 权限返回 403。超时、授权服务故障、内省客户端认证失败或响应格式异常返回 503，禁止继续业务查询。README 写明身份服务必须支持这些字段。
6. 两个 POST 在业务处理前校验来源和绑定当前会话的 CSRF 令牌。校验通过的退出请求即使内省服务暂时故障，也要清理本地会话和 Cookie，并返回相应错误。不要将查询权限作为退出条件。任务查询仅从服务端用户上下文取 group_id，列表、计数和详情都加小组条件。

### 日志与公共模块

- 公共模块统一实现环境校验、数据库连接、当前用户、会话、OAuth 客户端、权限、输入校验、请求编号、异常映射和日志。路由注册、控制器、业务服务和数据访问分层。控制器不得直接拼接查询。
- 请求开始时校验传入的 X-Request-ID 或生成新值。无论认证失败、路由异常还是请求成功，都输出一条结构化 JSON 访问日志，至少含 UTC 时间、环境、日志级别、请求编号、方法、路由模板、状态码和耗时。登录、退出和权限拒绝写审计事件。异常在服务端记录脱敏摘要和堆栈，客户端只收到安全错误。
- 禁止记录查询串、请求正文、令牌、Cookie、密码、数据库连接串和个人资料。检查框架、进程管理器和代理的默认访问日志，尤其是登录回调。日志写标准输出和标准错误，README 给出按请求编号检索以及轮转、保留的示例。
- 遥测只接收约定的五个字段。event 限 `page_view`、`task_query`、`client_error`，route 限 `/tasks` 和 `/tasks/:task_id`，duration_ms 为非负整数，status_code 允许 0 或 100 至 599，request_id 是原事件编号。缺字段、未知字段或类型错误返回 400。限制请求大小和频率。单独记录事件，禁止再次上报遥测请求。
- 每个环境提供无密钥的配置样例。配置项至少包括 APP_ENV、PORT、数据库连接、公开入口、OIDC 签发者、客户端凭据、回调地址、资源受众、内省地址及认证凭据、会话密钥、日志级别与超时。启动时校验缺项和端口，真实配置从部署环境或密钥服务注入。禁止跨环境回退。UAT 和生产禁用调试、热加载及模拟认证。

### 必须通过的测试

使用独立测试库和本机模拟的 OIDC 授权服务。测试结束不触碰真实账号或 UAT、生产数据。提供可自动运行的接口测试和 OpenAPI 文档，覆盖以上全部端点、示例、响应头与错误体。

- 断言无会话请求返回 401 且没有内省调用。有效会话连续访问同一接口两次，授权服务必须收到两次内省 POST。对用户、列表、详情、遥测和退出分别计数。登录回调不内省，登录子路径和其他 HTTP 方法不能绕过认证。
- 覆盖重复 state、错误 nonce、令牌失效、权限不足、内省超时、CSRF 校验失败、跨组访问、无效分页、重复数据、日志泄密检查以及退出后重放旧会话。认证失败时断言没有执行业务查询。
- 用模拟 G07 用户验证 R07、R06 和 R99。再用另一组用户确认列表总数及详情均无泄露。测试库用迁移或初始化工具显式准备，启动脚本不得清库或自动填充演示数据。

### 三套环境与启动脚本

由 `APP_ENV=development|uat|production` 选择配置。`NODE_ENV` 在 UAT 和生产均为 `production`。提供三份无密钥配置样例，使用部署环境变量注入真实配置。根目录提供 `npm ci`、`npm run migrate`、`npm run seed:dev`、`npm test` 和 `npm run lint`。以下 Bash 脚本从 `backend-node/` 运行，需交付完整文件。开发使用 Node 的 watch 模式，在代码变动时自动重启，部署时直接运行服务进程。

```bash
# scripts/dev.sh
set -euo pipefail
export APP_ENV=development NODE_ENV=development HOST=127.0.0.1 PORT=3000
exec node --watch --enable-source-maps src/server.js
```

```bash
# scripts/start-uat.sh
set -euo pipefail
export APP_ENV=uat NODE_ENV=production HOST=127.0.0.1 PORT=3100
exec node src/server.js
```

```bash
# scripts/start-production.sh
set -euo pipefail
export APP_ENV=production NODE_ENV=production HOST=127.0.0.1 PORT=3200
exec node src/server.js
```

### 交付验收

README.md 写清 Node.js、MongoDB 与依赖的兼容版本、目录和端口、环境变量、登录回调、最小权限数据库账号、索引迁移和回滚、数据初始化、三套环境启动及停止方式、热加载、日志与排错。区分迁移账号与运行账号。给出开发步骤，包括 `npm ci`、`APP_ENV=development npm run migrate`、`APP_ENV=development npm run seed:dev`、`bash scripts/dev.sh` 以及用前端验证登录和查询。UAT 与生产分别给出部署前检查和服务托管示例。

用 Node 测试运行器和 Supertest 执行接口测试。使用隔离的 MongoDB 测试库验证索引、集合校验、跨组隔离、会话过期及并发重复写入。分别记录真实测试、模拟测试及未执行项，不能把模拟身份服务或内存数据库的结果写成真实联调。

---

参阅 [Express 中间件](https://expressjs.com/en/guide/using-middleware/)、[MongoDB 集合校验](https://www.mongodb.com/docs/manual/core/schema-validation/) 和 [MongoDB 唯一索引](https://www.mongodb.com/docs/manual/core/index-unique/)。

认证参考 [OAuth 2.0 安全实践](https://www.rfc-editor.org/rfc/rfc9700.html)、[令牌内省](https://www.rfc-editor.org/rfc/rfc7662.html)、[OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)、[OWASP 跨站请求防护](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) 和 [日志处理](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)。

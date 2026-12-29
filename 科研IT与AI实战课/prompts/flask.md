# Web 应用提示词二　Python 后端

[课程目录](../index.md#web-应用提示词) · [第 16 节](../04-web/16-flask.md) · 搭配 [React 前端](react.md)

复制「开发任务」到「交付验收」的全部内容。选择这一套即可完成后端，不必同时部署 Node.js 版。

## 开发任务

请在 `backend-python/` 实现科研任务查询 API，使用 Python、Flask、SQLAlchemy 2.x、PyMySQL、MySQL 8.4、Alembic 和 Gunicorn。与 React 前端同源部署。使用原生进程，不使用 Docker。交付完整源码、锁定依赖、配置样例、迁移、测试数据、自动化测试、启动脚本和中文 README.md。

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

使用应用工厂 `app.create_app()`。所有 Python 文件和函数采用小写下划线命名（snake_case），模型类采用大驼峰单数名（PascalCase），例如 `User`、`Task`、`UserSession`。一个业务模块从路由到模型都能按名称找到。

```text
app/
  __init__.py                         应用工厂、扩展初始化
  config/                             base.py、development.py、uat.py、production.py
  models/                             user.py、task.py、user_session.py
  controllers/                        auth_controller.py、user_controller.py、task_controller.py、telemetry_controller.py
  routers/                            auth_router.py、user_router.py、task_router.py、telemetry_router.py
  services/                           auth_service.py、user_service.py、task_service.py
  repositories/                       user_repository.py、task_repository.py、session_repository.py
  middleware/                         auth_filter.py、request_context.py、error_handler.py
  common/                             database.py、oauth_client.py、logger.py、validators.py
migrations/                           Alembic 版本和回退脚本
scripts/                              启动和开发数据初始化
tests/                                单元、数据库与接口测试
```

- 路由用 Blueprint 按模块注册。用应用级 `before_request` 先建立请求上下文，再执行认证过滤器。用 `flask.g` 保存请求编号和当前用户，禁止用进程全局变量保存用户。`after_request` 写响应头和访问日志，异常处理器生成统一错误体。禁止将登录状态写进 Flask 默认的客户端签名会话。
- SQLAlchemy Engine 在进程内复用，每个请求独立 Session，服务层控制事务。成功提交写操作，失败回滚，结束时始终关闭。跨请求共享会话数据存入 MySQL。禁止持有数据库事务或行锁等待外部内省响应。
- 控制器只解析参数并组织响应。查询服务调用仓储，明确使用绑定参数，按 group_id 和 task_id 同时过滤。数据库异常不可伪装为查无记录。登录回调、内省以及当前用户查询使用可替换客户端，方便测试。

### MySQL 约束

数据库使用单数名 `research_task`，三套环境使用隔离实例或部署位置。表名用复数，表名和字段名一律为英文小写，单词用下划线分隔。显式指定 `__tablename__`，接口映射不依赖 ORM 自动推断。使用 InnoDB、utf8mb4 和 UTC 时间。外部标识使用区分大小写的比较规则。

| 表名 | 必需约束 |
| --- | --- |
| `research_groups` | group_id 主键，group_name 非空。 |
| `users` | user_id 主键，issuer 和 subject 联合唯一。group_id 非空外键，display_name 非空，is_active 非空。 |
| `tasks` | group_id 和 task_id 联合主键，group_id 外键。task_id 限 1 至 12 位大写英文字母或数字，status 非空且有 CHECK 枚举约束。为 group_id、status、task_id 建联合索引。 |
| `user_sessions` | session_id_hash 主键，user_id 非空外键，token_ciphertext、csrf_token_hash、expires_at 等字段非空。按用户与过期时间建索引，定期清理过期记录。 |

必要时为登录前的短期授权事务单独建表。用服务端会话秘密派生 CSRF 令牌，或加密保存可恢复的令牌，支持刷新页面后再次读取。明确外键删除策略，避免误删任务。给所有业务表补齐 created_at、updated_at。用 Alembic 交付可升级、可回退的迁移和索引。提供幂等的开发数据命令，生成 G07、演示用户、R06 与 R07，禁止自动关联未经授权的真实身份。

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

使用 `APP_ENV=development|uat|production` 选择配置。根目录提供 `requirements.lock` 和三份无密钥配置样例。服务读取环境变量，开发时可显式载入本机专用文件。避免 Flask 隐式载入其他环境配置。以下 Bash 脚本从 `backend-python/` 运行，需给出完整文件。开发只在本机启用自动重载，禁用交互式调试器。两套部署环境使用 Gunicorn 和独立的服务账号，禁止使用 Flask 开发服务器。

```bash
# scripts/dev.sh
set -euo pipefail
export APP_ENV=development PORT=8000 FLASK_SKIP_DOTENV=1
exec .venv/bin/python -m flask --app 'app:create_app()' run \
  --host 127.0.0.1 --port "$PORT" --reload --no-debugger
```

```bash
# scripts/start-uat.sh
set -euo pipefail
export APP_ENV=uat PORT=8100 FLASK_DEBUG=0
exec .venv/bin/gunicorn --bind "127.0.0.1:$PORT" --workers 2 \
  --error-logfile - 'app:create_app()'
```

```bash
# scripts/start-production.sh
set -euo pipefail
export APP_ENV=production PORT=8200 FLASK_DEBUG=0
exec .venv/bin/gunicorn --bind "127.0.0.1:$PORT" --workers 4 \
  --error-logfile - 'app:create_app()'
```

### 交付验收

README.md 写明 Python、MySQL 与其他依赖的兼容版本、目录、端口、环境变量、回调登记、最小权限数据库账号、迁移与回滚、数据初始化、三套启动及停止方式、热加载、日志和排错。区分迁移账号与运行账号。给出可复现的开发步骤，包括 `python3 -m venv .venv`、`.venv/bin/python -m pip install -r requirements.lock`、`APP_ENV=development .venv/bin/alembic upgrade head`、导入模拟数据、`bash scripts/dev.sh` 及用前端验证登录和查询。UAT 与生产分别给出部署前检查和服务托管示例。

使用 pytest 和 Flask 测试客户端。用隔离的 MySQL 测试库验证唯一键、外键、CHECK、事务回滚、并发用户隔离和迁移往返。实际执行可用测试，列出结果、未运行项及原因，不以 SQLite 或模拟身份服务的结果代替真实联调。

---

参阅 [Flask 请求生命周期](https://flask.palletsprojects.com/en/stable/lifecycle/)、[Gunicorn 部署](https://flask.palletsprojects.com/en/stable/deploying/gunicorn/)、[SQLAlchemy ORM](https://docs.sqlalchemy.org/en/20/orm/quickstart.html) 和 [MySQL 表约束](https://dev.mysql.com/doc/refman/8.4/en/create-table.html)。

认证参考 [OAuth 2.0 安全实践](https://www.rfc-editor.org/rfc/rfc9700.html)、[令牌内省](https://www.rfc-editor.org/rfc/rfc7662.html)、[OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)、[OWASP 跨站请求防护](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) 和 [日志处理](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)。

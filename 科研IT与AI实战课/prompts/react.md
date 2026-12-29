# Web 应用提示词一　React 前端

[课程目录](../index.md#web-应用提示词) · [第 11 节](../04-web/11-web-development.md) · 可搭配 [Python 后端](flask.md) 或 [Node.js 后端](express.md)

复制「开发任务」到「交付验收」的全部内容。可直接使用 G07 任务查询这个默认需求。替换业务时，前后端同步修改接口约定。

## 开发任务

请在 `frontend/` 中实现可运行的科研任务查询前端。使用 React.js、TypeScript、Vite、React Router、Ant Design、Axios 和 npm workspaces。只写函数组件与 Hooks。使用原生进程部署，不使用 Docker。保留已有项目约定和用户修改，交付完整源码、锁文件、环境样例、测试、启动脚本与中文 README.md。

用户登录后能看到本组任务列表，按状态筛选、分页，打开任务详情并返回原来的列表位置。优先实现从登录到查到 R07 的完整路径。后端可在 Flask 和 Express 之间切换，页面组件不能感知数据库类型。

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

### 页面、组件和公共包

在仓库根目录统一管理依赖和运行命令。下面的目录以 `frontend/` 为根。

```text
apps/web/src/
  app/             路由、主题、会话上下文、错误边界
  pages/           LoginPage、TaskListPage、TaskDetailPage、ForbiddenPage、NotFoundPage
  features/auth/   useSession、登录与退出
  features/tasks/  useTasks、useTask、任务服务和类型
  components/      AppLayout、TaskTable、StatusTag、EmptyState
  middleware/      请求编号、CSRF、异常映射、遥测
packages/shared/   接口类型、错误结构、格式化和输入校验
packages/telemetry/  独立的 @course/telemetry 包
scripts/           本地调试与启动脚本
deploy/            Nginx 配置模板
```

- `/login` 提供登录按钮和拒绝授权后的重试入口。`/tasks` 使用 Ant Design Layout、Select、Table、Tag、Pagination，详情页 `/tasks/:task_id` 使用 Descriptions。用不同文字与颜色显示运行状态。键盘可操作，表单有标签，窄屏仍可阅读。
- 页码和筛选条件放入 URL，切换筛选时重置页码。覆盖加载、空数据、无权限、任务不存在、超时和重试。用 AbortController 取消过期请求，避免旧响应覆盖新状态。
- 页面负责编排，组件通过 props 接收数据和事件。网络访问只经过服务层。Hooks 在顶层调用，Effect 清理订阅和请求，避免重复注册拦截器。公共包禁止反向依赖页面，禁止复制类型或请求逻辑。

### 登录和请求中间件

1. 启动时调用一次 `GET /api/me` 恢复会话，合并并发初始化。路由守卫在会话确定前显示加载状态。未登录显示登录页。点击登录时整页前往 `/api/auth/login`。不要用 Axios 跟随第三方登录跳转，不在浏览器保存 OAuth 令牌或客户端密钥。
2. 只创建一个面向同源 `/api` 的 Axios 实例。请求拦截器设置请求编号和超时，两个 POST 附加从 `/api/me` 取得、仅在内存保存的 CSRF 令牌。禁止将凭据转发到不受信任的地址。
3. 响应拦截器按统一错误体处理异常。并发 401 只触发一次清理和登录页导航，禁止循环跳转。403 给权限提示，404 显示任务不存在，503 保留上下文并允许手工重试。退出后清空会话、缓存和待发事件。204 不解析 JSON。

### 独立的 telemetry 包

提供 `init`、`track`、`captureError`、`flush` 和 `dispose`，通过参数注入传输函数、开关及采样率。包内不依赖 React、Axios、页面状态或第三方上报平台。默认关闭，由部署配置显式启用。

- 登录后只采集任务页面访问、任务查询耗时和脱敏后的异常类别。通过 POST 发送约定事件。任务详情路径归一为 `/tasks/:task_id`，请求类事件沿用原响应编号。无响应时状态码填 0，页面事件自行生成编号。
- 只允许约定的五个字段。禁止传原始 URL、查询参数、任务编号、用户资料、Cookie、令牌、输入内容和错误堆栈。使用有上限的内存队列。传输失败不影响查询，丢弃失败事件，禁止递归记录遥测请求。
- 遥测使用同一会话和 CSRF 中间件，只跳过计时与采集自身的步骤。用户退出或会话失效后立即停发。开发环境提供可替换的测试传输函数。

### 三套环境与脚本

使用 `development`、`uat`、`production` 三套配置样例。`API_UPSTREAM` 使用 `http://` 加端口表中的本机上游地址，例如 `http://127.0.0.1:8000`，只能选择当前环境的两个上游之一，仅由 Vite 开发代理与 Nginx 配置生成器读取。前端公开变量仅保存环境名、相对 API 前缀和遥测设置。不得把密钥、内部凭据写进 Vite 构建产物。

提供根目录命令 `npm ci`、`npm run dev`、`npm run build:uat`、`npm run build:production`、`npm run test` 和 `npm run lint`。开发使用 Vite HMR，开启 React Fast Refresh。UAT 和生产按环境分别构建到 `dist/uat`、`dist/production`。用 Nginx 提供静态资源和 SPA 深链回退，`/api/` 始终转发上游，保留完整路径、Cookie 和外部协议。登录回调的查询串不得进入访问日志。

请交付以下三个 Bash 脚本，均从项目根目录运行。补齐 `scripts/prepare-nginx.mjs`，读取本环境配置，检查构建产物、证书路径、允许的代理目标，创建运行目录并生成独立 Nginx 配置，禁止覆盖系统配置。示例端口 443 需由部署者事先授予进程监听权限，脚本不得自行提权。UAT 与生产使用独立的 PID 和日志路径，先验证配置再启动，不用 Vite 开发服务器或 preview 对外服务。

```bash
# scripts/dev.sh
set -euo pipefail
export APP_ENV=development
exec npm run dev -- --mode development --host 127.0.0.1 --port 5173 --strictPort
```

```bash
# scripts/start-uat.sh
set -euo pipefail
export APP_ENV=uat
node scripts/prepare-nginx.mjs uat
nginx -p "$PWD/" -c runtime/uat/nginx.conf -t
exec nginx -p "$PWD/" -c runtime/uat/nginx.conf -g 'daemon off;'
```

```bash
# scripts/start-production.sh
set -euo pipefail
export APP_ENV=production
node scripts/prepare-nginx.mjs production
nginx -p "$PWD/" -c runtime/production/nginx.conf -t
exec nginx -p "$PWD/" -c runtime/production/nginx.conf -g 'daemon off;'
```

### 交付验收

README.md 写清技术栈和版本、目录、依赖安装、三套环境变量与端口、两种代理目标的切换、登录回调、开发热加载、构建、启动、停止、日志、排错和回退步骤。给出从空目录安装依赖到看到 R07 的逐条命令，标明后端与身份服务须先准备。部署脚本只负责启动已构建版本。

用 Vitest 和 React Testing Library 测试 Hook、分页、并发 401、403、404、503、CSRF、请求取消、遥测脱敏与防递归。提供端到端测试，分别切换两种 API 上游验证 R07、R06 和 R99，无需改动页面。实际执行可用的测试、类型检查、lint 和两种构建。列出运行结果与仍缺的外部依赖，不把模拟登录写成真实联调。

---

参阅 [React Hooks 规则](https://react.dev/reference/rules/rules-of-hooks)、[Ant Design](https://ant.design/docs/react/introduce/)、[Vite 环境与模式](https://vite.dev/guide/env-and-mode) 和 [Vite 部署说明](https://vite.dev/guide/static-deploy.html)。

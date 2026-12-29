# 玩AI的杰克叔叔 · 公开课

这里持续收录我打磨的公开课，从 IT、AI 和科研方法开始。点击课名进入课程目录，可以按顺序学习，也可以直接跳到感兴趣的小节。

## 课程目录

| 课程 | 主要内容 | 课时 | 学习资料 |
| --- | --- | --- | --- |
| [科研 IT 与 AI 实战课](科研IT与AI实战课/index.md) | 远程访问、Linux 任务管理、Web 应用开发、AI 文件核对与 Skill 制作 | 90 分钟 · 22 节 · 26 页 | [课件](科研IT与AI实战课/科研IT与AI实战课.pptx) · [实验准备](科研IT与AI实战课/labs/prepare.md) · [Web 应用提示词](#web-应用提示词) |

## 科研 IT 与 AI 实战课

课题组如何在校外查看计算进度，确认 R07 是否完成，并核对方法文件中的描述？从[课程导读](科研IT与AI实战课/01-overview/01-workflow.md)开始，或按下表进入对应场景。导读占 3 分钟，每个场景的时间包含最后一页注意事项。

| 科研场景 | 小节 | 学习内容 | 课件页码 | 分钟 |
| --- | --- | --- | --- | ---: |
| [从校外查看实验室进度](科研IT与AI实战课/02-network/02-frp.md) | 02–07 | 配置 FRP 转发，检查防火墙、VPN 路由和进度页。 | P02–P08 | 21 |
| [在服务器上运行计算](科研IT与AI实战课/03-linux/08-ssh.md) | 08–10 | 用 SSH 和 tmux 接回任务，结合日志定位写入故障。 | P09–P12 | 9 |
| [查询任务是否完成](科研IT与AI实战课/04-web/11-web-development.md) | 11–20 | 设计前后端，对照 Flask 和 Express 的查询结果，排查数据库、缓存与代理问题。 | P13–P23 | 42 |
| [用 AI 提取并核对文件](科研IT与AI实战课/05-research/21-file-review.md) | 21–22 | 选择提示词、脚本或 Skill，用 [Skill Creator](科研IT与AI实战课/05-research/22-skill-creator.md) 创建并测试核对工具。 | P24–P26 | 15 |

[课程目录](科研IT与AI实战课/index.md)可跳到各节的注意事项。每节讲义都含排查步骤、判断依据、课堂自查和 AI 提示词。[实验附录](科研IT与AI实战课/index.md#实验附录)提供课堂配置、模拟材料和示例代码。离线阅读请保留完整课程目录。

## Web 应用提示词

用一份前端提示词搭配任意一份后端提示词，生成能登录、按组查看任务、筛选状态和查询详情的应用。三份模板都可独立复制，共用同一套接口。所有服务直接在主机上运行，无需 Docker。课堂示例仍可在本机独立运行。下面的启动命令用于按提示词生成的项目，课程仓库只收录模板和课堂示例。

| 模板 | 技术栈 | 生成的项目目录 |
| --- | --- | --- |
| [React 前端](科研IT与AI实战课/prompts/react.md) | React.js、TypeScript、Vite、Hooks、React Router、Ant Design、Axios、共享组件和独立 telemetry 包 | `frontend/` |
| [Python 后端](科研IT与AI实战课/prompts/flask.md) | Flask、SQLAlchemy、PyMySQL、MySQL、Alembic、Gunicorn | `backend-python/` |
| [Node.js 后端](科研IT与AI实战课/prompts/express.md) | Node.js、Express.js、Mongoose、MongoDB | `backend-node/` |

### 环境与端口

浏览器统一访问前端入口。开发时由 Vite 转发 `/api`，UAT 和生产由 Nginx 转发。代理只选一个后端，保留路径前缀。数据库默认在后端本机监听，MySQL 使用 `3306`，MongoDB 使用 `27017`。三套环境的数据、密钥和会话相互隔离。

| 环境 | 前端入口示例 | Python | Node.js | 运行方式 |
| --- | --- | --- | --- | --- |
| development | `http://127.0.0.1:5173` | `8000` | `3000` | Vite 热更新、Flask 自动重载、Node.js watch |
| UAT | `https://uat.example.org:8443` | `8100` | `3100` | Nginx 与 Gunicorn 或 Node.js 进程，关闭调试 |
| production | `https://app.example.org:443` | `8200` | `3200` | 独立构建、进程托管、HTTPS，关闭调试 |

### 生成项目后如何启动

1. **准备配置。** 在新目录中生成前端和一套后端，按生成项目的 README 安装对应版本的运行时和数据库。将环境样例中的域名、证书路径、数据库连接、OAuth/OIDC 参数和会话密钥替换为本环境配置。实际凭据留在部署环境。为各环境登记前端入口下的 `/api/auth/login` 回调地址。将 `API_UPSTREAM` 设为所选后端地址，例如 `http://127.0.0.1:8000`。本机开发端口与课堂示例相同，请先停止占用端口的示例进程。
2. **准备依赖。** 在 `frontend/` 执行 `npm ci`。选 Python 时，在 `backend-python/` 执行 `python3 -m venv .venv` 和 `.venv/bin/python -m pip install -r requirements.lock`。选 Node.js 时，在 `backend-node/` 执行 `npm ci`。按对应 README 运行数据库迁移，仅在开发或隔离测试库导入模拟数据。
3. **先启动后端，再启动前端。** 打开两个终端，分别进入所选后端目录和 `frontend/`。UAT 和生产需要事先准备 Nginx、站点证书、端口权限和已审核的迁移。表中命令只启动本地进程，不会自动发布或切换线上流量。

| 环境 | 后端目录 | 前端目录 |
| --- | --- | --- |
| development | `bash scripts/dev.sh` | `bash scripts/dev.sh` |
| UAT | `bash scripts/start-uat.sh` | `npm run build:uat` 后执行 `bash scripts/start-uat.sh` |
| production | `bash scripts/start-production.sh` | `npm run build:production` 后执行 `bash scripts/start-production.sh` |

### 联调与验收

只有 `GET /api/auth/login` 免登录，并且复用此路径接收授权回调。其余接口均经过后端认证拦截器。无会话返回 `401`，有会话的每个请求都向授权服务校验一次访问令牌。部署前确认身份服务支持令牌内省。前端只使用会话 Cookie 和 CSRF 令牌。

使用开发环境 G07 演示用户登录。查询 `R07` 应显示完成，`R06` 应显示失败，`R99` 应显示未找到。遇到错误时，用响应头 `X-Request-ID` 对照后端 JSON 日志。切换后端时更换代理目标，重启代理并重新登录。两套实现应返回相同字段和状态码。

## 许可

[MIT License](LICENSE)

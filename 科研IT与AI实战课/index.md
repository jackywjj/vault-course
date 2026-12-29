# 科研 IT 与 AI 实战课

玩AI的杰克叔叔 · 90 分钟 · 28 节 · 56 页课件

[课件 PPTX](科研IT与AI实战课.pptx) · [课前准备](labs/prepare.md) · [实验附录](#实验附录)

## 课程目录

每节对应两页课件。奇数页讲解，偶数页列出注意事项。点击节名阅读讲义，点击「注意事项」直接查看排查清单。

[课程导读](#课程导读)　/　[网络与远程访问](#网络与远程访问)　/　[Linux 任务管理](#linux-任务管理)　/　[Web 应用与数据库](#web-应用与数据库)　/　[AI 与科研复核](#ai-与科研复核)

## 课程导读

- [01　科研任务与学习路径](01-overview/01-workflow.md) · [注意事项](01-overview/01-workflow.md#注意事项)　P01–P02

## 网络与远程访问

- [02　FRP 的连接与转发路径](02-network/02-frp.md) · [注意事项](02-network/02-frp.md#注意事项)　P03–P04
- [03　TCP、UDP 与 HTTP 的分工](02-network/03-protocols.md) · [注意事项](02-network/03-protocols.md#注意事项)　P05–P06
- [04　公网服务器的 frps 配置](02-network/04-frps.md) · [注意事项](02-network/04-frps.md#注意事项)　P07–P08
- [05　实验室服务器的 frpc 配置](02-network/05-frpc.md) · [注意事项](02-network/05-frpc.md#注意事项)　P09–P10
- [06　用 systemd 管理服务](02-network/06-systemd.md) · [注意事项](02-network/06-systemd.md#注意事项)　P11–P12
- [07　验证远程访问](02-network/07-verification.md) · [注意事项](02-network/07-verification.md#注意事项)　P13–P14

## Linux 任务管理

- [08　SSH 登录与文件查看](03-linux/08-ssh.md) · [注意事项](03-linux/08-ssh.md#注意事项)　P15–P16
- [09　用 tmux 保留远程会话](03-linux/09-tmux.md) · [注意事项](03-linux/09-tmux.md#注意事项)　P17–P18
- [10　从日志定位磁盘写入故障](03-linux/10-storage.md) · [注意事项](03-linux/10-storage.md#注意事项)　P19–P20

## Web 应用与数据库

- [11　Python 的类与对象](04-web/11-objects.md) · [注意事项](04-web/11-objects.md#注意事项)　P21–P22
- [12　路由、控制器与模型](04-web/12-routing.md) · [注意事项](04-web/12-routing.md#注意事项)　P23–P24
- [13　数据模型与存储结构](04-web/13-models.md) · [注意事项](04-web/13-models.md#注意事项)　P25–P26
- [14　MySQL 的表关联与约束](04-web/14-mysql.md) · [注意事项](04-web/14-mysql.md#注意事项)　P27–P28
- [15　MongoDB 的文档与嵌套查询](04-web/15-mongodb.md) · [注意事项](04-web/15-mongodb.md#注意事项)　P29–P30
- [16　Redis 缓存与过期策略](04-web/16-redis.md) · [注意事项](04-web/16-redis.md#注意事项)　P31–P32
- [17　Flask 路由与 SQLAlchemy 查询](04-web/17-flask.md) · [注意事项](04-web/17-flask.md#注意事项)　P33–P34
- [18　接口测试与异常处理](04-web/18-api-tests.md) · [注意事项](04-web/18-api-tests.md#注意事项)　P35–P36
- [19　用 Express 和 MongoDB 实现同一接口](04-web/19-express.md) · [注意事项](04-web/19-express.md#注意事项)　P37–P38
- [20　Nginx 反向代理](04-web/20-nginx.md) · [注意事项](04-web/20-nginx.md#注意事项)　P39–P40
- [21　排查 502 错误](04-web/21-bad-gateway.md) · [注意事项](04-web/21-bad-gateway.md#注意事项)　P41–P42

## AI 与科研复核

- [22　用 AI 提取并核对文献依据](05-research/22-evidence.md) · [注意事项](05-research/22-evidence.md#注意事项)　P43–P44
- [23　数据完整性检查](05-research/23-integrity.md) · [注意事项](05-research/23-integrity.md#注意事项)　P45–P46
- [24　验证 AI 生成的分析脚本](05-research/24-validation.md) · [注意事项](05-research/24-validation.md#注意事项)　P47–P48
- [25　图表选择与数据标注](05-research/25-charts.md) · [注意事项](05-research/25-charts.md#注意事项)　P49–P50
- [26　研究结论的证据边界](05-research/26-reporting.md) · [注意事项](05-research/26-reporting.md#注意事项)　P51–P52
- [27　独立复算与结果复现](05-research/27-reproduction.md) · [注意事项](05-research/27-reproduction.md#注意事项)　P53–P54
- [28　缺失值与统计口径](05-research/28-missing-values.md) · [注意事项](05-research/28-missing-values.md#注意事项)　P55–P56

## 实验附录

- **环境准备**　[本机练习与材料提取](labs/prepare.md) · [Debian 教学机](labs/debian.md)
- **远程访问与任务**　[FRP 拓扑图](assets/frp.png) · [双机配置](labs/network.md) · [Linux 日志](labs/linux.md)
- **数据服务**　[准备环境](labs/database.md) · [MySQL](labs/mysql.md) · [MongoDB](labs/mongodb.md) · [Redis](labs/redis.md)
- **Web 应用**　[接口与测试](labs/web.md) · [Nginx](labs/proxy.md) · [Node.js 依赖](labs/dependencies.md)
- **科研复核**　[计时数据与复算脚本](labs/research.md)

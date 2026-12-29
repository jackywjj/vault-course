# 科研 IT 与 AI 实战课

玩AI的杰克叔叔 · 90 分钟 · 5 个场景 · 25 节 · 29 页课件

[课件 PPTX](科研IT与AI实战课.pptx) · [课前准备](labs/prepare.md) · [实验附录](#实验附录)

## 课程目录

点击节名阅读讲义，点击「注意事项」查看具体的排查步骤。课件前四个场景各有一页注意事项，最后一个场景以电子表格复算收尾。

[课程导读](#课程导读)　/　[远程访问](#场景一-从校外查看实验室进度)　/　[运行计算](#场景二-在服务器上运行计算)　/　[查询任务](#场景三-查询任务是否完成)　/　[AI 文件核对](#场景四-用-ai-提取并核对文件)　/　[复核耗时](#场景五-复核任务运行耗时)

## 课程导读

- [01　科研任务与学习路径](01-overview/01-workflow.md) · [注意事项](01-overview/01-workflow.md#注意事项)　P01

## 场景一 从校外查看实验室进度

- [02　FRP 的连接与转发路径](02-network/02-frp.md) · [注意事项](02-network/02-frp.md#注意事项)　P02
- [03　TCP、UDP 与 HTTP 的分工](02-network/03-protocols.md) · [注意事项](02-network/03-protocols.md#注意事项)　P03
- [04　公网服务器的 frps 配置](02-network/04-frps.md) · [注意事项](02-network/04-frps.md#注意事项)　P04
- [05　实验室服务器的 frpc 配置](02-network/05-frpc.md) · [注意事项](02-network/05-frpc.md#注意事项)　P05
- [06　用 systemd 管理服务](02-network/06-systemd.md) · [注意事项](02-network/06-systemd.md#注意事项)　P06
- [07　验证远程访问](02-network/07-verification.md) · [注意事项](02-network/07-verification.md#注意事项)　P07

本场景的注意事项汇总见课件 P08。

## 场景二 在服务器上运行计算

- [08　SSH 登录与文件查看](03-linux/08-ssh.md) · [注意事项](03-linux/08-ssh.md#注意事项)　P09
- [09　用 tmux 保留远程会话](03-linux/09-tmux.md) · [注意事项](03-linux/09-tmux.md#注意事项)　P10
- [10　从日志定位磁盘写入故障](03-linux/10-storage.md) · [注意事项](03-linux/10-storage.md#注意事项)　P11

本场景的注意事项汇总见课件 P12。

## 场景三 查询任务是否完成

- [11　Web 应用开发](04-web/11-web-development.md) · [注意事项](04-web/11-web-development.md#注意事项)　P13
- [12　数据模型与存储结构](04-web/12-models.md) · [注意事项](04-web/12-models.md#注意事项)　P14
- [13　MySQL 的表关联与约束](04-web/13-mysql.md) · [注意事项](04-web/13-mysql.md#注意事项)　P15
- [14　MongoDB 的文档与嵌套查询](04-web/14-mongodb.md) · [注意事项](04-web/14-mongodb.md#注意事项)　P16
- [15　Redis 缓存与过期策略](04-web/15-redis.md) · [注意事项](04-web/15-redis.md#注意事项)　P17
- [16　Flask 路由与 SQLAlchemy 查询](04-web/16-flask.md) · [注意事项](04-web/16-flask.md#注意事项)　P18
- [17　接口测试与异常处理](04-web/17-api-tests.md) · [注意事项](04-web/17-api-tests.md#注意事项)　P19
- [18　用 Express 和 MongoDB 实现同一接口](04-web/18-express.md) · [注意事项](04-web/18-express.md#注意事项)　P20
- [19　Nginx 反向代理](04-web/19-nginx.md) · [注意事项](04-web/19-nginx.md#注意事项)　P21
- [20　排查 502 错误](04-web/20-bad-gateway.md) · [注意事项](04-web/20-bad-gateway.md#注意事项)　P22

本场景的注意事项汇总见课件 P23。

## 场景四 用 AI 提取并核对文件

- [21　用 AI 提取并核对文件](05-research/21-file-review.md) · [注意事项](05-research/21-file-review.md#注意事项)　P24
- [22　用 Skill Creator 创建自己的 Skill](05-research/22-skill-creator.md) · [注意事项](05-research/22-skill-creator.md#注意事项)　P25

本场景的注意事项汇总见课件 P26。

## 场景五 复核任务运行耗时

- [23　数据完整性检查](05-research/23-integrity.md) · [注意事项](05-research/23-integrity.md#注意事项)　P27
- [24　验证 AI 生成的分析脚本](05-research/24-validation.md) · [注意事项](05-research/24-validation.md#注意事项)　P28
- [25　缺失值与统计口径](05-research/25-missing-values.md) · [注意事项](05-research/25-missing-values.md#注意事项)　P29

## 实验附录

- **环境准备**　[本机练习与材料提取](labs/prepare.md) · [Debian 教学机](labs/debian.md)
- **远程访问与任务**　[FRP 拓扑图](assets/frp.png) · [双机配置](labs/network.md) · [Linux 日志](labs/linux.md)
- **数据服务**　[准备环境](labs/database.md) · [MySQL](labs/mysql.md) · [MongoDB](labs/mongodb.md) · [Redis](labs/redis.md)
- **Web 应用**　[接口与测试](labs/web.md) · [Nginx](labs/proxy.md) · [Node.js 依赖](labs/dependencies.md)
- **科研复核**　[模拟方法文件、计时数据与复算脚本](labs/research.md)

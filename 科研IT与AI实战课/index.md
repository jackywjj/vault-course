# 科研 IT 与 AI 实战课

玩AI的杰克叔叔 · 90 分钟 · 28 页 · Debian 13

第 10 天，甲栏平均体重 38 kg，乙栏 34 kg。能据此说甲栏长得更快吗？从 4 头猪的 8 条模拟记录出发，跟着同一个耳号查进度、读日志、查数据库，最后用 Python 和 AI 核对结论。

[下载课件](科研IT与AI实战课.pptx) · [实操速查](资料/实操速查.md) · [实验材料](资料/实验材料.md) · [逐页索引](#逐页索引与参考资料) · [按名称查找样例](#课堂样例索引)

## 从哪里开始

- **跟课**　打开课件，按下方页码进入速查。每页都有讲解、实操、验收和 AI 提示词。课件的讲者备注也保留了这些内容。
- **先练数据**　从[模拟称重记录](资料/实验材料.md#模拟数据)入手，按[本机练习](资料/实操速查.md#本机练习)复算。只需 Python 3.10 或更高版本。也可以直接跳到 [P25 的结果表](资料/实操速查.md#p25)。
- **搭建完整实验**　准备两台获准使用的 Debian 13 教学机，按[课前准备](资料/实操速查.md#课前准备)操作。部署、重启与双机访问需在自己的教学环境中验证。

## 模块与材料

| 页码 | 用时 | 课堂任务 | 配套材料 |
| --- | ---: | --- | --- |
| [P01](资料/实操速查.md#p01) | 3 分钟 | 手算 A01 的日增重 | [原单与核对表](资料/实验材料.md#模拟数据) |
| [P02–P07](资料/实操速查.md#p02) | 21 分钟 | 从校外查看实验室进度 | [FRP 拓扑图](资料/frp.png) · [双机配置](资料/实验材料.md#远程进度) |
| [P08–P10](资料/实操速查.md#p08) | 9 分钟 | 接回任务，查找汇总表缺行的原因 | [任务日志与快照](资料/实验材料.md#任务日志) |
| [P11–P21](资料/实操速查.md#p11) | 32 分钟 | 按耳号查询，比较两套实现并排查 502 | [Web 架构图](资料/web.png) · [数据库](资料/实验材料.md#数据库) · [应用](资料/实验材料.md#查询应用) · [代理](资料/实验材料.md#反向代理) · [依赖](资料/实验材料.md#依赖版本) |
| [P22–P28](资料/实操速查.md#p22) | 25 分钟 | 核对方法段、异常记录和组会结论 | [方法段与模拟数据](资料/实验材料.md#模拟数据) · [复算脚本](资料/实验材料.md#科研复算) |

## 逐页索引与参考资料

点击课题查看该页实操。参考链接来自课件的讲者备注，模拟案例的原始记录见实验材料。

| 页码 | 课题与操作 | 参考资料 |
| --- | --- | --- |
| P01 | [科研 IT 与 AI 实战课](资料/实操速查.md#p01) | 课堂示例 |
| P02 | [用 frp 做内网穿透，从校外查看实验室进度页](资料/实操速查.md#p02) | [frp 的 TCP 代理与端口映射](https://gofrp.org/zh-cn/docs/examples/ssh/) |
| P03 | [TCP 和 UDP 负责传输，HTTP 规定网页交互](资料/实操速查.md#p03) | [TCP](https://www.rfc-editor.org/rfc/rfc9293.html) · [UDP](https://www.rfc-editor.org/rfc/rfc768.html) · [HTTP 语义](https://www.rfc-editor.org/rfc/rfc9110.html) · [HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html) · [frp 的 TLS 配置](https://gofrp.org/zh-cn/docs/features/common/network/network-tls/) |
| P04 | [在公网服务器上配置 frps](资料/实操速查.md#p04) | [frp 0.72.1 官方发行包](https://github.com/fatedier/frp/releases/tag/v0.72.1) · [服务端代理端口限制](https://gofrp.org/zh-cn/docs/features/common/server-manage/) · [文件令牌认证](https://gofrp.org/zh-cn/docs/features/common/authentication/) · [frp 的 TLS 配置](https://gofrp.org/zh-cn/docs/features/common/network/network-tls/) |
| P05 | [在实验室内网服务器上配置 frpc](资料/实操速查.md#p05) | [frp 的 TCP 代理与端口映射](https://gofrp.org/zh-cn/docs/examples/ssh/) · [文件令牌认证](https://gofrp.org/zh-cn/docs/features/common/authentication/) · [frp 的 TLS 配置](https://gofrp.org/zh-cn/docs/features/common/network/network-tls/) |
| P06 | [用 systemd 分别启动两端服务并设置开机自启](资料/实操速查.md#p06) | [Debian 13 systemctl](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html) |
| P07 | [从校外验证实验室进度页](资料/实操速查.md#p07) | [Debian 13 journalctl](https://manpages.debian.org/trixie/systemd/journalctl.1.en.html) |
| P08 | [用 SSH 登录服务器，找到称重表和日志](资料/实操速查.md#p08) | [Linux 进程查看](https://man7.org/linux/man-pages/man1/ps.1.html) · [Debian 13（trixie）发行说明](https://www.debian.org/releases/trixie/) |
| P09 | [用 tmux 保留远程会话](资料/实操速查.md#p09) | [tmux 手册](https://man.openbsd.org/tmux.1) · [Linux 进程查看](https://man7.org/linux/man-pages/man1/ps.1.html) · [frp 官方指南，使用 systemd](https://gofrp.org/zh-cn/docs/setup/systemd/) |
| P10 | [写入汇总表失败，先查输出盘的可用空间](资料/实操速查.md#p10) | [文件系统空间检查](https://man7.org/linux/man-pages/man1/df.1.html) |
| P11 | [开发 Web 应用，先用一个类描述猪的个体档案](资料/实操速查.md#p11) | [Python 官方教程，类、对象和方法](https://docs.python.org/zh-cn/3/tutorial/classes.html) |
| P12 | [按耳号查日增重，路由、控制器和模型各有分工](资料/实操速查.md#p12) | [Flask 路由](https://flask.palletsprojects.com/en/stable/quickstart/) · [SQLAlchemy ORM 入门](https://docs.sqlalchemy.org/en/20/orm/quickstart.html) · [Express 路由与请求参数](https://expressjs.com/en/guide/routing.html) |
| P13 | [模型类、个体对象和属性在数据库中的对应关系](资料/实操速查.md#p13) | [Python 官方教程，类、对象和方法](https://docs.python.org/zh-cn/3/tutorial/classes.html) · [SQLAlchemy ORM 入门](https://docs.sqlalchemy.org/en/20/orm/quickstart.html) · [MongoDB，数据库与集合](https://www.mongodb.com/docs/manual/core/databases-and-collections/) · [MongoDB 文档](https://www.mongodb.com/docs/manual/core/document/) · [嵌套数据](https://www.mongodb.com/docs/manual/data-modeling/embedding/) |
| P14 | [查询 A01 时，MySQL 用耳号关联两张表](资料/实操速查.md#p14) | [MySQL 表和约束](https://dev.mysql.com/doc/refman/8.4/en/create-table.html) · [视图](https://dev.mysql.com/doc/refman/8.4/en/create-view.html) · [SQLAlchemy ORM 入门](https://docs.sqlalchemy.org/en/20/orm/quickstart.html) |
| P15 | [用 MongoDB 查询 A01，一份文档包含两次称重](资料/实操速查.md#p15) | [MongoDB 文档](https://www.mongodb.com/docs/manual/core/document/) · [嵌套数据](https://www.mongodb.com/docs/manual/data-modeling/embedding/) · [MongoDB，数据库与集合](https://www.mongodb.com/docs/manual/core/databases-and-collections/) |
| P16 | [多人查询同一耳号时，用 Redis 缓存 60 秒](资料/实操速查.md#p16) | [Redis 缓存读取流程](https://redis.io/docs/latest/develop/use-cases/cache-aside/) · [SET 过期参数](https://redis.io/docs/latest/commands/set/) |
| P17 | [Flask 把请求交给控制器，SQLAlchemy 负责查库](资料/实操速查.md#p17) | [Flask 路由](https://flask.palletsprojects.com/en/stable/quickstart/) · [SQLAlchemy ORM 入门](https://docs.sqlalchemy.org/en/20/orm/quickstart.html) · [MySQL 驱动](https://docs.sqlalchemy.org/en/20/dialects/mysql.html) |
| P18 | [用同一个查询地址验证缓存和异常处理](资料/实操速查.md#p18) | [Flask 路由](https://flask.palletsprojects.com/en/stable/quickstart/) · [Redis 缓存读取流程](https://redis.io/docs/latest/develop/use-cases/cache-aside/) |
| P19 | [同一个 Web 应用，两种实现都能按耳号查询](资料/实操速查.md#p19) | [Express 路由](https://expressjs.com/en/guide/routing/) · [MongoDB 官方驱动查询](https://www.mongodb.com/docs/drivers/node/current/crud/query/retrieve/) · [MongoDB，数据库与集合](https://www.mongodb.com/docs/manual/core/databases-and-collections/) · [Express 路由与请求参数](https://expressjs.com/en/guide/routing.html) |
| P20 | [用 Nginx 为耳号查询应用设置统一入口](资料/实操速查.md#p20) | [Nginx 代理模块](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) · [配置检查及重载](https://nginx.org/en/docs/switches.html) |
| P21 | [排查 502 时，对照日志里的上游端口](资料/实操速查.md#p21) | [Nginx 代理模块](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) · [配置检查及重载](https://nginx.org/en/docs/switches.html) |
| P22 | [用 Python 调用 AI，从论文方法段提取证据](资料/实操速查.md#p22) | [OpenAI Responses API Python 示例](https://developers.openai.com/api/docs/quickstart/) · [Python SDK](https://github.com/openai/openai-python) · [NC3Rs 对实验单位、群养与重复测量的说明](https://eda.nc3rs.org.uk/experimental-design-unit) |
| P23 | [8 条记录里，只有 7 个不同的耳号和试验日组合](资料/实操速查.md#p23) | 课堂示例 |
| P24 | [用一份异常表和一份正常表验收 AI 生成的脚本](资料/实操速查.md#p24) | 课堂示例 |
| P25 | [甲栏平均末重更高，乙栏平均日增重更高](资料/实操速查.md#p25) | 课堂示例 |
| P26 | [组会汇报只写数据能支持的结论](资料/实操速查.md#p26) | [NC3Rs 对实验单位、群养与重复测量的说明](https://eda.nc3rs.org.uk/experimental-design-unit) |
| P27 | [从四条称重记录复算乙栏的平均日增重](资料/实操速查.md#p27) | 课堂示例 |
| P28 | [缺少一天记录，只能算出有记录日的平均奶量](资料/实操速查.md#p28) | 课堂示例 |

## 课堂样例索引

点击名称可直接查看对应内容。需要运行时，请按[提取课堂文件](资料/实操速查.md#提取课堂文件)的步骤操作。

| 分组 | 课堂样例 |
| --- | --- |
| 模拟数据 | [异常表](资料/实验材料.md#dataweights_checkcsv) · [称重原单](资料/实验材料.md#dataweights_recordmd) · [核对版称重表](资料/实验材料.md#dataweightscsv) · [方法原文](资料/实验材料.md#datamethodtxt) · [人工摘录](资料/实验材料.md#datamethod_referencemd) · [奶量记录](资料/实验材料.md#datamilkcsv) |
| 远程进度 | [进度页](资料/实验材料.md#frpstatus-g07indexmd) · [安装脚本](资料/实验材料.md#frpfetchsh) · [frps 配置](资料/实验材料.md#frpfrpstoml) · [frps 服务](资料/实验材料.md#frpfrpsservice) · [frpc 配置](资料/实验材料.md#frpfrpctoml) · [frpc 服务](资料/实验材料.md#frpfrpcservice) |
| 任务日志 | [计数任务](资料/实验材料.md#linuxcountpy) · [R06 日志](资料/实验材料.md#linuxrunsr06runtxt) · [故障快照](资料/实验材料.md#linuxrunsr06snapshottxt) · [R06 汇总](资料/实验材料.md#linuxrunsr06summarycsv) · [R07 日志](资料/实验材料.md#linuxrunsr07runtxt) · [R07 汇总](资料/实验材料.md#linuxrunsr07summarycsv) |
| 数据库 | [生成本地凭据](资料/实验材料.md#webpreparepy) · [软件源脚本](资料/实验材料.md#quickreposh) · [查询入口](资料/实验材料.md#webdbsh) · [MySQL 源](资料/实验材料.md#webconfigmysqlsources) · [MySQL 配置](资料/实验材料.md#webconfigr07-mysqlcnf) · [初始化表与视图](资料/实验材料.md#webinitsql) · [MySQL 只读账号](资料/实验材料.md#webmysql-readersh) · [关联查询](资料/实验材料.md#webquerysql) · [MongoDB 源](资料/实验材料.md#webconfigmongodbsources) · [MongoDB 配置](资料/实验材料.md#webconfigmongodconf) · [模拟文档](资料/实验材料.md#webseedjs) · [MongoDB 只读账号](资料/实验材料.md#webmongo-readerjs) · [Redis 配置](资料/实验材料.md#webconfigr07-redisconf) |
| 查询应用 | [Pig 类](资料/实验材料.md#webpigpy) · [Python 依赖](资料/实验材料.md#webrequirementstxt) · [Flask 应用](资料/实验材料.md#webapppy) · [Node.js 依赖](资料/实验材料.md#webpackagejson) · [Express 应用](资料/实验材料.md#webservermjs) · [交互表单](资料/实验材料.md#webstaticindexmd) · [接口检查](资料/实验材料.md#webcheck_httppy) |
| 反向代理 | [502 日志](资料/实验材料.md#nginxerror-502txt) · [Nginx 配置](资料/实验材料.md#nginxnginxconf) |
| 科研复算 | [方法段提取](资料/实验材料.md#researchread_methodpy) · [日增重检查](资料/实验材料.md#researchcheck_adgpy) · [奶量复算](资料/实验材料.md#researchcheck_milkpy) |
| 依赖版本 | [Node.js 依赖锁定清单](资料/实验材料.md#webpackage-lockjson) |

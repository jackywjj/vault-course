# 19　用 Express 和 MongoDB 实现同一接口

[课程目录](../index.md) / [Web 应用与数据库](../index.md#web-应用与数据库)　·　课件 P37–P38　·　2 分钟

客户端关心请求路径、状态码和响应字段。替换后端实现时，先用同一组请求核对这三项，再比较各自如何读取数据。

| 步骤 | Flask | Express |
| --- | --- | --- |
| 读取参数 | `/tasks/<task_id>` | `/tasks/:task_id` |
| 查询依据 | MySQL 主键，优先查 Redis | MongoDB 文档的 `_id` |
| 成功响应 | `task_id`、`status` | `task_id`、`status` |

## 在实验室机对比两端

保持 Flask 运行。在终端 C 用 `worker` 操作，确认 Node.js 版本至少为 20.19。依赖版本由[锁定清单](../labs/dependencies.md)指定。

```bash
cd /workdisk/debian13-lab/web
sudo apt install nodejs npm
node --version
npm ci --ignore-scripts --no-audit --no-fund
node --env-file=private/express.env server.mjs
```

回到终端 B，使用[同一份接口检查脚本](../labs/web.md)。

```bash
cd /workdisk/debian13-lab/web
python3 check_http.py 8000
python3 check_http.py 3000
```

查询一个执行失败的任务时，HTTP 仍可返回 200，正文中的 `failed` 表示任务状态。验证完毕后，在终端 C 按 `Ctrl+C` 结束 Express，下一节保留 Flask。

## 注意事项

- **启动时不识别参数**　用 node --version 核对当前终端实际使用的 Node.js 版本。
- **依赖安装失败**　确认 package.json 和锁定文件来自同一版课堂材料。
- **连不上 MongoDB**　核对启动命令加载的环境文件、数据库名和账号权限。
- **两套接口结果不同**　用同一编号分别请求 3000 和 8000，核对来源与任务状态。

## 课堂自查

分别在 8000 和 3000 端口请求 /tasks/R07、/tasks/R06 和 /tasks/R99。

**核对结果**　两个接口对 R07 返回 done，对 R06 返回 failed，查询 R99 都返回 404。

## AI 提示词

> 对照 Flask 与 Express 的 GET /tasks/R07，列出路由参数、查询条件、响应字段和查无记录的处理。

## 参考资料

- [Express 路由](https://expressjs.com/en/guide/routing/)
- [MongoDB 官方驱动查询](https://www.mongodb.com/docs/drivers/node/current/crud/query/retrieve/)
- [MongoDB，数据库与集合](https://www.mongodb.com/docs/manual/core/databases-and-collections/)
- [Express 路由与请求参数](https://expressjs.com/en/guide/routing.html)

---

[上一节](../04-web/18-api-tests.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/20-nginx.md)

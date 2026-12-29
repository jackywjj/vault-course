# 18　用 Express 和 MongoDB 实现同一接口

[课程目录](../index.md) / [场景三 查询任务是否完成](../index.md#场景三-查询任务是否完成)　·　课件 P20　·　6 分钟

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

## 用提示词替换后端

用 4 分钟对照 [Node.js 与 MongoDB 提示词](../prompts/express.md)和 [Python 与 MySQL 提示词](../prompts/flask.md)。两套扩展项目都使用 `/api`。一次选择一个上游，将开发代理从 `127.0.0.1:8000` 切换到 `127.0.0.1:3000` 后重新登录，前端请求路径不变。

检查三个结果。已登录时，`R07` 显示完成，`R06` 显示失败，`R99` 显示未找到。再检查 MongoDB 的组内任务编号唯一索引和列表查询条件，确保另一组用户看不到 G07 的记录。上面的 `check_http.py` 仅适用于课堂示例，扩展项目应使用带会话的接口测试。

## 注意事项

- **启动时不识别参数**　若终端提示无法识别 `--env-file`，在同一窗口执行 `node --version`，课堂要求至少为 20.19。若版本低于要求，用 `command -v node` 确认当前终端实际调用的程序路径。
- **依赖安装失败**　先在 `web` 目录核对 `package.json` 和 `package-lock.json` 是否齐全。若 `npm ci` 提示两份文件的版本不一致，从同一版课程材料重新提取到空目录，再按本节命令安装。
- **连不上 MongoDB**　确认终端 C 位于 `web` 目录，启动参数中有 `--env-file=private/express.env`。用 `bash db.sh mongo` 测试同一账号，能读出 `R07` 就说明它有权查询教学库。
- **两套接口结果不同**　在终端 B 用 `check_http.py` 分别检查两个端口，逐行对齐 `R07`、`R06` 和 `R99` 的结果。若 8000 端口显示 `Redis`，等缓存过期后再查。随后对照 3000 端口的结果，核对两个库中的任务状态。

## 课堂自查

分别在 8000 和 3000 端口请求 /tasks/R07、/tasks/R06 和 /tasks/R99。

**核对结果**　两个接口对 R07 返回 done，对 R06 返回 failed，查询 R99 都返回 404。

## AI 提示词

> 对照 Flask 与 Express 的 GET /tasks/R07，列出路由参数、查询条件、响应字段和查无记录的处理。

## 参考资料

- [MongoDB 官方驱动查询](https://www.mongodb.com/docs/drivers/node/current/crud/query/retrieve/)
- [MongoDB，数据库与集合](https://www.mongodb.com/docs/manual/core/databases-and-collections/)
- [Express 路由与请求参数](https://expressjs.com/en/guide/routing/)

---

[上一节](../04-web/17-api-tests.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/19-nginx.md)

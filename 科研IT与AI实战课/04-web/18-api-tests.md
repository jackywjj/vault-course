# 18　接口测试与异常处理

[课程目录](../index.md) / [场景三 查询任务是否完成](../index.md#场景三-查询任务是否完成)　·　课件 P20　·　3 分钟

缓存测试需要同时观察响应正文和响应头。两次请求返回的状态应该一致，但数据来源可能变化。演示前按[第 16 节](16-redis.md)检查 `course:task:R07` 的剩余时间，确认 `TTL` 返回 `-2` 后再开始。

## 终端 A 启动 Flask

在实验室机以 `worker` 运行服务。保持终端开启，只在教学机本机访问。

```bash
cd /workdisk/debian13-lab/web
source .venv/bin/activate
python3 -m flask --app app run --host 127.0.0.1 --port 8000
```

## 终端 B 观察响应

```bash
cd /workdisk/debian13-lab/web
curl -i http://127.0.0.1:8000/tasks/R07
curl -i http://127.0.0.1:8000/tasks/R07
curl -i http://127.0.0.1:8000/tasks/R99
sleep 61
curl -i http://127.0.0.1:8000/tasks/R07
python3 check_http.py 8000
```

`curl -i` 会一起显示响应头和正文。把 HTTP 状态码、`X-Source` 和任务状态分开记录。检查脚本还会发起请求，应放在手动观察之后运行。

## 注意事项

- **缓存命中顺序与预期不同**　先停下其他终端的查询，等演示键过期，再连续手动查两次 `R07`。依次记下 `MySQL` 和 `Redis` 两个来源。`check_http.py` 也会查询同一个编号，提前运行会影响第一次观察。
- **响应头里找不到来源**　把 `curl` 换成 `curl -i`，在正文上方的响应头里找 `X-Source`。先用 `R07` 确认返回 `200`，此时应能看到来源。示例中 `R99` 的错误响应没有设置这个字段。
- **把查不到任务当成故障**　在同一个端口先查 `R07`，确认收到 `200` 和 `done`，再只改编号查 `R99`。如果状态码为 `404`，正文中还有“未找到任务”，说明控制器已处理请求，教学库里没有这个编号。
- **接口返回 503**　先记下请求时间，回到终端 A 找到对应的请求记录。再到 `web` 目录执行 `bash db.sh mysql < query.sql` 核对数据库连接。若查询失败，先排查服务和账号权限，保留已有任务记录。

## 课堂自查

从空缓存开始，在 8000 端口连续查两次 R07，再查 R99，等 61 秒后重查 R07。

**核对结果**　R07 前两次均为 200 和 done，来源依次为 MySQL、Redis。R99 返回 404，过期后 R07 再查 MySQL。

## AI 提示词

> 为本机 8000 的 /tasks/R07 写 curl 测试，覆盖首次查询、命中、过期和未知任务 R99。列出预期状态码、X-Source 和正文。

## 参考资料

- [Flask 路由](https://flask.palletsprojects.com/en/stable/quickstart/)
- [Redis 缓存读取流程](https://redis.io/docs/latest/develop/use-cases/cache-aside/)

---

[上一节](../04-web/17-flask.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/19-express.md)

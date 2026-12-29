# 12　路由、控制器与模型

[课程目录](../index.md) / [Web 应用与数据库](../index.md#web-应用与数据库)　·　课件 P23–P24　·　3 分钟

收到一个查询请求后，先看它匹配哪条路由，再看谁负责读取数据、选择状态码和组织响应。沿着请求方向排查，比同时检查所有组件更容易定位问题。

## 两条查询路径

```mermaid
flowchart LR
    C[客户端] --> N[Nginx 8081]
    N --> F[Flask 8000]
    F --> R[Redis 6379]
    F -->|缓存未命中| S[SQLAlchemy]
    S --> D[(MySQL 3306)]
    C --> E[Express 3000]
    E --> M[(MongoDB 27017)]
```

| 分工 | 需要确认的问题 |
| --- | --- |
| 路由 | `GET /tasks/R07` 能否匹配 `/tasks/<task_id>`？路径参数是什么？ |
| 控制器 | 从缓存还是数据库取值？记录不存在时，返回什么状态码？ |
| 模型 | 哪个字段是主键？查询结果怎样映射成对象？ |

请求进入控制器后，找不到任务也可能返回 404。排查时先确认路由是否匹配，再核对数据库中有没有这个编号。

[查看两套应用的代码](../labs/web.md)

## 注意事项

- **请求返回 404**　先核对 /tasks/ 路径，再看响应正文是否提示找不到任务。
- **编号格式不合法**　本课接口只接受 1 至 12 位英文字母或数字。
- **请求成功却显示 failed**　HTTP 200 表示查询成功，任务执行结果看 status。
- **找不到预期的查询记录**　先查响应头 X-Source，确认请求是否命中缓存。

## 课堂自查

沿图跟踪 GET /tasks/R07，再将编号换成 R99，指出两次请求在哪一步产生不同结果。

**核对结果**　两次请求都匹配路由。R07 返回 200 和 done，R99 查无记录，返回 404。

## AI 提示词

> 以 GET /tasks/R07 为例，解释路由、控制器和 Task 模型的分工。为什么查询 R99 会返回 404？

## 参考资料

- [Flask 路由](https://flask.palletsprojects.com/en/stable/quickstart/)
- [SQLAlchemy ORM 入门](https://docs.sqlalchemy.org/en/20/orm/quickstart.html)
- [Express 路由与请求参数](https://expressjs.com/en/guide/routing.html)

---

[上一节](../04-web/11-objects.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/13-models.md)

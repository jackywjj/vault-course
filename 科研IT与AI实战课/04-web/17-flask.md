# 17　Flask 路由与 SQLAlchemy 查询

[课程目录](../index.md) / [Web 应用与数据库](../index.md#web-应用与数据库)　·　课件 P33–P34　·　3 分钟

Flask 把路径中的任务编号传给处理函数。缓存没有结果时，SQLAlchemy 按主键查询任务表，处理函数从返回的对象中读取状态。

## 跟踪查询

在实验室机终端 A 以 `worker` 操作。先完成[数据库准备](../labs/database.md)，再检查[应用代码](../labs/web.md)。

```bash
cd /workdisk/debian13-lab/web
grep -nE 'class Task|@app.get|def task|cache.get|session.get|row.status|cache.set' app.py
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pip check
```

读到 `row = session.get(Task, task_id)` 时，分别追踪三种分支。查到任务就读出 `row.status`。查无记录会返回 404。数据库暂时不可用时，接口返回 503，调用方不应把它记成任务不存在。

虚拟环境只负责 Python 依赖。应用连接数据库使用本机的 `private/flask.env`，不要把这个文件放入讲义或发给 AI。

## 注意事项

- **导入模块失败**　确认当前 Python 来自课堂虚拟环境，再检查依赖安装结果。
- **启动时找不到连接配置**　核对 private/flask.env 的路径和权限，避免输出密钥。
- **查询没有返回对象**　先判断查询结果是否为空，再读取任务状态。
- **响应一直来自 MySQL**　查看 Redis 的连接与权限。缓存异常时本课接口会继续查库。

## 课堂自查

在 web/app.py 找到 task(task_id)、session.get(Task, task_id) 和 row.status，跟踪返回分支。

**核对结果**　R07 的状态为 done，查无记录时控制器返回 404。

## AI 提示词

> 给所附 Flask 查询函数标注路由、控制器和 Task 模型，说明 SQLAlchemy 如何通过 PyMySQL 读取任务记录。

## 参考资料

- [Flask 路由](https://flask.palletsprojects.com/en/stable/quickstart/)
- [SQLAlchemy ORM 入门](https://docs.sqlalchemy.org/en/20/orm/quickstart.html)
- [MySQL 驱动](https://docs.sqlalchemy.org/en/20/dialects/mysql.html)

---

[上一节](../04-web/16-redis.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/18-api-tests.md)

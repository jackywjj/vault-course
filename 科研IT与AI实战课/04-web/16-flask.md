# 16　Flask 路由与 SQLAlchemy 查询

[课程目录](../index.md) / [场景三 查询任务是否完成](../index.md#场景三-查询任务是否完成)　·　课件 P18　·　7 分钟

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

读到 `row = session.get(Task, task_id)` 时，分别追踪三种分支。查到任务就读出 `row.status`。查无记录会返回 404。如果缓存未命中且数据库查询失败，接口返回 503。若缓存仍有有效值，应用会直接返回缓存中的状态。

虚拟环境只负责 Python 依赖。应用连接数据库使用本机的 `private/flask.env`，不要把这个文件放入讲义或发给 AI。

## 用提示词设计 Python 后端

打开 [Flask、SQLAlchemy 与 MySQL 提示词](../prompts/flask.md)，用 4 分钟跟踪一次已登录的查询。`before_request` 检查会话与令牌，控制器读取编号，服务从当前用户取得 `group_id`，仓储按小组和任务编号查表。分别找出能阻止匿名访问和跨组访问的步骤。

试着把请求改为缺少会话的情况，应在执行任务查询前返回 `401`。再检查模板的三个启动脚本，确认只有本机开发开启自动重载。以下排错说明仍针对本课的本机示例。

## 注意事项

- **导入模块失败**　在 `web` 目录执行 `.venv/bin/python -m pip check`，查看已安装的包是否缺少依赖。若启动仍提示找不到模块，核对报错中的包名和 `requirements.txt`，确认安装和启动使用同一个解释器。
- **启动时找不到连接配置**　先在 `web` 目录用 `ls -l private/flask.env` 核对路径、文件属主和读取权限。若文件缺失，回查数据库准备步骤中的凭据生成记录。排查时只记录缺少的变量名，截图和求助消息里不要出现连接串或密码。
- **查询没有返回对象**　读 `app.py` 时沿着 `session.get(Task, task_id)` 往下看，找不到主键会得到 `None`。用 `R99` 对照这条分支，确认程序在读取 `row.status` 之前就返回了 `404`。
- **响应一直来自 MySQL**　在 60 秒内连续查两次 `R07`，再用 `bash db.sh redis PING` 检查连接。若收到 `PONG`，继续核对应用账号读写该键的权限。缓存读写出错时，接口仍能返回数据库里的状态。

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

[上一节](../04-web/15-redis.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/17-api-tests.md)

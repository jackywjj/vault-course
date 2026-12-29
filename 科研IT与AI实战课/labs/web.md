# Web 应用与接口测试

[课程目录](../index.md) / [实验附录](../index.md#实验附录)

[第 11 节](../04-web/11-web-development.md)介绍请求如何到达应用。可先用 Python 运行 `task.py`，查看任务对象的编号和状态。其余程序在完成[数据库准备](database.md)后使用。Flask 在 8000 端口运行，Express 在 3000 端口运行。两个接口共用 `check_http.py`，Express 还需要[锁定清单](dependencies.md)。

## 配套文件

### `web/task.py`

~~~~python
class Task:
    def __init__(self, task_id, status):
        self.task_id = task_id
        self.status = status

    def label(self):
        return f"{self.task_id} {self.status}"


if __name__ == "__main__":
    task = Task("R07", "done")
    print(task.label())
~~~~

### `web/app.py`

~~~~python
import os
from pathlib import Path
from dotenv import load_dotenv
from flask import Flask
from redis import Redis
from redis.exceptions import RedisError
from sqlalchemy import String, create_engine
from sqlalchemy.exc import SQLAlchemyError
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column

load_dotenv(Path(__file__).resolve().parent / 'private' / 'flask.env')
app = Flask(__name__, static_folder=None)
# 让 curl 直接显示中文，并按课件中的字段顺序输出。
app.json.ensure_ascii = False
app.json.sort_keys = False
engine = create_engine(os.environ["MYSQL_URL"], pool_pre_ping=True,
                       connect_args={"connect_timeout": 3, "read_timeout": 5})
cache = Redis.from_url(os.environ["COURSE_REDIS_URL"], decode_responses=True,
                       socket_connect_timeout=1, socket_timeout=1)


class Base(DeclarativeBase):
    pass


class Task(Base):
    __tablename__ = "tasks"
    task_id: Mapped[str] = mapped_column(String(12), primary_key=True)
    status: Mapped[str] = mapped_column(String(12))


@app.errorhandler(SQLAlchemyError)
def database_unavailable(_error):
    return {"error": "暂时无法查询数据库，请检查课堂服务"}, 503


# 从路径中取出任务编号。先查缓存，未命中再查任务表。
@app.get("/tasks/<task_id>")
def task(task_id):
    if len(task_id) > 12 or not task_id.isascii() or not task_id.isalnum():
        return {"error": "任务编号为 1 至 12 个英文字母或数字"}, 400
    key = f"course:task:{task_id}"
    try:
        value = cache.get(key)
    except RedisError:
        value = None
    if value is not None:
        return {"task_id": task_id, "status": value}, 200, {"X-Source": "Redis"}

    with Session(engine) as session:
        row = session.get(Task, task_id)
        if row is None:
            return {"error": "未找到任务"}, 404
        status = row.status

    try:
        cache.set(key, status, ex=60)
    except RedisError:
        pass  # 缓存不可用时仍返回数据库结果
    return {"task_id": task_id, "status": status}, 200, {"X-Source": "MySQL"}
~~~~

### `web/requirements.txt`

~~~~text
Flask>=3.1.3,<3.2
SQLAlchemy>=2.0.45,<2.1
PyMySQL[rsa]>=1.1.2,<2
redis>=6.4,<9
python-dotenv>=1.1,<2
~~~~

### `web/server.mjs`

~~~~javascript
import express from "express";
import { MongoClient } from "mongodb";

const uri = process.env.MONGODB_URI;
if (!uri) throw new Error("请先设置 MONGODB_URI");
const client = new MongoClient(uri, { serverSelectionTimeoutMS: 4000 });
await client.connect();
const tasks = client.db("course_r07").collection("tasks");

const app = express();
// 路由把任务编号交给处理函数，按 _id 查找一份任务文档。
app.get("/tasks/:task_id", async (req, res) => {
  const task_id = req.params.task_id;
  if (!/^[A-Za-z0-9]{1,12}$/.test(task_id)) {
    return res.status(400).json({ error: "任务编号为 1 至 12 个英文字母或数字" });
  }
  const task = await tasks.findOne({ _id: task_id });
  if (!task) return res.status(404).json({ error: "未找到任务" });

  res.set("X-Source", "MongoDB").json({ task_id, status: task.status });
});

app.use((_error, _req, res, _next) => {
  res.status(503).json({ error: "暂时无法查询，请检查课堂服务" });
});

app.listen(3000, "127.0.0.1", () => console.log("http://127.0.0.1:3000/tasks/R07"));
~~~~

### `web/package.json`

~~~~json
{"name":"r07-lab","private":true,"dependencies":{"express":"5.2.1","mongodb":"7.10.1"}}
~~~~

### `web/check_http.py`

~~~~python
"""用标准库从 Debian 虚拟机内部检查本课程的接口。"""
import argparse
import json
from urllib.error import HTTPError, URLError
from urllib.request import build_opener, ProxyHandler

parser = argparse.ArgumentParser()
parser.add_argument("port", type=int, choices=[8000, 3000, 8081])
port = parser.parse_args().port
opener = build_opener(ProxyHandler({}))
expected = {"R07": "done", "R06": "failed", "R99": None}

def check(task_id, value):
    try:
        response = opener.open(f"http://127.0.0.1:{port}/tasks/{task_id}", timeout=10)
    except HTTPError as error:
        response = error
    with response:
        status = response.status
        origin = response.headers.get("X-Source")
        data = json.load(response)
    print(task_id, status, origin or "-", data)
    if value is None:
        if status != 404 or data != {"error": "未找到任务"}:
            raise ValueError("未知任务应由应用返回 404")
    else:
        if status != 200 or data != {"task_id": task_id, "status": value}:
            raise ValueError("HTTP 状态或返回值不符")
        valid = {"MongoDB"} if port == 3000 else {"Redis", "MySQL"}
        if origin not in valid:
            raise ValueError("X-Source 来源不符")
    return origin

try:
    for task_id, value in expected.items():
        check(task_id, value)
    if port != 3000 and check("R07", "done") != "Redis":
        raise ValueError("再次请求未命中缓存，检查 Redis 与 TTL")
except (OSError, URLError, ValueError) as error:
    raise SystemExit(f"检查未通过，端口 {port}，原因 {error}") from None
print(f"端口 {port} 检查通过，已核对完成、失败和查无记录三种结果。")
~~~~

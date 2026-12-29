# MongoDB 初始化

[课程目录](../index.md) / [实验附录](../index.md#实验附录)

在隔离的实验室教学机上以 `worker` 操作。先完成[环境检查](database.md)，确认没有已有实例或同名数据。每一步成功后再继续。

**MongoDB 9.0 · 添加官方源 · 确认候选版本为 9.0.x**

```bash
cd /workdisk/debian13-lab/web
bash ../quick/repo.sh mongodb
```

**安装并启用认证**

```bash
sudo apt install mongodb-org
sudo systemctl daemon-reload
sudo systemctl stop mongod
sudo cp -an /etc/mongod.conf /etc/mongod.conf.before-r07
sudo install -m 0644 config/mongod.conf /etc/mongod.conf
sudo systemctl enable --now mongod
systemctl is-active mongod
```

**Bash · 进入 admin 库**

```bash
mongosh --norc --host 127.0.0.1 --port 27017 admin
```

**mongosh · 创建首个管理员，按提示设密码**

```javascript
db.createUser({
  user: "r07admin", pwd: passwordPrompt(),
  roles: [{role: "userAdminAnyDatabase", db: "admin"}]
})
```

成功后输入 `exit`，返回 Bash。

**Bash · 重新认证**

```bash
mongosh --norc --host 127.0.0.1 --port 27017 course_r07 \
  -u r07admin --authenticationDatabase admin -p
```

**mongosh · 授予导入权限**

```javascript
db.getSiblingDB("admin").grantRolesToUser("r07admin", [
  {role: "readWrite", db: "course_r07"}
])
db.getName()
db.tasks.countDocuments({})
```

显示 `course_r07` 和 `0` 后再导入。

**mongosh · 逐行执行**

```javascript
load("seed.js")
db.tasks.countDocuments({})
db.tasks.findOne({ _id: "R07" })
load("mongo-reader.js")
db.getUser("r07_reader").roles
```

> 看到 `2` 和 `read`。输入 `exit` 回到 Bash。

**Bash · 验证只读查询**

```bash
bash db.sh mongo
```

返回两份任务文档的计数和 R07 的状态。继续[配置 Redis](redis.md)或返回[第 15 节](../04-web/15-mongodb.md)。

## 配套文件

### `web/config/mongodb.sources`

~~~~text
Types: deb
URIs: https://repo.mongodb.org/apt/debian
Suites: trixie/mongodb-org/9.0
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/r07-mongodb.asc
~~~~

### `web/config/mongod.conf`

~~~~text
# /etc/mongod.conf — single, local teaching instance only
storage:
  dbPath: /var/lib/mongodb
systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
  logAppend: true
net:
  port: 27017
  bindIp: 127.0.0.1
processManagement:
  timeZoneInfo: /usr/share/zoneinfo
security:
  authorization: enabled
~~~~

### `web/seed.js`

~~~~javascript
// 只在专用的空白教学库中执行一次。
if (db.getName() !== "course_r07" || db.tasks.countDocuments({}) !== 0) {
  throw new Error("请先切换到 course_r07，并确认 tasks 集合为空");
}

db.tasks.insertMany([
  { _id: "R06", status: "failed", events: [{ seq: 1, stage: "start" }, { seq: 2, stage: "error" }] },
  { _id: "R07", status: "done", events: [{ seq: 1, stage: "start" }, { seq: 2, stage: "finish" }] }
]);
~~~~

### `web/mongo-reader.js`

~~~~javascript
// 在 web 目录下，使用已认证的课堂管理员在 course_r07 中执行一次。
{
  const uri = require("fs").readFileSync("private/express.env", "utf8").trim();
  const match = uri.match(/^MONGODB_URI=mongodb:\/\/r07_reader:([a-f0-9]{48})@127\.0\.0\.1:27017\/course_r07\?authSource=course_r07&directConnection=true$/);
  if (!match || db.getName() !== "course_r07" || db.tasks.countDocuments({}) !== 2) {
    throw new Error("请检查本版凭据、当前库名与两份模拟任务文档。");
  }
  db.createUser({
    user: "r07_reader",
    pwd: match[1],
    roles: [{ role: "read", db: "course_r07" }]
  });
}
~~~~

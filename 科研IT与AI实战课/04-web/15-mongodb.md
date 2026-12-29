# 15　MongoDB 的文档与嵌套查询

[课程目录](../index.md) / [Web 应用与数据库](../index.md#web-应用与数据库)　·　课件 P15　·　3 分钟

MongoDB 的一份任务文档可以直接包含事件数组。读取任务时按 `_id` 查询，随后检查数组中每项的序号和阶段。

## 按编号取出文档

在已连接 `course_r07` 的 mongosh 里，使用投影只取需要的字段。

```javascript
db.tasks.findOne({ _id: "R07" }, { status: 1, events: 1 })
```

文档编号唯一，并不能保证数组里的序号也唯一。读取结果时要检查序号是否重复、开始和结束事件是否齐全。

## 使用只读账号

在实验室机以 `worker` 执行以下命令。把输出与上一节的两行关联结果对照，指出哪些字段描述任务本身，哪些字段描述事件。

```bash
cd /workdisk/debian13-lab/web
bash db.sh mongo
```

[查看 MongoDB 初始化和只读账号配置](../labs/mongodb.md)

## 课堂自查

在 tasks 集合按 _id 查询 R07，展开 events 数组，和 MySQL 查询结果逐项对照。

**核对结果**　R07 的状态为 done，事件序号 1、2 分别对应 start、finish。

## AI 提示词

> 用 MongoDB 查询 _id 为 R07 的任务，列出 status 与 events，并说明怎样检查数组中的事件顺序。

## 参考资料

- [MongoDB 文档](https://www.mongodb.com/docs/manual/core/document/)
- [嵌套数据](https://www.mongodb.com/docs/manual/data-modeling/embedding/)
- [MongoDB，数据库与集合](https://www.mongodb.com/docs/manual/core/databases-and-collections/)

---

[上一节](../04-web/14-mysql.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/16-redis.md)

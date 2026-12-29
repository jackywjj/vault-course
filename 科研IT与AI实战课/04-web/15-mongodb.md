# 15　MongoDB 的文档与嵌套查询

[课程目录](../index.md) / [场景三 查询任务是否完成](../index.md#场景三-查询任务是否完成)　·　课件 P17　·　3 分钟

MongoDB 的一份任务文档可以直接包含事件数组。读取任务时按 `_id` 查询，随后检查数组中每项的序号和阶段。

## 按编号取出文档

下面的示例适用于已登录 `course_r07` 的 `mongosh` 会话。投影指定要返回的字段，`_id` 默认保留。如果已按附录退出会话，可直接运行下方的只读命令，查看完整文档并核对相同字段。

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

## 注意事项

- **能连接却查不到任务**　在 `mongosh` 中执行 `db.getName()`，确认当前库为 `course_r07`。再运行 `db.tasks.countDocuments({})`，本课应有两份文档。若结果为零，核对集合名称和导入记录。
- **按编号查询返回空值**　看一眼 `seed.js`，示例中的 `_id` 存的是字符串。查询时写成 `db.tasks.findOne({ _id: "R07" })`，保留大写字母和前导零。用 `R7` 或 `r07` 都会得到 `null`。
- **结果里缺少事件**　投影决定查询结果显示哪些字段。检查本节查询是否保留 `events`，再用 `bash db.sh mongo` 查看完整的 `R07` 文档。若完整文档有两项事件，补回投影中的事件字段后重新查询。
- **文档唯一，事件却重复**　同一个 `_id` 对应一份文档，数组里的序号仍可能重复。逐项核对 `events` 中的 `seq` 和 `stage`，确认 `R07` 只有一次 `1 start` 和一次 `2 finish`，并按此顺序出现。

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

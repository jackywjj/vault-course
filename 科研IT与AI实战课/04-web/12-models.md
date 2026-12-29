# 12　数据模型与存储结构

[课程目录](../index.md) / [场景三 查询任务是否完成](../index.md#场景三-查询任务是否完成)　·　课件 P14　·　3 分钟

同一条任务记录可以存成关系表中的一行，也可以存成集合中的一份文档。设计时先列出常用查询，再决定相关记录要拆开还是放在一起。

| 需要表示的内容 | MySQL | MongoDB |
| --- | --- | --- |
| 任务集合 | `tasks` 表 | `tasks` 集合 |
| 唯一编号 | 主键 `task_id` | 字段 `_id` |
| 当前状态 | `status` 列 | `status` 字段 |
| 事件历史 | 在 `events` 表按编号关联 | 在任务文档中嵌入 `events` 数组 |

## 选择存储结构

需要单独检索事件、限制序号重复时，重点看关联键和约束。经常整份读取、事件数量可控时，可以考虑内嵌数组。两种结构都需要明确事件顺序，以及更新状态时如何保持记录一致。

接下来的查询练习假定教学机已准备好数据库。首次配置先读[数据库环境](../labs/database.md)，按顺序完成各项安装。已配置的教学机可直接使用只读查询。

## 注意事项

- **跨库查不到同一任务**　用 `R07` 做一次对照，分别查看 MySQL 的 `task_id` 和 MongoDB 的 `_id`。核对字母大小写及前导零，若一端写成 `R7`，先回到各自的初始化文件确认实际导入的编号。
- **任务数算多了**　关联查询会为每条事件返回一行，两个任务各有两条事件，结果就有四行。直接统计 `tasks` 表应得到 2。若从本例完整的关联结果统计任务数，先按 `task_id` 去重，再核对数量。
- **事件顺序混乱**　先按 `task_id` 分开两项任务，分别检查每项任务内部的 `seq`。`R07` 应先出现序号 1 的 `start`，再出现序号 2 的 `finish`。同一任务下若有两个序号 1，需回查原始事件。
- **两处状态不一致**　查看两个库各自的导入时间，再查看 `init.sql` 和 `seed.js` 中 `R07` 的状态。两份数据分别初始化，修改一处不会自动同步到另一处。若文件里都是 `done`，继续核查导入后哪一处被改过。

## 课堂自查

对照 R07 的两种表示，找到任务编号与状态，并指出它们在 Task 对象中的对应属性。

**核对结果**　MySQL 的 task_id 与 MongoDB 的 _id 都是 R07，两处 status 均为 done。

## AI 提示词

> 把 Task 类、R07 实例和 status 属性分别对应到 MySQL 的表、行、列与 MongoDB 的集合、文档、字段。

## 参考资料

- [Python 官方教程，类、对象和方法](https://docs.python.org/zh-cn/3/tutorial/classes.html)
- [SQLAlchemy ORM 入门](https://docs.sqlalchemy.org/en/20/orm/quickstart.html)
- [MongoDB，数据库与集合](https://www.mongodb.com/docs/manual/core/databases-and-collections/)
- [MongoDB 文档](https://www.mongodb.com/docs/manual/core/document/)
- [嵌套数据](https://www.mongodb.com/docs/manual/data-modeling/embedding/)

---

[上一节](../04-web/11-web-development.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/13-mysql.md)

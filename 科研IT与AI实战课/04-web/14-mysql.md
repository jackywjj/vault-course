# 14　MySQL 的表关联与约束

[课程目录](../index.md) / [Web 应用与数据库](../index.md#web-应用与数据库)　·　课件 P27–P28　·　3 分钟

一项任务可以产生多条事件。任务表用 `task_id` 唯一标识任务，事件表用 `(task_id, seq)` 区分同一任务的不同步骤。外键约束要求事件关联到已有任务。

## 从关联结果读出顺序

```sql
SELECT t.task_id, t.status, e.seq, e.stage
FROM tasks AS t
JOIN events AS e ON e.task_id = t.task_id
WHERE t.task_id = 'R07'
ORDER BY e.seq;
```

`JOIN` 决定哪些记录能配对，`ORDER BY` 决定显示顺序。检查没有事件的任务时，改用 `LEFT JOIN` 保留任务表的所有记录，再检查事件侧的空值。

## 在教学机验证

实验室机使用 `worker` 和预先配置的只读账号。进入 Web 目录后执行[查询脚本](../labs/mysql.md)。

```bash
cd /workdisk/debian13-lab/web
bash db.sh mysql < query.sql
```

## 注意事项

- **关联后少了任务**　检查任务是否有对应事件。需要保留全部任务时用 LEFT JOIN。
- **一条任务出现多行**　先看每行的事件序号，避免把不同阶段当成重复记录。
- **插入事件时报外键错误**　确认任务表里已有对应编号，再核对两边的编号写法。
- **结果顺序每次不同**　显式指定 ORDER BY。查询多项任务时先按任务编号排序。

## 课堂自查

按 task_id 关联 tasks 与 events，筛选 R07，按 seq 排序。

**核对结果**　R07 的状态为 done，事件依次为 1 start、2 finish。

## AI 提示词

> 用 tasks(task_id,status) 和 events(task_id,seq,stage) 写关联查询，按序列出 R07 的事件，并解释联合主键的作用。

## 参考资料

- [MySQL 表和约束](https://dev.mysql.com/doc/refman/8.4/en/create-table.html)
- [视图](https://dev.mysql.com/doc/refman/8.4/en/create-view.html)
- [SQLAlchemy ORM 入门](https://docs.sqlalchemy.org/en/20/orm/quickstart.html)

---

[上一节](../04-web/13-models.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/15-mongodb.md)

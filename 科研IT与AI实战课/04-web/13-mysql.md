# 13　MySQL 的表关联与约束

[课程目录](../index.md) / [场景三 查询任务是否完成](../index.md#场景三-查询任务是否完成)　·　课件 P15　·　3 分钟

一项任务可以产生多条事件。任务表用 `task_id` 唯一标识任务，事件表用 `(task_id, seq)` 区分同一任务的不同步骤。外键约束要求事件关联到已有任务。

## 从关联结果读出顺序

```sql
SELECT t.task_id, t.status, e.seq, e.stage
FROM tasks AS t
JOIN events AS e ON e.task_id = t.task_id
WHERE t.task_id = 'R07'
ORDER BY e.seq;
```

`JOIN` 决定哪些记录能配对，`ORDER BY` 决定显示顺序。检查没有事件的任务时，先去掉 `WHERE t.task_id = 'R07'`，再用 `LEFT JOIN` 保留任务表的所有记录，检查事件侧的空值。

## 在教学机验证

实验室机使用 `worker` 和预先配置的只读账号。进入 Web 目录后执行[查询脚本](../labs/mysql.md)。

```bash
cd /workdisk/debian13-lab/web
bash db.sh mysql < query.sql
```

## 注意事项

- **关联后少了任务**　普通 `JOIN` 只返回两表都能匹配的记录。以 `tasks` 为左表，用 `LEFT JOIN` 按编号关联 `events`，先去掉限制编号的条件。若某行的 `e.seq` 为空，该任务还没有匹配的事件。
- **一条任务出现多行**　运行 `bash db.sh mysql < query.sql`，先看两行的 `task_id`，再看 `seq` 和 `stage`。`R07` 对应的 `1 start` 与 `2 finish` 是同一任务的两个阶段。
- **插入事件时报外键错误**　按报错中的任务编号去 `tasks` 表查找对应行，逐字核对 `R07` 的大小写和前导零。若任务表中没有这条记录，检查 `init.sql` 的执行顺序，确认任务写入成功后才开始写入事件。
- **结果顺序每次不同**　在 `query.sql` 末尾检查 `ORDER BY e.seq`，确认 `R07` 的开始事件排在结束事件前。一次查多个任务时，改用 `ORDER BY t.task_id, e.seq`，让同一任务的事件排在一起。

## 课堂自查

按 task_id 关联 tasks 与 events，筛选 R07，按 seq 排序。

**核对结果**　R07 的状态为 done，事件依次为 1 start、2 finish。

## AI 提示词

> 用 tasks(task_id,status) 和 events(task_id,seq,stage) 写关联查询，按序列出 R07 的事件，并解释联合主键的作用。

## 参考资料

- [MySQL 表和约束](https://dev.mysql.com/doc/refman/8.4/en/create-table.html)
- [MySQL 8.4 表关联与 JOIN 语法](https://dev.mysql.com/doc/refman/8.4/en/join.html)
- [MySQL 官方 APT 安装与本机认证](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-apt-repo.html)

---

[上一节](../04-web/12-models.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/14-mongodb.md)

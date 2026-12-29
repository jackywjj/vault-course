# 10　从日志定位磁盘写入故障

[课程目录](../index.md) / [Linux 任务管理](../index.md#linux-任务管理)　·　课件 P10　·　3 分钟

汇总文件已经出现，却只有一行表头。排查时先找到写入失败的那条日志，再核对当时的系统状态。重启后看到的剩余空间，只能说明当前情况。

## 对照故障快照

在实验室机上用 `worker` 查看[模拟记录](../labs/linux.md)。这些命令只读取文件和系统状态。

```bash
cd /workdisk/debian13-lab/linux
cat runs/R06/run.txt runs/R06/snapshot.txt
cat runs/R06/summary.csv runs/R07/summary.csv
df -h runs/R06
df -i runs/R06
free -h
```

| 检查项 | 观察重点 |
| --- | --- |
| `df -h` | 确认输出目录所在文件系统的可用容量。 |
| `df -i` | 容量还有余量时，查看是否已耗尽可用的文件索引节点。 |
| `free -h` | 查看可用内存，和磁盘空间分开判断。 |

快照记录了写入时的 `Errno 28`、磁盘剩余 0 B 和可用内存 6 GiB。先保存日志，与管理员确认可用的输出位置，再用新目录重跑。验收时对照输入行数、输出汇总和结束标记。

## 课堂自查

进入 linux 目录，比较 runs/R06/run.txt 和 runs/R07/run.txt，用 df -h 和 df -i 查看当前文件系统。

**核对结果**　R06 在写入时报告磁盘已满，R07 的日志显示任务完成。

## AI 提示词

> R06 写入时出现 No space left on device。请列出检查磁盘空间和索引节点的只读命令，说明如何验证重跑结果。

## 参考资料

- [文件系统空间检查](https://man7.org/linux/man-pages/man1/df.1.html)

---

[上一节](../03-linux/09-tmux.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/11-objects.md)

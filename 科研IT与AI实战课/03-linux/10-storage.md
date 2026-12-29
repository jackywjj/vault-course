# 10　从日志定位磁盘写入故障

[课程目录](../index.md) / [场景二 在服务器上运行计算](../index.md#场景二-在服务器上运行计算)　·　课件 P11　·　3 分钟

汇总文件已经出现，却只有一行表头。排查时先找到写入失败的那条日志，再核对当时的系统状态。重启后看到的剩余空间，只能说明当前情况。

## 对照故障快照

在实验室机上用 `worker` 查看[模拟记录](../labs/linux.md)。这些命令只读取文件和系统状态。

```bash
cd /workdisk/debian13-lab/linux
cat runs/R06/run.txt runs/R06/snapshot.txt
cat runs/R06/summary.csv
cat runs/R07/run.txt
cat runs/R07/summary.csv
df -h runs/R06
df -i runs/R06
free -h
```

| 检查项 | 观察重点 |
| --- | --- |
| `df -h` | 确认输出目录所在文件系统的可用容量。 |
| `df -i` | 容量还有余量时，查看是否已耗尽可用的文件索引节点。 |
| `free -h` | 查看可用内存，和磁盘空间分开判断。 |

R06 的 `run.txt` 报告写入错误 `Errno 28`。同一时刻的 `snapshot.txt` 记录了磁盘剩余 0 B、可用内存 6 GiB。对照 R07 的日志和汇总表，确认完成标记与输入行数吻合。课堂直接使用这些已有记录，无需重跑任务。

## 注意事项

- **汇总文件只有表头**　在 `linux` 目录查看 `runs/R06/run.txt`，找到写入失败时的 `Errno 28`。再对照两份 `summary.csv`，跳过表头后数数据行。R06 没有数据行，R07 有两行，计数合计为 2。
- **查错了磁盘**　从日志里找到实际输出路径，进入课堂的 `linux` 目录后执行 `df -h runs/R06`。核对挂载点和可用容量，若当前已有余量，再看故障快照中写入当时的剩余空间。
- **磁盘有空间却建不了文件**　在同一目录运行 `df -i runs/R06`，查看 `IFree` 列。若为 0，文件系统没有可用的索引节点来创建新文件。若仍有余量，请结合实际报错核对目录写入权限和账号配额。
- **重跑可能覆盖现场**　先保留原任务的日志、故障快照和未写完的汇总表，记下输入文件与任务编号。与管理员确认新目录可写且空间充足，重跑后核对新日志的结束标记和汇总计数，再与原任务比较。

## 课堂自查

进入 linux 目录，对比 R06 与 R07 的 run.txt 和 summary.csv，查看 R06 的 snapshot.txt，再用 df -h 和 df -i 检查当前文件系统。

**核对结果**　R06 在写入时报告磁盘已满，R07 的日志显示任务完成。

## AI 提示词

> R06 写入时出现 No space left on device。请列出检查磁盘空间和索引节点的只读命令，说明如何验证重跑结果。

## 参考资料

- [文件系统空间检查](https://man7.org/linux/man-pages/man1/df.1.html)
- [可用内存与 free 命令](https://manpages.debian.org/trixie/procps/free.1.en.html)

---

[上一节](../03-linux/09-tmux.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/11-web-development.md)

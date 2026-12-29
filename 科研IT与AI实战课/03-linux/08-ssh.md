# 08　SSH 登录与文件查看

[课程目录](../index.md) / [Linux 任务管理](../index.md#linux-任务管理)　·　课件 P15–P16　·　3 分钟

连接服务器后，先确认主机、账号和当前目录，再查看文件。这样能避免把另一台机器上的旧结果当成今天的输出。

## 登录实验室机

在个人电脑上把示例地址换成获准访问的服务器地址。首次连接前，通过管理员提供的可信渠道核对主机指纹。

```bash
ssh worker@10.30.0.17
```

## 找到任务记录

以 `worker` 登录后，查看[任务清单和日志](../labs/linux.md)。若没有教学机，也可以[在本机提取材料](../labs/prepare.md)，直接查看同名文件。

```bash
whoami
pwd
cd /workdisk/debian13-lab
ls -lh data linux/runs/R07
head -n 3 data/tasks.csv
tail -n 3 linux/runs/R07/run.txt
cat linux/runs/R07/summary.csv
```

`head` 用来确认表头和字段顺序，`tail` 用来找最后一条状态。随后打开输出文件，核对任务编号、处理行数和结果。只看到文件名还不足以确认写入完成。

## 注意事项

- **连接超时**　先确认当前网络能到达实验室内网，再核对主机地址。
- **主机指纹变化**　暂停登录，通过可信渠道向管理员核实新指纹。
- **登录成功却找不到文件**　用 whoami 和 pwd 核对账号、目录，再检查文件路径。
- **日志看起来像旧结果**　对照任务编号和最后的完成标记，再查看对应的汇总表。

## 课堂自查

用 worker 登录实验室，在 /workdisk/debian13-lab 查看 data/tasks.csv 和 linux/runs/R07/run.txt。

**核对结果**　任务表中 R07 的状态为 done，日志也显示 R07 已完成。

## AI 提示词

> 在 /workdisk/debian13-lab 只读查看 data/tasks.csv 的权限和前 3 行、linux/runs/R07/run.txt 的末 3 行。给出命令和核对项。

## 参考资料

- [Linux 进程查看](https://man7.org/linux/man-pages/man1/ps.1.html)
- [Debian 13（trixie）发行说明](https://www.debian.org/releases/trixie/)

---

[上一节](../02-network/07-verification.md)　·　[返回目录](../index.md)　·　[下一节](../03-linux/09-tmux.md)

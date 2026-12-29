# 09　用 tmux 保留远程会话

[课程目录](../index.md) / [场景二 在服务器上运行计算](../index.md#场景二-在服务器上运行计算)　·　课件 P10　·　3 分钟

SSH 连接中断后，可以重新登录并接回原来的 tmux 会话。适合需要交互、运行时间较长的终端任务。

## 新建会话

在实验室机用 `worker` 登录，确认没有同名会话，再执行以下命令。

```bash
cd /workdisk/debian13-lab
tmux new -s demo07
```

在新会话里运行 `python3 linux/count.py`。看到计数开始后，按 `Ctrl+B`，松开，再按 `d`。这会让终端离开会话，计数程序仍在运行。

## 检查并接回

```bash
tmux ls
ps -u "$USER" -o pid,etime,%cpu,%mem,comm
tmux attach -t demo07
```

计数结束后输入 `exit` 关闭该会话。`tmux ls` 能说明会话是否还在，计算是否成功需要看程序退出状态和输出。机器重启或调度系统终止作业后，tmux 无法恢复进程。

[计数脚本与任务日志](../labs/linux.md)

## 注意事项

- **提示会话重名**　用 `tmux ls` 查看 `demo07` 的创建时间和连接状态。若显示已有终端连接，先确认是否有人正在操作。确认是自己的课堂会话后，用 `tmux attach -t demo07` 接回。
- **想暂时离开**　先按 `Ctrl+B`，松开两个键后再按 `d`。回到原终端后执行 `tmux ls`，列表中应仍有 `demo07`。请等计数完成再输入 `exit`，关闭最后一个窗口会结束会话。
- **重新登录后找不到会话**　用 `hostname` 和 `whoami` 检查是否回到原来的实验室机和账号，再执行 `tmux ls`。若列表仍为空，用 `uptime` 核对服务器运行时长，重启前的会话需要重新创建。
- **会话还在，任务却停了**　接回后先读最后几行，`status=done` 表示完成，`status=interrupted` 表示被中断。若两者都没有，用本节的 `ps` 命令核对启动时打印的进程编号，确认程序是否仍在运行。

## 课堂自查

在 demo07 会话运行 python3 linux/count.py，按 Ctrl+B 后松开再按 d，查看进程并接回会话。

**核对结果**　计数继续至 60，出现 demo07 status=done 后输入 exit 结束会话。

## AI 提示词

> 用 tmux 创建 demo07，运行 python3 linux/count.py。分别列出离开、查进程、接回和验收步骤，区分快捷键与命令。

## 参考资料

- [tmux 手册](https://man.openbsd.org/tmux.1)
- [Linux 进程查看](https://man7.org/linux/man-pages/man1/ps.1.html)
- [frp 官方指南，使用 systemd](https://gofrp.org/zh-cn/docs/setup/systemd/)

---

[上一节](../03-linux/08-ssh.md)　·　[返回目录](../index.md)　·　[下一节](../03-linux/10-storage.md)

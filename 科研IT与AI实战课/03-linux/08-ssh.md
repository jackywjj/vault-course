# 08　SSH 登录与文件查看

[课程目录](../index.md) / [场景二 在服务器上运行计算](../index.md#场景二-在服务器上运行计算)　·　课件 P09　·　3 分钟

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

- **连接超时**　先核对 SSH 命令里的地址，`10.30.0.17` 是示例内网地址。校外登录时，向管理员确认获准的接入方式及目标网段是否经过校园 VPN。进度页能打开也要单独确认 SSH 的访问权限。
- **主机指纹变化**　遇到主机身份变化警告时先暂停登录，记下目标地址和提示的新指纹。通过已知的管理员联系方式核实服务器是否重装或更换密钥，逐项比对指纹，确认一致后再按管理要求更新记录。
- **登录成功却找不到文件**　用 `whoami` 确认账号为 `worker`，再用 `pwd` 查看当前目录。进入 `/workdisk/debian13-lab` 后运行 `ls -lh data linux/runs/R07`，核对文件名和大小写。
- **日志看起来像旧结果**　在课堂目录中查看 `linux/runs/R07/run.txt` 的最后三行，确认结束标记包含 `R07`、`rows=2` 和 `status=done`。再读同目录的 `summary.csv`，核对两类计数合计为 2。

## 课堂自查

用 worker 登录实验室，在 /workdisk/debian13-lab 查看 data/tasks.csv 和 linux/runs/R07/run.txt。

**核对结果**　任务表中 R07 的状态为 done，日志也显示 R07 已完成。

## AI 提示词

> 在 /workdisk/debian13-lab 只读查看 data/tasks.csv 的权限和前 3 行、linux/runs/R07/run.txt 的末 3 行。给出命令和核对项。

## 参考资料

- [Debian 13 SSH 客户端手册](https://manpages.debian.org/trixie/openssh-client/ssh.1.en.html)
- [Debian 13（trixie）发行说明](https://www.debian.org/releases/trixie/)

---

[上一节](../02-network/07-verification.md)　·　[返回目录](../index.md)　·　[下一节](../03-linux/09-tmux.md)

# 06　用 systemd 管理服务

[课程目录](../index.md) / [网络与远程访问](../index.md#网络与远程访问)　·　课件 P11–P12　·　5 分钟

先启动公网机上的 `frps`，让实验室机上的 `frpc` 有可连接的服务端。两台机器都用 `worker` 操作。[课堂配置](../labs/network.md)中的服务文件指定 `User=frp`，每次启动前校验配置，服务异常退出后自动重试。

`daemon-reload` 让 systemd 重新读取服务文件。`enable --now` 同时设置开机自启并立即启动服务。

## 公网机 · 先启动 frps

```bash
cd /workdisk/debian13-lab
cat frp/frps.service
sudo install -m 0644 frp/frps.service /etc/systemd/system/frps.service &&
sudo -u frp /usr/local/bin/frps verify -c /etc/frp/frps.toml &&
sudo systemctl daemon-reload &&
sudo systemctl enable --now frps.service
systemctl is-enabled frps.service
systemctl is-active frps.service
```

## 实验室机 · 再启动 frpc

```bash
cd /workdisk/debian13-lab
cat frp/frpc.service
sudo install -m 0644 frp/frpc.service /etc/systemd/system/frpc.service &&
sudo -u frp /usr/local/bin/frpc verify -c /etc/frp/frpc.toml &&
sudo systemctl daemon-reload &&
sudo systemctl enable --now frpc.service
systemctl is-enabled frpc.service
systemctl is-active frpc.service
```

`is-enabled` 显示 `enabled` 表示开机自启，`is-active` 显示 `active` 表示当前正在运行。即使两项都通过，仍需从校外验证代理。临时进度页由单独的 Python 进程提供，重启后需要手动重新运行。

## 注意事项

- **改了服务文件却没生效**　运行 systemctl daemon-reload，再重启对应的课堂服务。
- **手动能启动，托管后失败**　核对服务账户能否读取配置，检查可执行文件路径。
- **显示 active 仍无法访问**　查看 frpc 日志，确认代理注册成功且没有反复重连。
- **重启后进度页消失**　两端服务可以自启，临时 Python 进度页需单独启动。

## 课堂自查

在各自机器安装服务文件并重读配置，先启动公网 frps，再启动实验室 frpc，均使用 enable --now。

**核对结果**　两端 is-enabled 均返回 enabled，is-active 均返回 active，下一步检查实际访问。

## AI 提示词

> 分别列出 Debian 13 上 frps 和 frpc 的 systemd 命令，覆盖启动、自启、状态检查和日志查看。

## 参考资料

- [Debian 13 systemctl](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html)

---

[上一节](../02-network/05-frpc.md)　·　[返回目录](../index.md)　·　[下一节](../02-network/07-verification.md)

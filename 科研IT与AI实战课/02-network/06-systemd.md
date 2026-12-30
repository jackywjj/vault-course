# 06　用 systemd 管理服务

[课程目录](../index.md) / [场景一 从校外查看实验室进度](../index.md#场景一-从校外查看实验室进度)　·　课件 P06　·　5 分钟

关闭 SSH 窗口后，校外仍要能查看 R07 的进度。把两个 FRP 进程分别交给各自主机的 systemd 管理。先启动公网机上的 `frps`，再启动实验室机上的 `frpc`。两台机器都用 `worker` 登录，服务由专用账户 `frp` 运行。提供进度页的临时 Python 进程仍需单独保持运行。

## 两端为什么使用不同的策略

对照[两份完整的服务配置](../labs/network.md#配套文件)，重点看网络依赖和进程退出后的处理。

| 配置 | 公网机 · frps 服务端 | 实验室机 · frpc 客户端 |
| --- | --- | --- |
| 启动顺序 | `After=network.target syslog.target`。服务端在本机监听，`network.target` 不保证网卡已取得地址。 | `Wants` 和 `After` 都指定 `network-online.target`。开机时等待本机网络管理服务判定网络就绪，仍需验证公网机是否可达。 |
| 重启条件 | `Restart=always`，进程自行正常退出或异常退出都会重启。 | `Restart=on-failure`，进程因错误退出或超时等故障才会重启，正常退出后保持停止。 |
| 重启间隔 | `RestartSec=5`，默认单位为秒。 | `RestartSec=5s`，同样等待 5 秒。 |

管理员执行 `systemctl stop` 时，两种策略都不会自动拉起服务。若只是网络中断，`frpc` 进程可能仍在运行并自行重连，此时 5 秒的进程重启间隔并不决定重连频率。

## 首次安装或手工编辑

两种方式选一种。首次安装按下方代码块执行。`install` 会写入同名文件，已有服务时先用 `systemctl cat frps.service` 或 `systemctl cat frpc.service` 核对用途，保留原配置副本。

若用 Vim 手工填写，按下表在对应主机打开文件，粘贴附录中完整的服务配置，保存退出。跳过下方的 `install` 行，从 `sudo -u frp` 校验命令继续。

| 执行位置 | 编辑命令 |
| --- | --- |
| 公网机 | `sudo vim /etc/systemd/system/frps.service` |
| 实验室机 | `sudo vim /etc/systemd/system/frpc.service` |

`daemon-reload` 让 systemd 重读服务文件。`enable --now` 设置开机自启并启动服务。若服务已经在运行，按下方“改了服务文件却没生效”处理。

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
systemctl show frps.service -p User -p Restart -p RestartUSec
```

预期显示 `enabled` 和 `active`。核对 `User=frp`、`Restart=always`、`RestartUSec=5s` 后，再到实验室机操作。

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
systemctl show frpc.service -p User -p Restart -p RestartUSec
```

预期同样显示 `enabled` 和 `active`，但应看到 `Restart=on-failure`。核对 `User=frp` 和 `RestartUSec=5s`，再按[第 07 节](07-verification.md)查注册日志、监听端口和校外响应。

## 注意事项

- **改了服务文件却没生效**　重读服务文件不会替换正在运行的进程。先校验配置并确认允许短暂中断。公网机执行 `sudo systemctl daemon-reload && sudo systemctl restart frps.service`，实验室机用 `frpc.service` 替换服务名。只重启改动的一端，再用本节的 `systemctl show` 和下一节的日志命令复查。
- **手动能启动，托管后失败**　查看服务文件中的 `User` 和 `ExecStart`，确认程序路径指向已安装的可执行文件。用本节的 `sudo -u frp` 校验命令复查，遇到权限错误时，核对配置文件属组和上级目录的访问权限。
- **显示 `active` 仍无法访问**　`active` 只说明进程运行中。课堂配置允许 `frpc` 在首次登录失败后继续尝试。查看客户端日志中 `r07-status` 的注册结果，确认没有反复重连，再检查公网机是否已监听 8088。
- **重启后进度页消失**　用 `systemctl is-enabled` 和 `systemctl is-active` 分别检查两端服务。临时 Python 进度页由终端启动，机器重启后请按[第 05 节](05-frpc.md)重新运行，先从实验室本机核对进度文字。

## 课堂自查

在各自机器安装服务文件并重读配置，先启动公网 frps，再启动实验室 frpc，均使用 enable --now。

**核对结果**　两端 is-enabled 均返回 enabled，is-active 均返回 active，下一步检查实际访问。

## AI 提示词

> 分别列出 Debian 13 上 frps 和 frpc 的 systemd 命令，覆盖启动、自启、状态检查和日志查看。

## 参考资料

- [Debian 13 systemctl](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html)
- [frp 官方指南，使用 systemd](https://gofrp.org/zh-cn/docs/setup/systemd/)

---

[上一节](../02-network/05-frpc.md)　·　[返回目录](../index.md)　·　[下一节](../02-network/07-verification.md)

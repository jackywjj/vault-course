# 07　验证远程访问

[课程目录](../index.md) / [网络与远程访问](../index.md#网络与远程访问)　·　课件 P07　·　3 分钟

先在实验室确认进度页和代理注册，再到公网机检查监听端口，最后从获准的校外网络发出请求。逐段检查，能缩小超时或内容不符时的排查范围。

## 实验室机 · 查看本机响应和注册日志

```bash
# 实验室机，核对 G07 / R07 和 r07-status 的注册日志
curl -fsS --max-time 5 http://127.0.0.1:8080/
sudo journalctl -u frpc.service -n 20 --no-pager
```

## 公网机 · 查看端口和服务日志

```bash
# 公网机，注册后应同时监听 17007、8088
sudo ss -lntp '( sport = :17007 or sport = :8088 )'
sudo journalctl -u frps.service -n 20 --no-pager
```

如果只有 17007 在监听，先检查 `r07-status` 是否注册成功。若两个端口都在监听但校外超时，对照当前校外出口 IP 核对云安全组和主机防火墙。

## 校外电脑 · 对照响应

```bash
# 获准的校外电脑，换成真实公网 IP
curl -i --connect-timeout 5 --max-time 10 http://203.0.113.10:8088/
```

查看状态码是否为 `200`，正文是否与实验室机一样显示 `G07 / R07`。如安排了重启验证，重启后须先重新运行 P05 的临时进度页，再复查两端服务及校外访问。

## 演示结束

清理两台机器各自的 `~/r07-pair/frp.token` 临时副本，保留 `/etc/frp/` 下的正式文件。一次性演示结束后，在实验室机执行 `sudo systemctl disable --now frpc.service`。到公网机复查 8088 已停止监听，再回到临时进度页终端按 `Ctrl+C`，撤回演示用的临时放行规则。

## 课堂自查

核对 r07-status 注册日志和公网 17007、8088 监听状态，用 curl 请求实际公网 IP 的 8088 端口。

**核对结果**　校外端收到 HTTP 200，正文与实验室本机一致，均为 G07 / R07。

## AI 提示词

> 本机 8080 显示 G07 / R07，frpc 为 active，校外访问 8088 超时。按代理注册、公网监听和来源限制列出只读检查命令。

## 参考资料

- [Debian 13 journalctl](https://manpages.debian.org/trixie/systemd/journalctl.1.en.html)

---

[上一节](../02-network/06-systemd.md)　·　[返回目录](../index.md)　·　[下一节](../03-linux/08-ssh.md)

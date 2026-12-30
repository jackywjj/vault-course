# FRP 服务与端口配置

[课程目录](../index.md) / [实验附录](../index.md#实验附录)

配合[远程访问章节](../02-network/02-frp.md)使用。对照[拓扑图](../assets/frp.png)，公网机只安装服务端，实验室机只安装客户端。先按章节说明准备访问限制和认证材料，再校验配置。

## 两台主机的服务文件

下面两份 `.service` 文件已脱敏，程序和配置路径与[第 04 节](../02-network/04-frps.md)、[第 05 节](../02-network/05-frpc.md)一致。每台机器只安装对应的一份，具体步骤见[第 06 节](../02-network/06-systemd.md)。端口、代理规则和认证文件路径写在各自的 TOML 中，服务文件不写令牌或私钥。

| 主机 | systemd 读取的文件 | 启动的程序 | 读取的配置 |
| --- | --- | --- | --- |
| 公网机 | `/etc/systemd/system/frps.service` | `/usr/local/bin/frps` | `/etc/frp/frps.toml` |
| 实验室机 | `/etc/systemd/system/frpc.service` | `/usr/local/bin/frpc` | `/etc/frp/frpc.toml` |

- **[Unit]**　`Description` 显示在服务状态中。`Wants` 请求一同启动相关单元，`After` 规定启动顺序。服务端保留示例中的 `syslog.target` 排序项，它不会主动启动日志服务。
- **[Service]**　`Type=simple` 让 systemd 跟踪前台进程，启动命令末尾不要加 `&`。课堂版用 `User=frp` 和 `Group=frp` 指定运行身份，`NoNewPrivileges=true` 限制进程通过执行其他程序获得新权限。
- **启动前校验**　`ExecStartPre` 先用 `verify -c` 检查配置，成功后才执行 `ExecStart`。若安装位置不同，两行中的程序路径和配置路径都要同步调整，并确认 `frp` 能执行程序、读取配置。
- **[Install]**　`WantedBy=multi-user.target` 指定启用服务时关联的启动目标。仅保存文件不会设置开机自启，还需执行第 06 节的 `systemctl enable --now`。

参考资料（2026-12-30 核对）　[服务类型与重启策略](https://manpages.debian.org/trixie/systemd/systemd.service.5.en.html) · [单元依赖与启动顺序](https://manpages.debian.org/trixie/systemd/systemd.unit.5.en.html) · [网络启动说明](https://systemd.io/NETWORK_ONLINE/)

## 配套文件

### `frp/frps.service`

~~~~ini
# 公网机 /etc/systemd/system/frps.service
[Unit]
Description=frp server
After=network.target syslog.target
Wants=network.target

[Service]
Type=simple
User=frp
Group=frp
ExecStartPre=/usr/local/bin/frps verify -c /etc/frp/frps.toml
ExecStart=/usr/local/bin/frps -c /etc/frp/frps.toml
Restart=always
RestartSec=5
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
~~~~

### `frp/frpc.service`

~~~~ini
# 实验室机 /etc/systemd/system/frpc.service
[Unit]
Description=frp client
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=frp
Group=frp
ExecStartPre=/usr/local/bin/frpc verify -c /etc/frp/frpc.toml
ExecStart=/usr/local/bin/frpc -c /etc/frp/frpc.toml
Restart=on-failure
RestartSec=5s
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
~~~~

### `frp/status-g07/index.md`

~~~~markdown
G07 / R07
~~~~

### `frp/fetch.sh`

~~~~bash
#!/bin/bash
# 下载官方发行包，校验通过后解压。全程使用普通用户。
set -eu
case "${1:-}" in
  frps|frpc) ;;
  *) echo '用法 bash frp/fetch.sh frps 或 bash frp/fetch.sh frpc' >&2; exit 1 ;;
esac
dest=/workdisk/frp-0.72.1
mkdir -p "$dest"
cd "$dest"
arch=$(dpkg --print-architecture)
case "$arch" in
  amd64) digest=2cd1ea94ad059d457d52a74a5346fa7807ed196187405e834f5547df20ee4394 ;;
  arm64) digest=3e871c34999cc25a20078fe3ccd3e58c6bdd339abe7a07320c5431cb08f0ce2d ;;
  *) echo '课程包仅支持 amd64 或 arm64' >&2; exit 1 ;;
esac
pkg="frp_0.72.1_linux_$arch.tar.gz"
if [ ! -f "$pkg" ]; then
  curl -fL --proto '=https' --remove-on-error -o "$pkg" \
    "https://github.com/fatedier/frp/releases/download/v0.72.1/$pkg"
fi
printf '%s  %s\n' "$digest" "$pkg" | sha256sum -c -
mkdir -p bin
tar -xzf "$pkg" -C bin --strip-components=1 "frp_0.72.1_linux_$arch/$1"
test -x "bin/$1"
ls -l "bin/$1"
~~~~

### `frp/frps.toml`

~~~~toml
bindAddr = "0.0.0.0"
bindPort = 17007
proxyBindAddr = "0.0.0.0"
allowPorts = [{ single = 8088 }]

auth.method = "token"
auth.tokenSource.type = "file"
auth.tokenSource.file.path = "/etc/frp/frp.token"

transport.tls.force = true
transport.tls.certFile = "/etc/frp/frps.crt"
transport.tls.keyFile = "/etc/frp/frps.key"
~~~~

### `frp/frpc.toml`

~~~~toml
serverAddr = "203.0.113.10"
serverPort = 17007
loginFailExit = false

auth.method = "token"
auth.tokenSource.type = "file"
auth.tokenSource.file.path = "/etc/frp/frp.token"

transport.tls.enable = true
transport.tls.trustedCaFile = "/etc/frp/frps.crt"
transport.tls.serverName = "frps-r07"

[[proxies]]
name = "r07-status"
type = "tcp"
localIP = "127.0.0.1"
localPort = 8080
remotePort = 8088
~~~~

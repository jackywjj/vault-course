# FRP 服务与端口配置

[课程目录](../index.md) / [实验附录](../index.md#实验附录)

配合[远程访问章节](../02-network/02-frp.md)使用。对照[拓扑图](../assets/frp.png)，公网机只安装服务端，实验室机只安装客户端。先按章节说明准备访问限制和认证材料，再校验配置。

## 配套文件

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

### `frp/frps.service`

~~~~ini
[Unit]
Description=frp server for the G07 lab
Wants=network-online.target
After=network-online.target

[Service]
Type=exec
User=frp
Group=frp
ExecStartPre=/usr/local/bin/frps verify -c /etc/frp/frps.toml
ExecStart=/usr/local/bin/frps -c /etc/frp/frps.toml
Restart=on-failure
RestartSec=5s
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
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

### `frp/frpc.service`

~~~~ini
[Unit]
Description=frp client for the G07 lab
Wants=network-online.target
After=network-online.target

[Service]
Type=exec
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

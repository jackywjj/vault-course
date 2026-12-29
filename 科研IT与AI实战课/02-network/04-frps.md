# 04　公网服务器的 frps 配置

[课程目录](../index.md) / [场景一 从校外查看实验室进度](../index.md#场景一-从校外查看实验室进度)　·　课件 P04　·　4 分钟

在公网教学机上以 `worker` 登录。`frps` 接收实验室的连接，并为进度页开放一个代理端口。先确认 17007 和 8088 的来源限制已经生效。

以下步骤用于首次安装。若已有 `frp` 账户、同名服务或 `/etc/frp` 下的密钥和配置，先核对用途，避免覆盖。每一步成功后再继续。

## 安装服务端

[课堂配置](../labs/network.md)中的 `fetch.sh` 会按系统架构下载 frp 0.72.1，先核对 SHA-256，再提取 `frps`。检查版本后，创建不可交互登录的服务账户。

```bash
cd /workdisk/debian13-lab
bash frp/fetch.sh frps &&
sudo install -m 0755 /workdisk/frp-0.72.1/bin/frps /usr/local/bin/frps
frps -v
sudo useradd --system --user-group --no-create-home --home-dir /nonexistent --shell /usr/sbin/nologin frp
sudo install -d -o root -g frp -m 0750 /etc/frp
```

## 生成令牌和证书

令牌用于两端认证。客户端将用证书验证服务端身份。记下最后一行证书指纹，供实验室核对。私钥 `frps.key` 始终留在公网机。

```bash
(
  set -eu
  umask 077
  mkdir -m 700 "$HOME/r07-pair"
  cd "$HOME/r07-pair"
  openssl rand -hex -out frp.token 32
  sudo install -o root -g frp -m 0640 frp.token /etc/frp/frp.token
  sudo openssl req -x509 -newkey rsa:3072 -noenc -sha256 -days 365 \
    -subj '/CN=frps-r07' -addext 'subjectAltName=DNS:frps-r07' \
    -keyout /etc/frp/frps.key -out /etc/frp/frps.crt
  sudo chown root:frp /etc/frp/frps.{key,crt}
  sudo chmod 0640 /etc/frp/frps.{key,crt}
  sudo cat /etc/frp/frps.crt > frps.crt
  openssl x509 -in frps.crt -noout -fingerprint -sha256
)
```

## 校验配置

核对 `frp/frps.toml` 中的 `bindPort` 为 17007，`allowPorts` 只允许 8088，`transport.tls.force` 为 `true`。`verify` 用于预先检查配置参数。还要用服务账户逐一检查令牌、证书和私钥的读取权限。下方命令只有在三个文件均可读时才会执行配置校验。

```bash
cd /workdisk/debian13-lab
sudo install -o root -g frp -m 0640 frp/frps.toml /etc/frp/
sudo -u frp test -r /etc/frp/frp.token &&
sudo -u frp test -r /etc/frp/frps.crt &&
sudo -u frp test -r /etc/frp/frps.key &&
sudo -u frp /usr/local/bin/frps verify -c /etc/frp/frps.toml
```

## 注意事项

- **启动时报端口占用**　在公网机运行 `sudo ss -lntp`，找到本地端口为 17007 的行，记下进程名和编号。若已有 `frps` 在运行，先与负责人确认所属服务和用途，避免误停其他人的任务。
- **端口允许却仍超时**　`allowPorts` 只限定代理可申请的端口。先分清是实验室连接 17007 超时，还是校外访问 8088 超时。请管理员在云安全组和主机防火墙中逐一核对对应端口、TCP 协议及实际来源。
- **服务读不到证书**　用 `ls -ld /etc/frp` 和 `sudo ls -l /etc/frp` 核对目录及文件属组。课堂配置要求 `frp` 组能进入目录并读取证书和私钥，按本节权限安装后再以服务账户校验。
- **传送认证材料**　先核对两台主机的 SSH 指纹，再按[第 05 节](05-frpc.md)的命令传送 `frp.token` 和 `frps.crt`。私钥 `frps.key` 始终留在公网机，传输结束后请对照两端的证书指纹。

## 课堂自查

在公网机安装 frps，生成令牌和证书。以 frp 账户检查文件读取权限，再校验 /etc/frp/frps.toml。

**核对结果**　配置校验通过。只向实验室安全交付 frp.token 和 frps.crt，私钥 frps.key 留在公网机。

## AI 提示词

> 公网 frps 监听 17007，只允许代理 8088。分清 allowPorts、来源 IP 限制、令牌认证和 TLS 的作用。勿索取密钥。

## 参考资料

- [frp 0.72.1 官方发行包](https://github.com/fatedier/frp/releases/tag/v0.72.1)
- [服务端代理端口限制](https://gofrp.org/zh-cn/docs/features/common/server-manage/)
- [文件令牌认证](https://gofrp.org/zh-cn/docs/features/common/authentication/)
- [frp 的 TLS 配置](https://gofrp.org/zh-cn/docs/features/common/network/network-tls/)
- [frp 配置文件与参数校验](https://gofrp.org/zh-cn/docs/features/common/configure/)

---

[上一节](../02-network/03-protocols.md)　·　[返回目录](../index.md)　·　[下一节](../02-network/05-frpc.md)

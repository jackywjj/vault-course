# 05　实验室服务器的 frpc 配置

[课程目录](../index.md) / [场景一 从校外查看实验室进度](../index.md#场景一-从校外查看实验室进度)　·　课件 P05　·　4 分钟

实验室机上的 `frpc` 主动连接公网机的 17007 端口。先在实验室机上确认进度页能独立访问，再安装认证材料。这样一旦校外访问失败，就能先排除页面本身的问题。

## 实验室机 · 安装客户端

以 `worker` 登录空白教学机，按[课堂配置](../labs/network.md)安装与服务端同版本的 `frpc`。若发现已有账户、服务或配置，先核对用途。每一步成功后再继续。

```bash
cd /workdisk/debian13-lab
bash frp/fetch.sh frpc &&
sudo install -m 0755 /workdisk/frp-0.72.1/bin/frpc /usr/local/bin/frpc
frpc -v
sudo useradd --system --user-group --no-create-home --home-dir /nonexistent --shell /usr/sbin/nologin frp
sudo install -d -o root -g frp -m 0750 /etc/frp
mkdir -m 0700 "$HOME/r07-pair"
```

## 实验室机 · 启动只读进度页

另开终端，以 `worker` 运行下面的命令，保留该终端。程序仅监听本机 8080，`GET /` 返回 `index.md` 的文字，其他路径返回 404。若端口已占用，先核对已有服务和授权。

```bash
cd /workdisk/debian13-lab/frp/status-g07
python3 - <<'PYTHON'
from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path

class Status(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path != "/":
            self.send_error(404)
            return
        data = Path("index.md").read_bytes()
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

HTTPServer(("127.0.0.1", 8080), Status).serve_forever()
PYTHON
```

## 个人电脑 · 中转令牌和证书

先核对两台主机的 SSH 指纹。把示例地址换成实际地址，`203.0.113.10` 代表公网机，`10.30.0.17` 代表实验室机。只传下面两个文件。

```bash
scp -3 worker@203.0.113.10:r07-pair/frp.token \
  worker@203.0.113.10:r07-pair/frps.crt worker@10.30.0.17:r07-pair/
```

## 实验室机 · 核对指纹和转发目标

回到实验室机的第一个终端。进度页应返回 `G07 / R07`，证书指纹须与公网机记录一致。任一项不符就暂停安装。

```bash
curl -fsS --max-time 5 http://127.0.0.1:8080/
openssl x509 -in "$HOME/r07-pair/frps.crt" -noout -fingerprint -sha256
```

执行 `sudoedit` 时，只把 `serverAddr` 改成实际公网 IPv4。保留证书名 `frps-r07`，确认代理 `r07-status` 把公网 8088 转到 `127.0.0.1:8080`。保存退出。用 `frp` 账户检查令牌和证书是否可读，再校验配置参数。

```bash
cd /workdisk/debian13-lab
sudo install -o root -g frp -m 0640 "$HOME"/r07-pair/{frp.token,frps.crt} /etc/frp/
sudo install -o root -g frp -m 0640 frp/frpc.toml /etc/frp/
sudoedit /etc/frp/frpc.toml
sudo -u frp test -r /etc/frp/frp.token &&
sudo -u frp test -r /etc/frp/frps.crt &&
sudo -u frp /usr/local/bin/frpc verify -c /etc/frp/frpc.toml
```

## 注意事项

- **一直连不上公网机**　查看实际安装的 `/etc/frp/frpc.toml`。确认 `serverAddr` 已换成获准使用的公网地址，`serverPort` 为 17007。若日志仍提示超时，再核对公网机监听和实验室出口限制。
- **证书校验失败**　在实验室机重查证书的 SHA-256 指纹，与公网机生成证书时的记录逐项比对。确认 `serverName` 仍为 `frps-r07`。若指纹不一致，暂停连接并核实证书来源，保留校验设置。
- **令牌认证失败**　先看两端配置是否都从 `/etc/frp/frp.token` 读取令牌，再确认服务账户有读取权限。若两台机器曾分别生成令牌，请按本节流程重新传递公网机的令牌，排查时不要显示令牌内容。
- **转发到错误的服务**　在实验室机上访问本机 8080 的根路径，先核对正文中的小组和任务编号。再查 `r07-status` 的目标地址为 `127.0.0.1`、本地端口为 8080，公网端口为 8088。

## 课堂自查

安装 frpc，先测本机网页，再核对证书指纹并校验 /etc/frp/frpc.toml。

**核对结果**　本机 8080 显示 G07 / R07，证书指纹与公网机一致，客户端配置校验通过。

## AI 提示词

> 核对 frpc 到公网 17007 的连接和 8088 到本机 8080 的映射，列出两端参数、证书核验和注册成功的依据。

## 参考资料

- [frp 的 TCP 代理与端口映射](https://gofrp.org/zh-cn/docs/examples/ssh/)
- [文件令牌认证](https://gofrp.org/zh-cn/docs/features/common/authentication/)
- [frp 的 TLS 配置](https://gofrp.org/zh-cn/docs/features/common/network/network-tls/)

---

[上一节](../02-network/04-frps.md)　·　[返回目录](../index.md)　·　[下一节](../02-network/06-systemd.md)

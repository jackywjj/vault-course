# 20　Nginx 反向代理

[课程目录](../index.md) / [场景三 查询任务是否完成](../index.md#场景三-查询任务是否完成)　·　课件 P22　·　4 分钟

Nginx 在本机 8081 端口接收请求，将 `/tasks/` 开头的路径转给 Flask。这里的 `proxy_pass` 只写上游地址和端口，保留原请求路径。

## 准备独立实例

在实验室机终端 B 以 `worker` 操作。先确认直连 Flask 正常、8081 空闲。下面的步骤只在课堂目录中解包 Nginx，系统依赖仍通过 apt 安装。

```bash
cd /workdisk/debian13-lab/nginx
curl -i http://127.0.0.1:8000/tasks/R07
ss -ltn 'sport = :8081'
sudo apt install libcrypt1 libpcre2-8-0 libssl3t64 zlib1g iproute2
mkdir -p packages run
(cd packages && apt download nginx && dpkg-deb -x nginx_*.deb ../local)
```

## 验证转发

先读[完整配置](../labs/proxy.md)，核对 `listen`、`location` 和 `proxy_pass`。在同一终端定义函数，先检查语法，再启动。

```bash
labnginx() {
  local root=/workdisk/debian13-lab/nginx
  "$root/local/usr/sbin/nginx" -p "$root/" -c nginx.conf -e stderr "$@"
}
labnginx -t && labnginx
curl -i http://127.0.0.1:8081/tasks/R07
python3 ../web/check_http.py 8081
```

`labnginx` 只在当前终端生效。下一节继续使用该终端。

## 注意事项

- **启动时提示端口占用**　先用本节的 `ss` 命令查看 8081 是否已有监听，再用 `ss -ltnp` 查找对应进程。若看不到进程名或不确定归属，保留现有服务并请管理员核实。确认端口空闲后再启动课堂实例。
- **直连成功，转发却返回 404**　查看 `nginx.conf` 中 `proxy_pass` 的端口后面是否多了斜杠。本例多写一个斜杠会把 `/tasks/R07` 转成 `/R07`。对照终端 A 的请求记录，确认 Flask 收到了完整路径。
- **修改配置后没有变化**　回到终端 B，检查 `labnginx` 函数里的目录和 `-c nginx.conf` 参数。先运行 `labnginx -t`，通过后再执行 `labnginx -s reload`，重新请求 8081 并核对返回值。
- **新终端找不到 labnginx**　在新终端执行 `type labnginx`，若提示找不到命令，回到终端 B 或重新粘贴上方完整的函数定义。再次检查时应看到函数内容。已有实例运行时，通过语法检查后重载配置即可。

## 课堂自查

用 labnginx -t 检查独立配置，启动后对比 8000 与 8081 的 /tasks/R07。

**核对结果**　两个地址均返回 200，task_id 为 R07，status 为 done。

## AI 提示词

> 写 Nginx 配置，只监听 127.0.0.1:8081，将 /tasks/ 原样转给本机 8000。解释 listen、location 和 proxy_pass。

## 参考资料

- [Nginx 代理模块](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [配置检查及重载](https://nginx.org/en/docs/switches.html)

---

[上一节](../04-web/19-express.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/21-bad-gateway.md)

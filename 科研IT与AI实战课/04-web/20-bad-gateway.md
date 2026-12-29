# 20　排查 502 错误

[课程目录](../index.md) / [场景三 查询任务是否完成](../index.md#场景三-查询任务是否完成)　·　课件 P22　·　3 分钟

收到 502 时，先确认上游能否直接响应，再查看代理实际尝试连接的地址。配置语法通过，也可能把请求送到了错误的端口。

## 从日志找目标地址

在实验室机终端 B 以 `worker` 操作。`error-502.txt` 是[模拟故障日志](../labs/proxy.md)，`run/error.log` 是当前实例的日志，两者应分开看。

```bash
cd /workdisk/debian13-lab/nginx
curl -i http://127.0.0.1:8000/tasks/R07
cat error-502.txt
grep proxy_pass nginx.conf
tail -n 10 run/error.log
```

模拟日志指向 8001，Flask 实际监听 8000。随课配置已经正确。仅在本机配置确有偏差时修改，保留原文件以便回退。

## 重载与复测

继续使用[上一节的启动函数](19-nginx.md)。

```bash
labnginx -t && labnginx -s reload
curl -i http://127.0.0.1:8081/tasks/R07
curl -i http://127.0.0.1:8081/tasks/R99
```

检查错误响应的正文，确认请求真正到达应用。完成后执行 `labnginx -s quit`，再到终端 A 按 `Ctrl+C` 停止 Flask。

## 注意事项

- **只看到模拟故障**　`error-502.txt` 保存的是固定示例，重新发请求不会改变它。记下请求时间和路径，在 `run/access.log` 里找到同一次访问，再到 `run/error.log` 查看这个时间附近有无上游连接错误。
- **直连 Flask 也失败**　回到终端 A 看 Flask 是否已经退出，若有启动报错，先读最后几行。再用 `ss -ltn` 确认本机 8000 端口正在监听。直连 `/tasks/R07` 收到 `200` 和 `done` 后再查代理。
- **日志显示连接 8001**　先确认这条记录来自当前的 `run/error.log`，再对照 Flask 启动时显示的 8000 端口。用 `grep proxy_pass nginx.conf` 查上游地址，若端口正确，检查课堂实例是否已重载。
- **重载后仍不确定是否修复**　通过 8081 依次查询 `R07` 和 `R99`。前者应返回 `200` 和 `done`，后者应返回 `404` 和“未找到任务”。再到终端 A 核对两条请求路径，确认代理把两次查询都送到了 Flask。

## 课堂自查

对照模拟日志和当前的 proxy_pass，确认实际目标为 8000。仅在配置有误时修正，再用 labnginx -t 检查，通过后用 labnginx -s reload 重载。

**核对结果**　经 8081 查询 R07 应返回 200 和 done，R99 应返回应用定义的 404。

## AI 提示词

> 直连 8000 返回 200，经 8081 返回 502，日志显示上游 8001 拒绝连接。列出证据、最小修正和复测预期。

## 参考资料

- [Nginx 代理模块](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [配置检查及重载](https://nginx.org/en/docs/switches.html)

---

[上一节](../04-web/19-nginx.md)　·　[返回目录](../index.md)　·　[下一节](../05-research/21-file-review.md)

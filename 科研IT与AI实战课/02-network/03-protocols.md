# 03　TCP、UDP 与 HTTP 的分工

[课程目录](../index.md) / [网络与远程访问](../index.md#网络与远程访问)　·　课件 P03　·　3 分钟

在 `http://203.0.113.10:8088/` 里，`http` 指明访问协议，`203.0.113.10` 代表公网主机，`8088` 是入口端口，最后的 `/` 是请求路径。实际操作时换成获准使用的公网地址。

本例中浏览器通过 TCP 建立连接，再发送 HTTP 请求 `GET /`。收到 `200` 说明请求成功，还需读正文，确认返回的是 `G07 / R07`。

## 传输与网页交互

| 协议 | 用途 | 观察要点 |
| --- | --- | --- |
| TCP | 传送进度页内容 | 接收端按序读取字节流，应用还要核对文件是否完整。 |
| UDP | 可用于发送进度消息 | 数据报可能丢失或乱序。给消息加上序号，便于发现缺口。 |
| HTTP | 请求进度页 | 通过方法、路径、状态码和正文判断请求结果。 |

## 哪段连接加密

`frpc` 与 `frps` 之间启用 TLS。浏览器到公网机 8088 仍是明文 HTTP。本次演示只返回获准公开的进度文字，禁止包含凭据。数据库和开发服务留在本机。

## 课堂自查

拆解进度页地址，标出 HTTP、主机、端口和路径，再标出 TLS 保护的区段。

**核对结果**　frpc 与 frps 之间启用 TLS，浏览器到公网 8088 仍是明文 HTTP，仅展示获准公开的只读内容。

## AI 提示词

> 在访问进度页的过程中，TCP、HTTP 和 TLS 各负责什么？如果改用 UDP 发送进度消息，如何识别丢失的消息？

## 参考资料

- [TCP](https://www.rfc-editor.org/rfc/rfc9293.html)
- [UDP](https://www.rfc-editor.org/rfc/rfc768.html)
- [HTTP 语义](https://www.rfc-editor.org/rfc/rfc9110.html)
- [HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html)
- [frp 的 TLS 配置](https://gofrp.org/zh-cn/docs/features/common/network/network-tls/)

---

[上一节](../02-network/02-frp.md)　·　[返回目录](../index.md)　·　[下一节](../02-network/04-frps.md)

# Nginx 配置与故障日志

[课程目录](../index.md) / [实验附录](../index.md#实验附录)

[第 19 节](../04-web/19-nginx.md)使用正确的代理配置。[第 20 节](../04-web/20-bad-gateway.md)使用独立的模拟错误日志，无需制造真实故障。

## 配套文件

### `nginx/nginx.conf`

~~~~text
# 仅在课程目录启动本地实例，所有运行文件都位于 worker 的工作区。
worker_processes 1;
pid run/nginx.pid;
error_log run/error.log info;

events {
    worker_connections 128;
}

http {
    access_log run/access.log;
    client_body_temp_path run/body;
    proxy_temp_path run/proxy;
    fastcgi_temp_path run/fastcgi;
    uwsgi_temp_path run/uwsgi;
    scgi_temp_path run/scgi;

    server {
        listen 127.0.0.1:8081;
        server_name localhost;
        location /tasks/ {
            proxy_set_header Host $host;
            proxy_connect_timeout 3s;
            proxy_read_timeout 10s;
            proxy_pass http://127.0.0.1:8000;
        }
        location / {
            return 404;
        }
    }
}
~~~~

### `nginx/error-502.txt`

~~~~text
课堂模拟片段。不要将它写入真实日志。
2026/12/28 10:21:00 [error] 4201#4201: *7 connect() failed (111: Connection refused) while connecting to upstream, client: 127.0.0.1, server: localhost, request: "GET /tasks/R07 HTTP/1.1", upstream: "http://127.0.0.1:8001/tasks/R07", host: "127.0.0.1:8081"
~~~~

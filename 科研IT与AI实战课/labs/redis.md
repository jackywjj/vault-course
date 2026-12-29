# Redis 配置与服务检查

[课程目录](../index.md) / [实验附录](../index.md#实验附录)

在隔离的实验室教学机上以 `worker` 操作。先完成[环境检查](database.md)，确认没有已有实例或同名数据。每一步成功后再继续。

**Redis · 安装并备份默认配置**

```bash
cd /workdisk/debian13-lab/web
sudo apt install redis-server redis-tools
sudo systemctl stop redis-server
sudo cp -an /etc/redis/redis.conf /etc/redis/redis.conf.before-r07
```

**加载缓存配置与访问规则**

```bash
sudo install -o root -g redis -m 0640 private/r07-users.acl /etc/redis/
sudo install -o root -g redis -m 0640 config/r07-redis.conf /etc/redis/
sudo grep -Fxq 'include /etc/redis/r07-redis.conf' /etc/redis/redis.conf ||
  printf '\ninclude /etc/redis/r07-redis.conf\n' | sudo tee -a /etc/redis/redis.conf >/dev/null
sudo systemctl enable --now redis-server
```

**测试匿名访问和授权访问**

```bash
redis-cli PING
bash db.sh redis PING
```

未认证的调用应被拒绝。使用课堂账户调用应返回 `PONG`。

**三项服务验收**

```bash
cd /workdisk/debian13-lab/web
bash db.sh status
sudo ss -lntp '( sport = :3306 or sport = :33060 or sport = :27017 or sport = :6379 )'
sudo stat -c '%U:%G %n' /var/lib/{mysql,mongodb,redis}
bash db.sh mysql -e 'SELECT COUNT(*) FROM tasks'
bash db.sh mongo
bash db.sh redis PING
```

应全部为 `enabled` 和 `active`。MySQL 任务计数为 2，MongoDB 先显示计数 `2`，再显示 `R07` 的一份完整文档，Redis 返回 `PONG`。经批准重启后，不手动启动，重复本框。日志用 `sudo journalctl -b -u mysql -u mongod -u redis-server -n 30 --no-pager`。

继续[缓存与过期策略](../04-web/16-redis.md)。

## 配套文件

### `web/config/r07-redis.conf`

~~~~text
# Include this file at the end of /etc/redis/redis.conf on a new teaching VM.
bind 127.0.0.1
protected-mode yes
port 6379
dir /var/lib/redis
logfile /var/log/redis/redis-server.log
aclfile /etc/redis/r07-users.acl
# Cache only. Values expire in 60 seconds, no snapshot or AOF is required.
save ""
appendonly no
~~~~

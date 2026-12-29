# 15　Redis 缓存与过期策略

[课程目录](../index.md) / [场景三 查询任务是否完成](../index.md#场景三-查询任务是否完成)　·　课件 P17　·　2 分钟

频繁查询同一个任务时，可以把最近的结果短暂保存在 Redis。缓存命中时直接返回，未命中时查询数据库，再把结果写回缓存。

## 观察一个键的生命周期

在实验室机以 `worker` 进入 Web 目录，确认当前使用的是隔离的教学库。这里的键与后续接口练习共用，键值与数据库中的任务状态一致。

```bash
cd /workdisk/debian13-lab/web
bash db.sh redis SET course:task:R07 done EX 60
bash db.sh redis GET course:task:R07
bash db.sh redis TTL course:task:R07
```

`EX 60` 设置 60 秒有效期。稍后重复最后两条命令，观察剩余时间。键过期后，`GET` 无值，`TTL` 返回 `-2`。

## 判断结果是否过时

任务状态随时可能变化。若业务无法接受 60 秒的延迟，更新数据库后需要及时让旧缓存失效。进入接口练习前先等演示键过期，避免第一次查询就读到缓存。

[查看 Redis 配置与连通性检查](../labs/redis.md)

## 注意事项

- **第一次查询就命中缓存**　上次写入的键可能仍在有效期内。先运行本节的 `TTL` 命令，若返回正数，就按剩余秒数等待，期间暂停接口测试。等结果变成 `-2` 后再查 `R07`，此时应从数据库读取状态。
- **TTL 返回 -1**　这表示键仍存在，且没有到期时间。核对上一次 `SET` 是否漏写 `EX 60`，确认当前使用的是课堂演示键后，按本节命令重新写入。间隔几秒查两次 `TTL`，应看到剩余秒数逐渐减少。
- **TTL 返回 -2**　这个结果只说明查询时键不存在。先核对三条命令里的键名是否完全相同，再看上次 `SET` 有没有返回 `OK`。写入后立即执行 `GET`，若能读到 `done`，等待 61 秒后再查就能验证过期行为。
- **数据库更新后仍读到旧值**　先记下 `GET` 返回的状态和 `TTL` 剩余秒数，再用 `bash db.sh mysql < query.sql` 查 `R07` 当前状态。暂停其他请求，等键过期后重查接口，核对返回值是否与任务表一致。

## 课堂自查

给键 course:task:R07 写入 done，设置 EX 60，再用 GET 和 TTL 观察变化。

**核对结果**　有效期内读取 done，剩余秒数递减，过期后 GET 无值且 TTL 为 -2。

## AI 提示词

> R07 的状态为 done，缓存 60 秒。按首次查询、命中、过期和状态更新四种情况，说明 Redis 与 MySQL 的读写顺序。

## 参考资料

- [Redis 缓存读取流程](https://redis.io/docs/latest/develop/use-cases/cache-aside/)
- [SET 过期参数](https://redis.io/docs/latest/commands/set/)
- [Redis，TTL 返回值](https://redis.io/docs/latest/commands/ttl/)

---

[上一节](../04-web/14-mongodb.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/16-flask.md)

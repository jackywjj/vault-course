# 16　Redis 缓存与过期策略

[课程目录](../index.md) / [Web 应用与数据库](../index.md#web-应用与数据库)　·　课件 P31–P32　·　2 分钟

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

- **第一次查询就命中缓存**　检查同一键的剩余时间，等上次练习的缓存自然过期。
- **TTL 返回 -1**　键存在但未设过期时间，核对写入命令里的 EX 60。
- **TTL 返回 -2**　键已不存在。核对键名和写入时间，区分过期与未写入。
- **数据库更新后仍读到旧值**　比较缓存与数据库的状态，确认旧值何时失效。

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

[上一节](../04-web/15-mongodb.md)　·　[返回目录](../index.md)　·　[下一节](../04-web/17-flask.md)

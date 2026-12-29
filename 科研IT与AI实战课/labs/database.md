# 数据库环境

[课程目录](../index.md) / [实验附录](../index.md#实验附录)

在[教学机准备](debian.md)完成后，以 `worker` 在实验室机操作。

下列三项服务均在 Debian 13 原生安装，由 systemd 管理，只监听 `127.0.0.1`。已有数据、同名服务或端口占用时停止安装。已预装的教学机直接运行各页的查询命令。

| 服务 | 端口 | 配置文件 | 数据目录 |
|---|---|---|---|
| mysql | 3306 | `/etc/mysql/mysql.conf.d/r07-mysql.cnf` | `/var/lib/mysql` |
| mongod | 27017 | `/etc/mongod.conf` | `/var/lib/mongodb` |
| redis-server | 6379 | `/etc/redis/r07-redis.conf` | `/var/lib/redis` |

**空白实验室机 · 课前执行一次**

```bash
cd /workdisk/debian13-lab/web
dpkg --print-architecture
grep -qw avx /proc/cpuinfo && echo 'AVX OK'
systemctl list-unit-files mysql.service mariadb.service mongod.service redis-server.service
sudo ss -lntp '( sport = :3306 or sport = :33060 or sport = :27017 or sport = :6379 )'
sudo ls -ld /var/lib/{mysql,mongodb,redis}
```

确认 `amd64`、`AVX OK`，且无既有实例。新机提示数据目录不存在属正常。

```bash
cd /workdisk/debian13-lab/web
python3 prepare.py
stat -c '%a %n' private private/*
```

`private` 权限 700，里面 5 个凭据文件权限 600。`repo.sh` 先核对官方公钥指纹再添加软件源，候选版本不符时暂停安装。

## 服务安装顺序

确保本地凭据已生成，再分别执行 [MySQL 初始化](mysql.md)、[MongoDB 初始化](mongodb.md) 和 [Redis 配置](redis.md)。每完成一项就验证只读查询。跳过后续的源文件展示区即可进入下一篇。

## 配套文件

### `web/prepare.py`

~~~~python
"""为本机课堂生成随机应用凭据。重复执行不覆盖原来的 private 目录。"""
import hashlib
import os
import secrets
from pathlib import Path

folder = Path(__file__).resolve().parent / "private"
os.umask(0o077)
try:
    folder.mkdir(mode=0o700)
except FileExistsError:
    raise SystemExit("private 已存在。保留原凭据，先核对当前版本与已建账号。")

mysql = secrets.token_hex(24) + "Z8g-"
mongo = secrets.token_hex(24)
cache = secrets.token_hex(24)
digest = hashlib.sha256(cache.encode("ascii")).hexdigest()


def save(name, text):
    with (folder / name).open("x", encoding="ascii") as f:
        f.write(text)


save("flask.env",
     f"MYSQL_URL=mysql+pymysql://r07_reader:{mysql}@127.0.0.1:3306/course_r07\n"
     f"COURSE_REDIS_URL=redis://r07:{cache}@127.0.0.1:6379/0\n")
save("express.env",
     f"MONGODB_URI=mongodb://r07_reader:{mongo}@127.0.0.1:27017/course_r07"
     "?authSource=course_r07&directConnection=true\n")
save("mysql-client.cnf",
     "[client]\nprotocol=TCP\nhost=127.0.0.1\nport=3306\n"
     f"user=r07_reader\npassword={mysql}\n")
save("redis.pass", cache + "\n")
save("r07-users.acl",
     "user default off\n"
     f"user r07 on #{digest} ~course:task:* +ping +get +set +ttl "
     "+hello +client|setinfo +client|setname\n")
print("已生成 private 目录和 5 份权限为 600 的文件，未生成或保存数据库管理员密码。")
~~~~

### `quick/repo.sh`

~~~~bash
#!/bin/bash
# 为新的 Debian 13 教学机核对官方公钥并添加指定源。不会安装数据库。
set -eu
cd "$(dirname "$0")/../web"
. /etc/os-release
[[ "$ID" = debian && "$VERSION_ID" = 13 && "$(dpkg --print-architecture)" = amd64 ]] ||
  { echo '需要 Debian 13 amd64' >&2; exit 1; }
case "${1:-}" in
  mysql)
    url=https://repo.mysql.com/RPM-GPG-KEY-mysql-2025
    expected=BCA43417C3B485DD128EC6D4B7B3B788A8D3785C
    package=mysql-server ;;
  mongodb)
    grep -qw avx /proc/cpuinfo || { echo '未检测到 AVX' >&2; exit 1; }
    url=https://pgp.mongodb.com/server-9.asc
    expected=B3B42B6C39E5CDDEC0A27E3CF366D55B602E502D
    package=mongodb-org ;;
  *) echo '参数须为 mysql 或 mongodb' >&2; exit 2 ;;
esac
key="/etc/apt/keyrings/r07-$1.asc"
src="/etc/apt/sources.list.d/r07-$1.sources"
if [[ -e "$key" || -e "$src" || -L "$key" || -L "$src" ]]; then
  echo '已有同名密钥或软件源。先核对配置，不覆盖。' >&2
  exit 1
fi
curl -fsSL --proto '=https' "$url" -o "$1.asc"
fp=$(gpg --batch --with-colons --show-keys "$1.asc" | awk -F: '$1=="fpr"{print $10; exit}')
[[ "$fp" = "$expected" ]] || { echo '公钥指纹不符，已停止。' >&2; exit 1; }
echo "公钥指纹已核对 $fp"
sudo install -d -m 0755 /etc/apt/keyrings
sudo install -m 0644 "$1.asc" "$key"
sudo install -m 0644 "config/$1.sources" "$src"
sudo apt-get update --error-on=any
apt-cache policy "$package"
~~~~

### `web/db.sh`

~~~~bash
#!/bin/bash
# 使用应用账户访问本机教学库。只读状态检查无需 sudo。
set -euo pipefail
set +x
cd "$(dirname "$0")"
case "${1:-}" in
  status)
    rc=0
    for unit in mysql.service mongod.service redis-server.service; do
      boot=$(systemctl is-enabled "$unit" || true)
      now=$(systemctl is-active "$unit" || true)
      printf '%-23s boot=%-10s now=%s\n' "$unit" "$boot" "$now"
      if [[ "$boot" != enabled || "$now" != active ]]; then rc=1; fi
    done
    exit "$rc" ;;
  mysql)
    shift
    exec mysql --defaults-file="$PWD/private/mysql-client.cnf" \
      --table "$@" course_r07 ;;
  redis)
    shift
    read -r REDISCLI_AUTH < private/redis.pass
    export REDISCLI_AUTH
    exec redis-cli -h 127.0.0.1 -p 6379 --user r07 -e "$@" ;;
  mongo)
    exec mongosh --nodb --norc --quiet --eval '
      const line = require("fs").readFileSync("private/express.env", "utf8").trim();
      const uri = line.slice("MONGODB_URI=".length);
      if (!/^mongodb:\/\/r07_reader:[0-9a-f]{48}@127\.0\.0\.1:27017\/course_r07\?authSource=course_r07&directConnection=true$/.test(uri)) {
        throw new Error("本机应用连接串不符合预期");
      }
      const lab = connect(uri);
      print(lab.tasks.countDocuments({}));
      printjson(lab.tasks.findOne({_id:"R07"}));
    ' ;;
  *) echo '用法：bash db.sh status | mysql | redis PING | mongo' >&2; exit 2 ;;
esac
~~~~

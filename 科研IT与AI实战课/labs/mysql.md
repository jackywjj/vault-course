# MySQL 初始化

[课程目录](../index.md) / [实验附录](../index.md#实验附录)

在隔离的实验室教学机上以 `worker` 操作。先完成[环境检查](database.md)，确认没有已有实例或同名数据。每一步成功后再继续。

**MySQL 8.4 · 添加 Oracle 源 · 确认候选版本为 8.4.x**

```bash
cd /workdisk/debian13-lab/web
bash ../quick/repo.sh mysql
```

**先确认管理员认证方式，再限制监听地址并安装**

下文默认使用 Unix 套接字认证。若安装程序提示设置 MySQL 的 `root` 密码，按教学机管理员指定的方式选择。使用官方 APT 安装包并选择套接字认证时，在该提示处留空确认。若选择密码认证，按下方说明调整管理员命令。

```bash
sudo install -d -m 0755 /etc/mysql/mysql.conf.d
sudo install -m 0644 config/r07-mysql.cnf /etc/mysql/mysql.conf.d/
sudo apt install mysql-server
```

使用密码认证时，将下文三条 `sudo mysql --protocol=socket -uroot` 开头的命令改为以 `mysql --protocol=socket -uroot -p` 开头，保留后面的参数和重定向。创建只读账户时使用 `bash mysql-reader.sh --password`。只在交互提示中输入管理员密码。

```bash
sudo -u mysql /usr/sbin/mysqld --validate-config &&
sudo systemctl enable --now mysql
sudo mysql --protocol=socket -uroot -e 'SELECT VERSION(), @@bind_address, @@datadir'
```

**首次建库并授予只读权限**

```bash
sudo mysql --protocol=socket -uroot -e 'CREATE DATABASE course_r07 CHARACTER SET utf8mb4' &&
sudo mysql --protocol=socket -uroot course_r07 < init.sql &&
bash mysql-reader.sh
```

```bash
bash db.sh mysql < query.sql
```

核对结果应依次显示 `start` 和 `finish` 两条事件。继续[配置 MongoDB](mongodb.md)或返回[第 14 节](../04-web/14-mysql.md)。

## 配套文件

### `web/config/mysql.sources`

~~~~text
Types: deb
URIs: https://repo.mysql.com/apt/debian/
Suites: trixie
Components: mysql-8.4-lts
Architectures: amd64
Signed-By: /etc/apt/keyrings/r07-mysql.asc
~~~~

### `web/config/r07-mysql.cnf`

~~~~ini
# /etc/mysql/mysql.conf.d/r07-mysql.cnf
# Keep the packaged datadir, socket and log paths in mysqld.cnf.
[mysqld]
bind-address = 127.0.0.1
port = 3306
mysqlx = 0
~~~~

### `web/init.sql`

~~~~sql
CREATE TABLE tasks (
    task_id VARCHAR(12) CHARACTER SET ascii COLLATE ascii_bin PRIMARY KEY,
    status VARCHAR(12) NOT NULL
);

CREATE TABLE events (
    task_id VARCHAR(12) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    seq INT NOT NULL,
    stage VARCHAR(12) NOT NULL,
    PRIMARY KEY (task_id, seq),
    FOREIGN KEY (task_id) REFERENCES tasks(task_id)
);

INSERT INTO tasks (task_id, status) VALUES
    ('R06', 'failed'), ('R07', 'done');
INSERT INTO events (task_id, seq, stage) VALUES
    ('R06', 1, 'start'), ('R06', 2, 'error'),
    ('R07', 1, 'start'), ('R07', 2, 'finish');

SELECT task_id, status FROM tasks ORDER BY task_id;
~~~~

### `web/mysql-reader.sh`

~~~~bash
#!/bin/bash
# 只创建本机只读账户。建库、导入 init.sql 后再运行，不改已有用户。
set -euo pipefail
set +x
cd "$(dirname "$0")"
pw=$(sed -n 's/^password=//p' private/mysql-client.cnf)
if [[ ! "$pw" =~ ^[a-f0-9]{48}Z8g-$ ]]; then
  echo "应用密码文件与本版不匹配，停止。" >&2
  exit 1
fi
case "${1:-}" in
  "") cmd=(sudo mysql --protocol=socket --user=root) ;;
  --password) cmd=(mysql --protocol=socket --user=root --password) ;;
  *) echo '用法：bash mysql-reader.sh [--password]' >&2; exit 2 ;;
esac
"${cmd[@]}" course_r07 <<SQL
CREATE USER 'r07_reader'@'127.0.0.1' IDENTIFIED BY '$pw';
GRANT SELECT ON course_r07.tasks TO 'r07_reader'@'127.0.0.1';
GRANT SELECT ON course_r07.events TO 'r07_reader'@'127.0.0.1';
SHOW GRANTS FOR 'r07_reader'@'127.0.0.1';
SQL
~~~~

### `web/query.sql`

~~~~sql
SELECT t.task_id, t.status, e.seq, e.stage
FROM tasks AS t
JOIN events AS e ON e.task_id = t.task_id
WHERE t.task_id = 'R07'
ORDER BY e.seq;
~~~~

# Debian 教学机准备

[课程目录](../index.md) / [实验附录](../index.md#实验附录)

使用两台已获授权的独立教学机。下文 `203.0.113.10` 代表公网机，`10.30.0.17` 代表实验室机，执行时换成各自的实际地址。数据库练习使用全新 Debian 13 amd64 教学机，CPU 需支持 AVX。已有账号、数据或同名服务时先核对，勿覆盖。

## 两台机器分别准备

**普通管理员**　安装系统时创建 `labadmin` 并授予 sudo 权限。先更新软件包，再创建日常账号。保留管理员终端。

```bash
cat /etc/os-release
sudo apt update
apt list --upgradable
sudo apt upgrade
sudo apt install sudo adduser curl ca-certificates gnupg openssl \
  openssh-server openssh-client iproute2 procps tmux python3 python3-venv nano tar gzip
sudo systemctl enable --now ssh
hostname -I
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub

sudo adduser --home /home/worker worker
sudo adduser worker sudo
sudo mkdir -m 0750 /workdisk && sudo chown worker:worker /workdisk
stat -c '%U:%G %a %n' /workdisk
```

应显示 `worker:worker 750 /workdisk`。学校只允许密钥登录时，先请管理员为 `worker` 登记个人 SSH 公钥。核对主机指纹后另开终端登录，后续均用 `worker`，不用 root 远程登录。

```bash
# 个人电脑，用两个终端分别登录
ssh worker@203.0.113.10  # 终端一
ssh worker@10.30.0.17    # 终端二
```

```bash
# 每台服务器，逐项确认 worker、/home/worker、sudo 组、0、可写
whoami
echo "$HOME"
id -nG
sudo id -u
test -w /workdisk && echo '可写'
```

## 传送课堂材料

在个人电脑上，从课程目录执行。先核对两台机器的地址和授权，并确认目标位置没有同名文件夹。只传本课的 `labs/`，不要传本机运行目录和私密配置。

```bash
scp -r labs worker@203.0.113.10:/workdisk/
scp -r labs worker@10.30.0.17:/workdisk/
```

分别在两台机器上执行 `cd /workdisk`，再按[实验准备](prepare.md)提取课堂文件。继续[远程访问](../02-network/02-frp.md)前先检查访问范围。数据库和 Web 程序只部署在实验室机，参见[数据库环境](database.md)。

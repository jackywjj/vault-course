# 实验准备与文件提取

[课程目录](../index.md) / [实验附录](../index.md#实验附录)

阅读课件和讲义无需安装软件。需要运行代码时，下载完整课程目录，保留 `labs/` 下的 Markdown 文件。示例来自各篇附录的代码块，均为模拟数据和课堂配置。

## 选择环境

- **本机练习**　安装 Python 3.10 或更高版本。用 Bash 或 zsh 打开包含 `index.md` 和 `labs/` 的课程目录，直接执行下方的提取命令。
- **Skill 练习**　提取文件后，可在 Codex 中打开 `debian13-lab`，按[第 22 节](../05-research/22-skill-creator.md)创建并测试 Skill。仅阅读或手工复核无需安装 Codex。
- **双机实操**　先完成[教学机准备](debian.md)。在两台教学机上各以 `worker` 登录，进入 `/workdisk` 后执行同一段命令。实验室机的数据库环境需要另行准备。

## 提取课堂文件

下面的命令核对各份附录的内容，只把指定代码块写入新的 `debian13-lab/`。不会安装软件、启动服务或覆盖已有目录。若本机已有旧版，请在新的空目录下放入本版 `labs/` 再操作。

```bash
python3 - <<'PYTHON'
from pathlib import Path
from hashlib import sha256
import re

names = "network linux database mysql mongodb redis web proxy research dependencies".split()
docs = [Path("labs", n + ".md").read_text(encoding="utf-8") for n in names]
if sha256("".join(docs).encode()).hexdigest() != "48c68bf72dc3a6ec3977973e74a5234bc626fe7c0d448cf444ab5be375aab13a":
    raise SystemExit("附录校验失败，请核对下载版本与文件内容")
files = re.findall(r"^### `([^`\n]+)`\n\n~~~~\w*\n(.*?)^~~~~$", "\n".join(docs), re.M | re.S)
root = Path("debian13-lab")
if root.exists() or root.is_symlink():
    raise SystemExit("已有同名目录，请先核对或换用空目录")
root.mkdir()
for name, body in files:
    path = root / name
    if not path.resolve().is_relative_to(root.resolve()):
        raise SystemExit("文件路径异常")
    path.parent.mkdir(exist_ok=True, parents=True)
    with path.open("x", encoding="utf-8", newline="\n") as f:
        f.write(body)
print(f"已提取 {len(files)} 个课堂文件")
PYTHON
```

## 本机自查

预期提取 36 个文件。在包含 `debian13-lab` 的目录里执行下面的命令。无需第三方包或数据库。

```bash
cd debian13-lab
python3 web/task.py
cat data/method.txt
```

应看到 `R07 done` 和以 `We ran the same task seven times.` 开头的两句英文。可继续[练习文件核对](../05-research/21-file-review.md)。[Web 应用提示词](../index.md#web-应用提示词)用于另建项目，不会在这里生成应用或安装依赖。在本机做离线练习时，用当前 `debian13-lab` 的实际路径替代讲义中的 `/workdisk/debian13-lab`。

# 27　独立复算与结果复现

[课程目录](../index.md) / [AI 与科研复核](../index.md#ai-与科研复核)　·　课件 P53–P54　·　3 分钟

独立复算要用第二种方法核对关键步骤。先从原始记录逐项相加并数出有效项，再运行脚本。若结果不同，先比较双方保留了哪些行，再检查单位、分母和舍入。

## 保留复现信息

在提取的 `debian13-lab` 目录执行。下面的校验命令同时适用于 macOS 和 Linux，只使用 Python 标准库。

```bash
date '+%Y-%m-%d'
python3 --version
python3 - <<'PYTHON'
from hashlib import sha256
from pathlib import Path
for name in ("data/timings.csv", "research/check.py"):
    print(sha256(Path(name).read_bytes()).hexdigest(), name)
PYTHON
python3 research/check.py data/timings.csv
```

将输入和脚本的文件校验值、执行日期、Python 版本、命令和手算过程一起留存。复查时先比对文件版本，避免两个人拿着不同的输入讨论算法。

## 注意事项

- **同名文件算出不同结果**　先比对输入和脚本的校验值，确认双方使用相同版本。
- **两次运行都得到同一个数**　另用手算或表格核对有效项数与总和。
- **均值只差一点**　对照双方的原始精度和舍入时机，最后一步再统一保留小数。
- **换台电脑无法复现**　记录 Python 版本、运行目录和完整命令，核对输入路径。

## 课堂自查

手算 6 次有效耗时的总和与均值，再运行 python3 research/check.py data/timings.csv。

**核对结果**　手算与脚本均得到 6 个有效值、合计 120 秒、平均 20 秒。

## AI 提示词

> 根据所附命令和结果写一份复算记录，注明输入文件、日期、版本、命令和手算方法。未知项标为“待记录”。

---

[上一节](../05-research/26-reporting.md)　·　[返回目录](../index.md)　·　[下一节](../05-research/28-missing-values.md)

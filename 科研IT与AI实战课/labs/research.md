# 模拟方法文件、计时数据与复算脚本

[课程目录](../index.md) / [实验附录](../index.md#实验附录)

[第 21 节](../05-research/21-file-review.md)用模拟文件 `data/method.txt` 练习摘录，[第 22 节](../05-research/22-skill-creator.md)用同一文件测试自己的 Skill。

[第 23 节](../05-research/23-integrity.md)检查计时表，[第 24 节](../05-research/24-validation.md)验证脚本，[第 25 节](../05-research/25-missing-values.md)用电子表格复算。计时表中的空白表示没有测量值。检查脚本只读原文件，可用 Python 3.10 或更高版本离线运行。

## 配套文件

### `data/method.txt`

~~~~text
We ran the same task seven times. We recorded elapsed time in seconds.
~~~~

### `data/timings.csv`

~~~~csv
run,seconds
1,20
2,21
3,
4,19
5,20
6,22
7,18
~~~~

### `research/check.py`

~~~~python
"""检查七轮计时记录。空白不参与计算，缺行或重复时拒绝汇总。"""
import argparse
import csv
import io
import math


def read_times(source):
    rows = csv.reader(source, strict=True)
    if next(rows, []) != ["run", "seconds"]:
        raise ValueError("表头应为 run,seconds")
    times = {}
    for number, raw in rows:
        run = int(number)
        if run not in range(1, 8):
            raise ValueError(f"轮次越界 {run}")
        if run in times:
            raise ValueError(f"重复轮次 {run}")
        value = float(raw) if raw.strip() else None
        if value is not None and (not math.isfinite(value) or value < 0):
            raise ValueError(f"第 {run} 次计时无效")
        times[run] = value
    missing = sorted(set(range(1, 8)) - times.keys())
    if missing:
        raise ValueError(f"缺少整行 {missing}")
    return times


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("csv_file", nargs="?")
    parser.add_argument("--test", action="store_true")
    args = parser.parse_args()
    if args.test:
        try:
            read_times(io.StringIO("run,seconds\n1,20\n1,20\n"))
        except ValueError as error:
            if str(error) != "重复轮次 1":
                raise
            print("已拒绝重复轮次")
            return
        raise SystemExit("测试失败，未拒绝重复轮次")
    if not args.csv_file:
        parser.error("请提供计时表或使用 --test")
    with open(args.csv_file, encoding="utf-8-sig", newline="") as source:
        times = read_times(source)
    values = [v for v in times.values() if v is not None]
    if not values:
        raise ValueError("没有有效计时")
    total = math.fsum(values)
    print(f"有效 {len(values)} 次，合计 {total:g} 秒，均值 {total / len(values):g} 秒")
    empty = [str(i) for i in sorted(times) if times[i] is None]
    if empty:
        print("缺失轮次", "、".join(empty))


if __name__ == "__main__":
    try:
        main()
    except (OSError, ValueError, csv.Error) as error:
        raise SystemExit(str(error)) from None
~~~~

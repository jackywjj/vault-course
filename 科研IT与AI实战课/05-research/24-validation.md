# 24　验证 AI 生成的分析脚本

[课程目录](../index.md) / [AI 与科研复核](../index.md#ai-与科研复核)　·　课件 P24　·　5 分钟

验收 AI 生成的代码时，先写下哪些输入必须被拒绝，再检查正常输入的输出。即使最后的平均数看起来合理，也要确认分母和异常处理方式。

## 先验证失败分支

按[实验准备](../labs/prepare.md)提取文件，在 `debian13-lab` 目录运行。脚本在内存中创建重复编号，不会改动原表。

```bash
python3 research/check.py --test
```

## 再核对原表

```bash
python3 research/check.py data/timings.csv
```

读[检查脚本](../labs/research.md)时，关注三个判断。写入字典前是否检查编号重复？是否把空白单独保留？没有有效记录时是否停止计算？这些判断决定了结果适用于哪些输入。

## 课堂自查

运行 python3 research/check.py --test 测试重复轮次，再运行 python3 research/check.py data/timings.csv。

**核对结果**　测试显示“已拒绝重复轮次”。原表缺第 3 次耗时，有效 6 次，合计 120 秒，均值 20 秒。

## AI 提示词

> 用 Python 验证 run 为 1 至 7 且各出现一次，拒绝重复编号。保留空值，按有效耗时计算平均数，并给出内存测试。

---

[上一节](../05-research/23-integrity.md)　·　[返回目录](../index.md)　·　[下一节](../05-research/25-charts.md)

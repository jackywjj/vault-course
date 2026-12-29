# 22　用 AI 提取并核对文献依据

[课程目录](../index.md) / [AI 与科研复核](../index.md#ai-与科研复核)　·　课件 P43–P44　·　4 分钟

读文献时，可以请 AI 先提取方法，再把每一条摘录和原文逐句对照。没有写明的条件保持未知，不能用常见做法补齐。

## 按原句核对

下面是[教学用模拟方法段](../labs/research.md)，不对应真实论文。

> We ran the same task seven times. We recorded elapsed time in seconds.

第一句交代了运行对象和重复次数，第二句给出了测量指标和单位。若摘要声称使用某种处理器，要求指出支持这一说法的原句。找不到依据时，标注“未说明”。

## 选做 · 用 Python 提交摘录请求

离线阅读即可完成本节。以下代码只用于已获授权、已配置 OpenAI Python SDK 和模型的环境。在线调用可能产生费用，密钥通过环境变量提供。请只发送上面的模拟文字。

```python
import os
from openai import OpenAI

method = "We ran the same task seven times. We recorded elapsed time in seconds."
response = OpenAI().responses.create(
    model=os.environ["COURSE_MODEL"],
    instructions="提取运行次数、计时单位和硬件配置。附上原句，缺项写未说明。",
    input=method,
    store=False,
)
print(response.output_text)
```

收到回复后逐项核对。能找到原句还不够，也要确认摘录保留了原文的范围和限定条件。

## 注意事项

- **摘录看起来合理却找不到原句**　要求逐条附上原文，无法定位的内容标为待核对。
- **模型补出了硬件型号**　回看方法段，原文没有说明的条件就写“未说明”。
- **摘要里的数字变了**　把运行次数和耗时单位分开核对，检查翻译时是否改了单位。
- **准备发送材料**　先确认授权范围。课堂练习只发送给定的模拟方法段。

## 课堂自查

阅读 data/method.txt，圈出运行次数和计时单位，再检查原文是否交代硬件。

**核对结果**　同一任务运行 7 次，以秒记录耗时。原文未说明硬件。

## AI 提示词

> 从所附方法段提取任务运行次数、计时单位和硬件配置。逐项附英文原句，缺项写“未说明”。

## 参考资料

- [OpenAI Responses API Python 示例](https://developers.openai.com/api/docs/quickstart/)
- [Python SDK](https://github.com/openai/openai-python)

---

[上一节](../04-web/21-bad-gateway.md)　·　[返回目录](../index.md)　·　[下一节](../05-research/23-integrity.md)

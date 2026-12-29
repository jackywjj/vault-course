# 22　用 AI 提取并核对文献依据

[课程目录](../index.md) / [场景四 核对文献中的研究方法](../index.md#场景四-核对文献中的研究方法)　·　课件 P25　·　4 分钟

读文献时，可以请 AI 先提取方法，再把每一条摘录和原文逐句对照。没有写明的条件保持未知，不能用常见做法补齐。

## 按原句核对

下面是[教学用模拟方法段](../labs/research.md)，不对应真实论文。

> We ran the same task seven times. We recorded elapsed time in seconds.

第一句交代了运行对象和重复次数，第二句给出了测量指标和单位。若摘要声称使用某种处理器，要求指出支持这一说法的原句。找不到依据时，标注“未说明”。

## 选做 · 用 Python 提交摘录请求

离线阅读即可完成本节。以下代码只用于已获授权、已配置 OpenAI Python SDK 和模型的环境。在线调用可能产生费用，运行前需在本机环境中设置 `OPENAI_API_KEY` 和 `COURSE_MODEL`。后者填写当前账号可用且支持 Responses API 的模型名。请只发送上面的模拟文字，避免把密钥写进代码。

```python
import os
from openai import OpenAI

client = OpenAI()
method = "We ran the same task seven times. We recorded elapsed time in seconds."
prompt = "从所附方法段提取任务运行次数、计时单位和硬件配置。逐项附英文原句，缺项写“未说明”。"
response = client.responses.create(
    model=os.environ["COURSE_MODEL"],
    instructions=prompt,
    input=method,
    store=False,
)
print(response.output_text)
```

收到回复后逐项核对。能找到原句还不够，也要确认摘录保留了原文的范围和限定条件。

## 注意事项

- **摘录找不到对应原句**　把模型的回答拆成能单独核实的陈述，逐条在 `data/method.txt` 中定位。先核对引文是否原样出现，再读前后句，确认引文支持整条陈述。找不到依据的部分单独标为“待核对”。
- **模型补出了硬件型号**　原文里的 `the same task` 只说明重复运行了同一任务。它没有交代处理器型号，也没有说明硬件条件是否一致。把这两项写成“未说明”，需要比较性能时再查实验记录。
- **摘要里的数字变了**　圈出 `seven times` 和 `in seconds`，分别填入“运行次数”和“计时单位”。如果译文写成“耗时 7 秒”，回到原句检查数字修饰的对象。具体耗时只能从计时记录里核对。
- **准备发送材料**　先确认哪些内容可以交给所选服务处理。课堂调用只传上面的两句模拟文字，密钥留在环境变量中。没有授权或不打算使用在线服务时，直接对照原句手工填表，也能完成核验。

## 课堂自查

阅读 data/method.txt，圈出运行次数和计时单位，再检查原文是否交代硬件。

**核对结果**　同一任务运行 7 次，以秒记录耗时。原文未说明硬件。

## AI 提示词

> 从所附方法段提取任务运行次数、计时单位和硬件配置。逐项附英文原句，缺项写“未说明”。

## 参考资料

- [OpenAI Responses API Python 示例](https://developers.openai.com/api/docs/quickstart)
- [Python SDK](https://github.com/openai/openai-python)

---

[上一节](../04-web/21-bad-gateway.md)　·　[返回目录](../index.md)　·　[下一节](../05-research/23-integrity.md)

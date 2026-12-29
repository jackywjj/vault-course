# 22　用 Skill Creator 创建自己的 Skill

[课程目录](../index.md) / [场景四 用 AI 提取并核对文件](../index.md#场景四-用-ai-提取并核对文件)　·　课件 P25　·　9 分钟

把上一节的核对步骤做成 `check-method`。以后换一份方法文件，只需指定文件名，就可以按同样的三列检查结果。

## 1. 在 Codex 中说明需求

按[实验准备](../labs/prepare.md)提取材料，在 Codex 中打开练习目录 `debian13-lab`，确认能看到 `data/method.txt`。输入 `$` 选择 `skill-creator`，也可以直接粘贴本节末尾的 [AI 提示词](#ai-提示词)。

告诉 Skill Creator，普通翻译无需调用这个 Skill，生成的说明放在当前项目的 `.agents/skills/check-method/` 下。第一版只写核对步骤。没有 Codex 时，也可以对照下面的说明手工完成两次核对。

## 2. 检查生成的说明

打开 `.agents/skills/check-method/SKILL.md`。文件开头的 `name` 是调用名，`description` 交代适用场景。再读正文，检查输入、输出和缺项处理是否写清楚。下面是一份可供对照的简版。

```markdown
---
name: check-method
description: 核对研究方法文件中的运行次数、计时单位和硬件配置，附英文原句。普通翻译不使用。
---

只读用户指定的文件。没有指定文件时，先询问文件路径。
逐项查找运行次数、计时单位和硬件配置，保留支持每个取值的英文原句。
输出“字段、取值、英文原句”三列表格。缺少依据时，在后两列写“未说明”。
```

## 3. 换一份输入再试

在同一练习项目中输入下面这句话，核对结果是否与[上一节的表格](21-file-review.md)一致。

```text
$check-method 核对 data/method.txt
```

在 `data` 下新建 `method-short.txt`，只复制第一句 `We ran the same task seven times.`，保留原文件。然后在新对话中输入 `$check-method 核对 data/method-short.txt`。

| 输入文件 | 运行次数 | 计时单位 | 硬件配置 |
| --- | --- | --- | --- |
| `method.txt` | 7 次 | 秒 | 未说明 |
| `method-short.txt` | 7 次 | 未说明 | 未说明 |

第二次仍然写“秒”，说明输出缺少本次输入的支持。检查它实际读取的文件，收紧摘录要求，再用两份文件各测一次。

## 注意事项

- **找不到新 Skill**　确认当前打开的是练习项目，`SKILL.md` 直接放在 `.agents/skills/check-method/` 下。核对文件名大小写和 `name`，重新打开技能列表。若仍未出现，重启 Codex 后再试。
- **翻译也触发核对**　把适用范围缩到“提取研究方法字段并核对原句”，并在描述里排除普通翻译。新开对话，只要求翻译第一句，检查是否还会多出核对表。
- **换文件后沿用了上次答案**　核对当前请求里的路径，再逐条定位英文原句。短文件只有第一句，若输出仍附带第二句，要求只读取本次指定的文件并重新测试。
- **生成了多余的操作**　运行前检查说明和附带脚本。若出现覆盖原文、扫描整个目录或向第三方发送材料的步骤，先让 Skill Creator 去掉这些操作，再用模拟文件验收。

## 课堂自查

检查 SKILL.md 中的 name 和 description。用 $check-method 核对 data/method.txt，再用只保留第一句的副本复测。

**核对结果**　原文件的运行次数为 7 次，计时单位为秒，硬件未说明。副本仍是 7 次，计时单位和硬件都应标为“未说明”。两份文件内容均未改动。

## AI 提示词

> $skill-creator 请在当前练习项目创建 check-method。仅在核对研究方法文件时使用。只读指定文件，按字段、取值、英文原句列出运行次数、计时单位和硬件配置，缺项写“未说明”。只写说明，不生成脚本。

## 参考资料

- [OpenAI，创建与使用 Skill](https://learn.chatgpt.com/docs/build-skills)

---

[上一节](../05-research/21-file-review.md)　·　[返回目录](../index.md)　·　[下一节](../05-research/23-integrity.md)

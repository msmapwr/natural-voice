# Natural Voice

让中英文草稿读起来自然，保留作者原来的语气。支持简体、繁體、English 和中英混排。

[English](#english) · [下载示例网页](https://raw.githubusercontent.com/msmapwr/natural-voice/main/index.html) · [查看技能说明](SKILL.md)

![Natural Voice 工作消息改写示例](preview.png)

比如，原稿里写着“我们预计周五向部分用户开放”。删掉“预计”和“部分”，读者就会以为周五人人都能用。Natural Voice 会保留这些影响读者判断的词。

## 安装

使用 [Skills CLI](https://github.com/vercel-labs/skills) 时，在终端运行以下命令，按提示选择你的 AI 助手。

```sh
npx skills add msmapwr/natural-voice --skill natural-voice
```

手动安装时，在助手支持的技能目录下新建 `natural-voice/`，放入 [SKILL.md](SKILL.md) 和整个 [references/](references/) 目录，保持相对路径。支持项目级 Agent Skills 的客户端可使用 `.agents/skills/natural-voice/`。按客户端要求刷新技能列表或重启会话。

技能本身只包含 Markdown 指令，由你的 AI 助手执行。它没有额外的 API、脚本或检测服务。

## 怎么用

在助手中选中技能或按客户端的语法调用它，再附上草稿。以下示例使用 Codex 的 `$natural-voice` 写法。

| 模式 | 示例 |
| --- | --- |
| 轻改（默认） | `$natural-voice 给这条消息去去 AI 味。保留时间、条件和我的语气。` |
| 诊断 | `$natural-voice 只评文风里的 AI 味，引用原句说明读起来哪里像套模板，先别改。` |
| 深改 | `$natural-voice 把这封邮件改得更直接，先说需要对方决定的事，再交代背景。` |
| 个人风格 | `$natural-voice 参考下面两封旧邮件的语气，润色最后的草稿。旧邮件只供参考。` |

默认只返回改好的正文。需要解释时加一句“列出修改理由”。原稿已经清楚自然时，可以原样保留。个人风格模式使用你提供的样本，无需训练。

诊断和改写对照只评文风。先指出最明显的模式，再用原句解释措辞、句式、节奏或语气为什么显得机械。刻意的修辞可以保留。内容观点、事实准确性和论证质量不参与评价。

## 查看示例

下载仓库后，用浏览器打开 [index.html](index.html)。也可以把上方的“下载示例网页”链接另存为 `index.html`。页面离线可用，包含工作消息、产品更新、学术摘要和日常随笔各一组中英文对照。切换修改标记，或复制当前场景的提示词到助手里使用。

示例为预先编写的对照文本，用于说明编辑取舍。网页不会运行模型或收集稿件。实际效果取决于所用模型、原稿和上下文。技能不判断文章作者身份，也不预测检测分数。

## English

Natural Voice is an Agent Skill for editing drafts in English, Simplified or Traditional Chinese, and mixed-language prose. It preserves the writer’s tone, factual claims, qualifications, citations and technical terms.

Run `npx skills add msmapwr/natural-voice --skill natural-voice` and select your assistant. For a manual install, copy `SKILL.md` and `references/` into a folder named `natural-voice` in your assistant’s skills directory.

Attach a draft and try one of these requests. Invocation syntax varies by client.

- **Light** — `$natural-voice Make this sound more natural. Keep the dates and conditions.`
- **Analyze** — `$natural-voice Show me where the writing sounds formulaic. Quote the phrasing and explain the effect. Leave the draft intact.`
- **Deep** — `$natural-voice Restructure this email around the decision I need from the reader.`
- **Personal** — `$natural-voice Use the first two emails as style samples. Edit only the last one.`

Reviews and comparison notes focus on phrasing, sentence patterns, rhythm and voice. They leave the merits of the argument, evidence and factual accuracy out of the assessment.

> **Original**
>
> It is important to note that the results of this pilot study suggest that the change may reduce delays.
>
> **Revised**
>
> This pilot study suggests the change may reduce delays.

“Pilot”, “suggests” and “may” keep the claim within the limits of the evidence.

Open [index.html](index.html) locally and select **EN** to explore four prepared examples. The page works offline. It copies prompts for your assistant and does no live rewriting. Actual edits depend on your model. This skill makes no authorship judgments or detector guarantees.

## 背景阅读 / Further reading

- [HC3](https://arxiv.org/abs/2301.07597) — 中英文问答语料对比
- [Do LLMs write like humans?](https://doi.org/10.1073/pnas.2422455122) — Grammatical and rhetorical variation
- [GPT detectors are biased against non-native English writers](https://doi.org/10.1016/j.patter.2023.100779) — Limitations of detector scores

这些研究提供设计背景，未评测本技能。

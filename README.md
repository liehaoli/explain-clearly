# Explain Clearly · 讲清楚

让读者看完解释，换个条件也能自己判断。

A small [Agent Skill](https://agentskills.io/specification) for clear explanations in Chinese and English. It asks the agent to check whether the reader could apply the same rule to a new case.

适合解释代码行为、实验结果和业务规则。核心指令都在 [SKILL.md](SKILL.md) 里，无需脚本、依赖包或外部服务。

## 看一个例子

> 甲和乙都做了同一套 100 道题，各答对 70 道。能说甲答对的题，乙也全答对了吗？

**只给结论**

不能。答对的题数相同，不代表答对的是同一批题。

**把关键一步讲出来**

不能。假设甲答对了第 1 到 70 题，乙答对了第 2 到 71 题。乙没答对第 1 题，却多答对了第 71 题，所以两人仍然各答对 70 道。要验证甲答对的题乙是否都答对了，得逐题比较。

**换个条件试试**

如果甲和乙都答对了 100 道，还需要逐题比较吗？不用。这套题一共只有 100 道，两个人都答对了所有题。

## 使用

在支持 Agent Skills 的工具中，将本仓库放到工具可发现的技能目录下，保留文件夹名 `explain-clearly`。例如，在项目根目录执行以下命令，将它放入项目的 `.agents/skills/` 目录。

```sh
git clone https://github.com/liehaoli/explain-clearly.git .agents/skills/explain-clearly
```

如果工具支持用 `$` 点名调用，可以这样提问。

```text
$explain-clearly 给刚接手这个项目的同事解释一下，为什么修改配置后要重启服务才生效。
```

也可以直接复制 [SKILL.md](SKILL.md) 中第二条 `---` 分隔线之后的正文，作为写作指令使用。

## 设计思路

- **先回答问题。** 把会改变判断的前提和例外放在结论旁边。
- **补上关键一步。** 解释执行过程时展示状态如何变化，比较两个方法时让它们处理同一个例子。
- **换个条件自检。** 假设读者只能看到这段回答。改变一个条件后，读者能否判断结果会不会变？如果还得猜，就补上缺失的规则。简单问题直接回答。

## 参考来源与致谢

### 文章与研究

- [微信公众号原文](https://mp.weixin.qq.com/s/sHoHFock_OZHu-BL1wgk5A) 是这个项目的起点。文章讨论了为什么语法正确的回答仍然读着费劲，以及哪些看似可省的词能帮助读者理解句子。
- Thomas Hikaru Clark、Matias B. Martin、Kyle Mahowald（2026），[Why is AI-generated language so hard to understand?](https://arxiv.org/abs/2610.29162)。论文对名词堆叠、长距离依存、生僻搭配和关系词省略等现象的分析，启发了本项目的句子改写规则。

论文研究的是英文文本中的语言现象，没有直接测量读者的理解准确率。中文适配和“换个条件自检”是本项目的设计选择。这个项目独立于论文作者，尚未通过真人对照实验验证。

### 指令设计与写作规则

| 参考项目 | 借鉴或比较的内容 |
| --- | --- |
| [Andrej Karpathy · autoresearch / program.md](https://github.com/karpathy/autoresearch/blob/master/program.md) | 用简短指令写清目标、边界和判断标准。 |
| [EurekaZang · Reader-Friendly Writing](https://github.com/EurekaZang/humanized-writing-skills/blob/main/skills/reader-friendly-writing/SKILL.md) | 把论文中的句法现象转化为改写动作，保留准确的技术术语。 |
| [dongshuyan · Clear Communication](https://github.com/dongshuyan/compass-skills/tree/main/skills/clear-communication) | 从读者需要做的判断出发，检查开头和相邻段落之间的逻辑。 |
| [AmsonntagChow · 说人话](https://github.com/AmsonntagChow/shuo-ren-hua/blob/main/SKILL.md) | 同一个概念始终使用同一个词，减少指代歧义。 |
| [blader · Humanizer](https://github.com/blader/humanizer/blob/main/SKILL.md) | 改写时保留事实和确定程度，区分尝试与结果、相关与因果。 |
| [hardikpandya · Stop Slop](https://github.com/hardikpandya/stop-slop) | 对照其去除套话和模板表达的做法。本项目没有采用固定禁词表。 |

## 许可证

[MIT](LICENSE) © 2026 liehaoli

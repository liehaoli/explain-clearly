# Explain Clearly · 讲清楚

让 AI 把概念和规则讲清楚。保留关键条件，省去多余解释。支持中文和英文。

## 同一个问题，两种回答

> 天气预报说，最近连续 3 天的平均气温是用“滑动窗口”算出来的。什么叫滑动窗口？

**使用 Explain Clearly · 123 个字符**

> “滑动窗口”就是每次选取一段连续的数据来计算，下一次计算时，把选取的范围往后移。
>
> 在这条天气预报里，“窗口”是最近 3 天，每天往后“滑动”一天。比如，周三算的是周一到周三的平均气温。到了周四，去掉周一的气温，加入周四的气温，再算周二到周四的平均气温。

<details>
<summary>对比默认回答 · 212 个字符</summary>

> 把日历想成一排格子，拿一个刚好能框住 3 天的小框套在上面。**每天把框往右挪一格，只算框里这 3 天的平均气温。** 这就是“滑动窗口”。
>
> 假设周一到周四的日平均气温依次是 18℃、21℃、24℃、27℃。
>
> - 到周三，框住周一、周二、周三，平均气温是（18＋21＋24）÷ 3＝21℃。
> - 到周四，框住周二、周三、周四，平均气温是（21＋24＋27）÷ 3＝24℃。
>
> 你看，周一移出了框，周四进了框，周二和周三还在。这样，每过一天就能得到一个新的三天平均值。

</details>

同一模型在两个独立会话中的回答原文。第一种在问题前加入了 [SKILL.md](SKILL.md) 的正文。均未限字，计数不含空白和排版标记。

## 安装与使用

按所用工具选择一条安装命令。

**Codex**

```sh
git clone https://github.com/liehaoli/explain-clearly.git ~/.agents/skills/explain-clearly
```

`$explain-clearly 同步和备份有什么区别？`

**Claude Code**

```sh
git clone https://github.com/liehaoli/explain-clearly.git ~/.claude/skills/explain-clearly
```

`/explain-clearly 同步和备份有什么区别？`

## 参考来源

[微信原文](https://mp.weixin.qq.com/s/sHoHFock_OZHu-BL1wgk5A)和 Clark 等人的论文 [Why is AI-generated language so hard to understand?](https://arxiv.org/abs/2610.29162) 启发了句子改写规则。论文研究的是英语。中文适配和“换个条件自检”是本项目的设计。

指令写法参考了 [Karpathy 的 program.md](https://github.com/karpathy/autoresearch/blob/master/program.md)。相关写作项目包括 [Reader-Friendly Writing](https://github.com/EurekaZang/humanized-writing-skills/blob/main/skills/reader-friendly-writing/SKILL.md)、[Clear Communication](https://github.com/dongshuyan/compass-skills/blob/master/skills/clear-communication/SKILL.md)、[说人话](https://github.com/AmsonntagChow/shuo-ren-hua/blob/main/SKILL.md)、[Humanizer](https://github.com/blader/humanizer/blob/main/SKILL.md) 和 [Stop Slop](https://github.com/hardikpandya/stop-slop)。

[MIT](LICENSE) © 2026 Liehao Li

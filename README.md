# Storytelling

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-2563eb)](LICENSE)

**治好 AI 默认写“因为 A、所以 B、此外 C”上帝视角流水账的叙事发动机——把预期落差、转折阻碍和悬念诱饵还给文字，让人情不自禁往下看。**

> 作者：阿祖不看 TVC（小红书同名）· [demyth.info](https://demyth.info) · [Lawyif@163.com](mailto:Lawyif@163.com)

---

<p align="center">
  <a href="https://demyth.info/skills/#storytelling" title="在 Planner's Desk 展厅查看完整说明与安装">
    <img src="https://demyth.info/skills/media/storytelling-preview-v1.webp" alt="Storytelling 产品交互演示：把平铺事实，拉出叙事张力" width="100%" />
  </a>
</p>

<p align="center">
  <em>把平铺事实，拉出叙事张力：鸿沟建立 · 因果咬合 · 悬念推进 · <a href="https://demyth.info/skills/#storytelling">在 Planner's Desk 展厅查看完整说明与安装 ↗</a></em>
</p>

## 一句话看懂：它帮你做什么

大模型默认是一台“全知上帝视角的说明文机器”：第一段就把结论剧透干净，后面再用“第一、此外、与此同时、值得注意的是”把事按分类摆平。读者扫两眼就关掉了，因为**前面没有任何未知，后面也就没有任何期待**。

**Storytelling** 不教 AI 堆砌华丽形容词，而是用 5 个叙事杠杆把静态说明变成让人想追问下去的叙事推进：

```text
平铺直叙的底稿 / 演讲稿 / 案例素材
  → 1. 制造鸿沟：按计划走却撞墙反弹，用意外落差替代流水账
  → 2. 因果咬合：砍掉“此外 / 另外”，让每一段成为上一段的直接后果或打断
  → 3. 留出诱饵：不在开头提前交底，始终在前方留一块非补齐不可的拼图
  → 4. 点出赌注与顿悟：写清真实代价（绝不强行煽情），在高潮处点透底层规律
```

| 常见 AI 说明文写法（上帝视角） | Storytelling 叙事改写（受限时间流视角） |
| --- | --- |
| “XX 品牌最初业绩不佳。**此外**，他们也面临渠道问题。**后来事实证明**，改做会员体系带来了成功，**因此**建议大家学习会员运营。” | “2023 年旺季打五折，流量却比去年少了一半——所有人都以为是投放没买够，**于是**加倍投流，**但**复购率反而跌破盈亏线。问题不在贵，而在一个被所有人忽略的习惯……” |

---

## 什么时候选我 vs 选别的 Skill

| 你的当下需求 | 用哪个 Skill | 分工 |
| --- | --- | --- |
| 演讲稿、深度案例文章、比稿前情铺陈、需要拉动注意力的视频故事线 | **本 Skill (`storytelling`)** | 专注重构跨段落推进顺序、破局前铺垫与高潮反思节奏 |
| 要放上 PPT 屏幕的单页标题、证据卡片与 3 秒扫读句子 | [`slide-copy`](https://github.com/thePlannerIvan/slide-copy) | 我管宏观叙事推进怎么抓人；页面文案排版和句子规范归 `slide-copy` |
| 有了整案材料要展开完整 PPT 逐页正文、配图并核查数字 | [`planners-bypage`](https://github.com/thePlannerIvan/planners-bypage) | 逐页正稿产出、核查与交付归 `bypage` |
| 只需要把三秒能看完的数据快报写清楚，或对成稿校对错别字 | [`editor`](https://github.com/thePlannerIvan/editor) | 数据快报别强行加戏；已有成稿查错字校对直接用 `editor` |

---

## 30 秒上手与安装

### 方式一：通用 Agent 平台（Claude Code / Codex / Antigravity / Cursor，零插件即用）

**安装提示词（直接发给你的 Agent）**：

```text
请帮我安装 storytelling Skill：使用 npx skills add 安装 https://github.com/thePlannerIvan/storytelling。
```

或自己手动在终端运行（纯文本叙事规范，**零脚本与第三方依赖**，开箱即用）：

```bash
npx skills add https://github.com/thePlannerIvan/storytelling --skill storytelling -y
```

### 方式二：DSH（DeepSeek Harness 桌面端）用户

如果你使用 DeepSeek Harness（DSH），可以通过一键安装器 [Planners Form](https://github.com/thePlannerIvan/planners-form) 在设置页勾选安装 `storytelling`（或随 `planners-proposal` / `planners-bypage` 一并装好）；本 Skill 为纯文本叙事规范，不依赖任何侧栏插件。

### 装完怎么对 AI 开口？（直接复制）

```text
用 $storytelling 重构这份案例拆解/演讲底稿的推进结构：
事实和数字一条都不许编造或改动，去掉开头的上帝视角总结和“此外/另外”，用预期落差与因果咬合重新编排段落顺序。
```

---

<details>
<summary>开发者说明：五大叙事杠杆、目录结构与使用边界（普通用户可忽略）</summary>

### 五大叙事杠杆与剪枝边界

1. **鸿沟（The Gap）**：预期行为与现实反弹之间的落差；
2. **因果咬合（Therefore / But）**：用因果顺接或反折打断取代平行并列；
3. **信息盲区与诱饵（The Bait）**：延后关键拼图揭晓，维持读者追问；
4. **赌注（Stakes · 慎用）**：点出真实的窗口期成本或不可逆代价；
5. **顿悟反思（Reflection）**：在破局高潮处点透背后的规律。

*(边界：不需要叙事拉力的纯操作说明或三秒数据快报，应主动保持克制、不强加戏。)*

### 目录结构

```text
storytelling/
├── SKILL.md                   # 说明文 vs 叙事对比、5 大杠杆、节奏控制与剪枝准则
└── agents/openai.yaml         # 界面与调度元数据
```

*(纯文本规范 Skill，无本地运行脚本与外部测试依赖。)*

</details>

---

## 品牌边界、开源协议与商业合作

- **许可协议**：以 [AGPL-3.0-only](LICENSE) 发布，可商业使用；修改版或通过网络提供的服务须公开对应源码。
- **署名边界**：出处保留于 [NOTICE](NOTICE)，默认不进入客户最终交付物；商标边界见 [TRADEMARK.md](TRADEMARK.md)。
- **商业合作**：演讲与方案叙事体系搭建、企业内容培训或闭源授权，请联系 `Lawyif@163.com` 或访问 [demyth.info](https://demyth.info)，详见 [COMMERCIAL.md](COMMERCIAL.md)。

## 相关项目

- [Slide Copy](https://github.com/thePlannerIvan/slide-copy) —— 商业幻灯片原生标题链与页面文案规范
- [Planners Proposal](https://github.com/thePlannerIvan/planners-proposal) —— 商业提案主线（Storyline）共创与审阅协议
- [Editor](https://github.com/thePlannerIvan/editor) —— 中文文章三层校对与风格记忆 Skill

## English Summary

Storytelling upgrades flat, omniscient AI prose into narrative-driven communication. By applying five core levers—expectations vs. reality gaps, Therefore/But causal chaining, forward baits, real stakes, and climactic reflection—it turns static reports, speeches, and case studies into gripping stories without fabricating facts.

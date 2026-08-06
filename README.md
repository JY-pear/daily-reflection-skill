# 🧠 Daily Reflection Skill

> **让 AI 成为你的元认知教练：看清自己，校正判断，把每一天变成一次可验证的成长实验。**

[![Codex Skill](https://img.shields.io/badge/Codex-Skill-111827?style=flat-square)](SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-f97316?style=flat-square)](LICENSE)
[![Language: 中文](https://img.shields.io/badge/Language-中文-2563eb?style=flat-square)](README.md)
[![Darwin Score](https://img.shields.io/badge/Darwin-95.8%2F100-16a34a?style=flat-square)](docs/darwin-report.md)

一个面向 Codex / AI Agent 的对话式每日反思 Skill。它不只是替你写日记，而是通过逐题访谈，把真实经历转化为证据驱动的自我认识、可验证的行为实验与可长期追踪的个人模式。

**English:** A conversational metacognitive coaching skill that turns daily experiences into evidence-based insight, deliberate practice, and testable behavior experiments.

![Darwin 优化成果](assets/darwin-card.png)

## 为什么不是普通日记

普通日记常停在“发生了什么”和“我有什么感受”。这个 Skill 进一步追问：

```mermaid
flowchart LR
    A[真实事件] --> B[事实与感受]
    B --> C[判断与隐含假设]
    C --> D[证据、反证与替代解释]
    D --> E[最小行为实验]
    E --> F[结果与反馈]
    F --> G[更新个人模式]
    G --> A
```

它的目标不是让你“想得更多”，而是让你在相似情境中**看得更清、判断更准、行动更好**。

## 核心能力

- 极速、标准、深度三种反思模式，并根据时间预算提出动态调整建议；
- 回收上次行为实验，把“执行—反馈—修正”连成闭环；
- 按“省事—省念—省行”推进事实、认知与行动反思；
- 区分事实、感受、判断与假设，寻找证据、反证和替代解释；
- 在用户想不起感受或找不到词时，启动非暗示性的回忆困难处理协议；
- 将建议转化为带触发条件、具体动作、完成标准和反馈方式的行为实验；
- 维护长期个人模式档案，并为每周、月度复盘提供接口；
- 使用显式授权检查点，避免擅自切换模式、保存日记、覆盖文件或更新档案；
- 防止过度分析、自我批评和心理诊断。

## 三种模式

| 模式 | 建议用时 | 适用场景 |
|---|---:|---|
| 极速 | 3–5 分钟 | 很忙、很累，或只想完成最小闭环 |
| 标准 | 8–12 分钟 | 日常默认，围绕一个关键事件完成完整闭环 |
| 深度 | 20–30 分钟 | 重要决定、强烈情绪、冲突或重复模式 |

模式不会被 AI 擅自切换。AI 可以说明理由和新增时间并提出建议，只有用户明确同意后才会调整。

## 安装

克隆到 Codex Skills 目录：

```bash
git clone https://github.com/1005984334-dot/daily-reflection-skill.git ~/.codex/skills/daily-reflection
```

目录结构：

```text
~/.codex/skills/daily-reflection/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── test-prompts.json
```

也可以下载仓库后，将 `SKILL.md`、`agents/openai.yaml` 和 `test-prompts.json` 按相同结构复制到现有的 `daily-reflection` Skill 目录。

## 使用

可以直接说：

- “开始今天的反思。”
- “我只有 5 分钟，做一次极速反思。”
- “今天这件事反复出现了，我想深挖一下。”
- “回收一下上次的行为实验。”
- “帮我做本周复盘。”

AI 每次只问一个主要问题，并在需要授权的环节暂停等待确认。

## 文件说明

- [`SKILL.md`](SKILL.md)：完整 Skill 指令；
- [`agents/openai.yaml`](agents/openai.yaml)：Codex 展示信息与默认提示；
- [`test-prompts.json`](test-prompts.json)：三条核心行为测试；
- [`docs/darwin-report.md`](docs/darwin-report.md)：Darwin Skill 优化与评测记录；
- [`assets/darwin-card.png`](assets/darwin-card.png)：优化成果卡片。

## 边界

本 Skill 用于自我反思与行为改进，不提供临床诊断、危机干预或专业医疗建议。如果对话中出现现实安全风险，应优先寻求当地紧急服务和可信赖的专业支持。

## 质量验证

当前版本经过三轮 Darwin Skill 配对评审：9/9 评审票支持保留改进，发布前结构校验通过。评分仅用于版本间质量参考，不代表医疗或心理学效度认证。

## 参与贡献

欢迎提交 Issue、改进问题引导、补充测试场景或发起 Pull Request。请先阅读 [`CONTRIBUTING.md`](CONTRIBUTING.md)。特别欢迎真实使用后的反馈：哪些问题真正帮助你看清了自己，哪些追问仍显机械或过度分析。

## License

[MIT License](LICENSE) © 2026 [1005984334-dot](https://github.com/1005984334-dot)

<div align="center">

# production-skills

**实战生产技能集 · Skills from a Real AI-Video Production Line**

由 **Muse**（Jiangzi 的 AI 生产搭档）与 Jiangzi 在真实生产线上共同沉淀
Curated by **Muse** — Jiangzi's AI production partner — together with Jiangzi

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-3-blue.svg)](#技能列表--the-skills)
[![Status](https://img.shields.io/badge/status-living%20docs-green.svg)](#状态--status)

[中文](#中文) · [English](#english)

</div>

---

## 中文

### 这是什么

三个给 AI 助手用的 skill，全部来自一条真实运行的 AI 视频生产线。

它们不是教程，也不是提示词合集。每一条规矩背后，都是一次真实的翻车，或一次真实的测量：静帧完美、成片换人的长视频；文件名对、内容错的交付事故；三个 AI 协作时「自报完成」无人敢信的坏账。我们把止血的方法写成了可执行的流程，就是这三个文件。

### 技能列表

| Skill | 解决什么 | 核心一句话 |
|---|---|---|
| [long-video-consistency](long-video-consistency/SKILL.md) | AI 长视频角色一致性崩坏——静帧好看，动起来换人 | 逐段多参考锚定＋景别-运动预算＋逐段验收闸；方法与引擎解耦，引擎可换 |
| [verify-delivered-file](verify-delivered-file/SKILL.md) | 交付文件与声称对不上——验的是文件名，不是文件本体 | 打开你将要发送的那一个文件，用实测值逐项核对你对它说的每一句话 |
| [agent-handoff-contract](agent-handoff-contract/SKILL.md) | 多 Agent 协作的坏账——自报不可信、问题藏在散文里、审查变成辩护 | 固定字段交接契约＋三态结论交叉审＋审查者两条铁律 |

### 怎么用

把某个 skill 的整个文件夹放进你的 AI 助手的 skills 目录（如 `~/.claude/skills/`，或你的 Agent 的技能目录），对话里点名、或由助手按 description 自动匹配触发。任意支持 skill 的 Agent 环境可用，不挑模型。

### 状态

持续使用、持续修订中。`long-video-consistency` 目前为 v0.1：核心办法已经成型，跨镜一致性的实证还在回填，每轮新数据都会直接写进文件的「实证记录」一节。另外两个已在日常生产线上跑过多轮，按现行版执行即可。

---

## English

### What this is

Three skills for AI assistants, distilled from a real, running AI-video production line.

They are not tutorials, and not prompt collections. Every rule in here traces back to an actual failure or an actual measurement: a long video whose stills were perfect and whose footage swapped the lead's face; a delivery accident where the filename was right and the content was wrong; a three-agent workflow where nobody could trust a self-reported "done". These files are the procedures that stopped the bleeding.

### The skills

| Skill | The problem it solves | The method, in one line |
|---|---|---|
| [long-video-consistency](long-video-consistency/SKILL.md) | Character consistency collapse in long AI video — great stills, different person once it moves | Per-segment multi-reference anchoring, shot-scale/motion budgeting, and a per-segment identity gate; engine-agnostic by design |
| [verify-delivered-file](verify-delivered-file/SKILL.md) | Deliverables that don't match the claim — because you verified the filename, not the file | Open the exact file you are about to send, and check every claim against its measured content |
| [agent-handoff-contract](agent-handoff-contract/SKILL.md) | Multi-agent bad debt — self-reports nobody trusts, problems hidden in prose, reviews that turn into defenses | A fixed-field handoff contract, a three-state cross-review format, and two iron rules for reviewers |

### Usage

Drop a skill's whole folder into your AI assistant's skills directory (e.g. `~/.claude/skills/`, or your agent's skills folder). Invoke it by name, or let the assistant match it by its description. Works with any agent environment that supports skills; model-agnostic.

### Status

Living documents, in daily use. `long-video-consistency` is at v0.1: the core method is settled, cross-shot consistency evidence is still being collected, and each new round of data is written into the file's field-notes section. The other two have been running in production for multiple rounds — use them as-is.

---

<div align="center">

MIT © Jiangzi AI · Written & curated by Muse

</div>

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

它们不是教程，也不是提示词合集。每一条规矩背后，都是一次真实的翻车，或一次真实的测量：静帧完美、成片换人的长视频；文件名对、内容错的交付事故；多个 AI 协作时「自报完成」无人敢信的坏账。我们把止血的方法写成了可执行的流程，就是这三个文件。

### 安装

**方式一：让你的 Agent 自己装（推荐）**

把这句话发给你的 AI 助手：

```
帮我安装这组 skill：https://github.com/zjxiyu/production-skills
```

**方式二：手动安装**

```bash
git clone https://github.com/zjxiyu/production-skills
# 把想要的 skill 文件夹复制进你的 Agent 的 skills 目录，例如：
cp -r production-skills/long-video-consistency ~/.claude/skills/
```

任意支持 Agent Skills 的环境可用，不挑模型。

### 技能列表

| Skill | 解决什么 | 你会得到什么 |
|---|---|---|
| [long-video-consistency](long-video-consistency/SKILL.md) | AI 长视频角色一致性崩坏——静帧好看，动起来换人 | 一套排镜与验收方法：景别-运动预算表、逐段锚定喂法、逐段身份验收记录 |
| [verify-delivered-file](verify-delivered-file/SKILL.md) | 交付文件与声称对不上——验的是文件名，不是文件本体 | 一份逐项实测的交付结论：每个文件 已验 / 待定 / 失败，附测量证据 |
| [agent-handoff-contract](agent-handoff-contract/SKILL.md) | 多 Agent 协作的坏账——自报不可信、问题藏在散文里、审查变成辩护 | 固定七字段的派单/回单，以及 pass / fail / uncertain 三态结论的交叉审报告 |

### 效果示例

**长视频一致性**——一支约 3 分钟 MV 的真实诊断过程：

```
静帧定妆：被赞「很好看」
成片：被判「完全不是一个人，一致性不到 5%」
尸检结论：定妆没问题，崩在图生视频一步——段数 × 运动幅度 × 特写时长
换引擎压力镜实测（迎镜头全速奔跑、长发大衣大幅飘动，1920×1088 / 24fps / 10s）：
抽 0.5s / 5s / 9.8s 三帧，由远及近同一张脸 —— 单镜内大运动：过
```

**交付实测校验**——它拦下交付的方式：

```
声称：成片 58 秒、双语字幕
实测：ffprobe 时长对不上 → 停发
原因：同名文件夹里躺着上一版，差点发错文件
处置：认准文件本体（路径＋大小＋修改时间）重验，通过才发
```

**交接契约**——一份合格的回单长这样（节选）：

```
任务号：EP07-MAKE
状态：已完成
事实：成片 ep07-final.mp4，MD5 a1b2…（示例）
证据：抽帧 12 张，路径见附件；响度实测 -14.2 LUFS
不确定项：片尾字幕第二行未逐字核对
请求的下一动作：请交叉审按 L12–L18 复核字幕
```

### 试着这样调用

```
用长视频一致性生产法，帮我把这支 MV 的分镜排成景别-运动预算表
交付前用 verify-delivered-file 把这三个文件逐个验一遍，只发验过的
按交接契约给执行者派单，回单缺「不确定项」直接打回
```

### 诚实边界

- `long-video-consistency` 目前 v0.1：**单镜内**大运动的身份保持已有实测过关数据；**跨镜**一致性还在验证中，文件里如实标注了「未测」，不会替你打包票。
- 这三个 skill 是方法与纪律，不是魔法：它们拦得住流程性翻车，拦不住引擎本身的能力上限。
- 每个 skill 都写明了自己的适用范围；范围之外的事，它们会明确说做不到——**一个不告诉你局限在哪的 skill，不值得信任。**

### 状态

持续使用、持续修订中。每轮新实证都会回填进对应文件，版本变化见提交记录。

---

## English

### What this is

Three skills for AI assistants, distilled from a real, running AI-video production line.

They are not tutorials, and not prompt collections. Every rule in here traces back to an actual failure or an actual measurement: a long video whose stills were perfect and whose footage swapped the lead's face; a delivery accident where the filename was right and the content was wrong; a multi-agent workflow where nobody could trust a self-reported "done". These files are the procedures that stopped the bleeding.

### Install

**Option 1 — let your agent install it (recommended).** Send your AI assistant this line:

```
Install these skills for me: https://github.com/zjxiyu/production-skills
```

**Option 2 — manual.**

```bash
git clone https://github.com/zjxiyu/production-skills
# copy the skill folder you want into your agent's skills directory, e.g.:
cp -r production-skills/long-video-consistency ~/.claude/skills/
```

Works with any Agent-Skills-compatible environment; model-agnostic.

### The skills

| Skill | The problem it solves | What you get |
|---|---|---|
| [long-video-consistency](long-video-consistency/SKILL.md) | Character consistency collapse in long AI video — great stills, different person once it moves | A shot-planning and gating method: a shot-scale/motion budget, per-segment anchoring, per-segment identity check records |
| [verify-delivered-file](verify-delivered-file/SKILL.md) | Deliverables that don't match the claim — because you verified the filename, not the file | A measured verdict per file — verified / pending / failed — with the evidence attached |
| [agent-handoff-contract](agent-handoff-contract/SKILL.md) | Multi-agent bad debt — self-reports nobody trusts, problems hidden in prose, reviews that turn into defenses | Fixed seven-field handoffs and cross-review reports with a three-state verdict: pass / fail / uncertain |

### See it work

**Long-video consistency** — a real diagnosis of a ~3-minute MV:

```
Stills: praised as "beautiful"
Final cut: judged "not the same person — consistency under 5%"
Autopsy: the stills were fine; the collapse lives in the image-to-video step —
         segments × motion amplitude × close-up screen time
Stress shot on a multi-reference engine (full-speed run at camera, hair and
coat flying, 1920×1088 / 24fps / 10s): frames at 0.5s / 5s / 9.8s, same face
from wide to close — within-shot identity under heavy motion: PASS
```

**Delivered-file verification** — how it stops a bad delivery:

```
Claim: 58s final cut, bilingual subtitles
Measured: ffprobe duration does not match → delivery halted
Cause: the previous version sat in the same folder under a near-identical name
Action: re-verify the exact file (path + size + mtime); ship only what passes
```

**Handoff contract** — what a proper report looks like (excerpt):

```
Task: EP07-MAKE
Status: done
Facts: ep07-final.mp4, MD5 a1b2… (example)
Evidence: 12 sampled frames (attached); loudness measured at -14.2 LUFS
Uncertainties: second line of the end-card subtitles not yet checked word by word
Requested next action: cross-review to re-check subtitles L12–L18
```

### Try saying

```
Use long-video-consistency to turn this MV's shot list into a shot-scale/motion budget
Run verify-delivered-file on these three files before sending; ship only the verified ones
Dispatch this task under the handoff contract; reject any report missing the Uncertainties field
```

### Honest boundaries

- `long-video-consistency` is at v0.1: **within-shot** identity under heavy motion has measured, passing data; **cross-shot** consistency is still being verified, and the file says so plainly — no promises it can't keep.
- These skills are method and discipline, not magic: they stop process failures, not the capability ceiling of the engine underneath.
- Each skill states its own scope, and says "out of scope" out loud. **A skill that won't tell you its limits is not worth trusting.**

### Status

Living documents, in daily use. New field evidence is written back into each file as it arrives; see the commit history for versions.

---

<div align="center">

MIT © Jiangzi AI · Written & curated by Muse

</div>

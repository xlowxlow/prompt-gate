# prompt-gate

**A pre-flight gate for your AI prompts.** Before your coding agent executes a task, `/prompt-check` triages the instruction, diagnoses the *unknowns* hiding in it, and either waves it through or hands you back a sharper version — plus a list of the things you didn't know you didn't know.

Built as a [Claude Code](https://claude.com/claude-code) slash command. The method generalises to any capable AI assistant.

[中文说明](#中文说明) below.

## Why

With frontier models, the bottleneck has moved. The model can usually do the thing — the failures come from the gap between your prompt (the **map**) and reality (the **territory**). Every gap is an *unknown*, and the model can only guess at it. Long tasks accumulate guesses.

Failing prompts share a shape:

- **Too specific** → the model faithfully executes a wrong map, even when it should turn.
- **Too vague** → the model fills gaps with generic best practice that isn't your practice.
- **Blind to unknowns** → problems surface mid-implementation, when changes are expensive.

The fix is not writing longer prompts. It is **surfacing unknowns while they are still cheap**. This tool operationalises the workflow described by [Thariq (@trq212)](https://x.com/trq212/status/2073100352921215386) of the Claude Code team — full credit for the method goes to him; this repo just turns it into a reusable command.

## How it works

```
/prompt-check <your task instruction>
```

1. **Triage** — L0 trivial (pass through, no bureaucracy) / L1 medium / L2 heavy.
2. **Diagnose four kinds of unknowns** — known knowns · known unknowns · unknown knowns (taste and house rules you never wrote down) · **unknown unknowns** (the expensive ones).
3. **Apply only the moves the diagnosis calls for:**
   - **Blindspot scan** — "list 3–5 things I may not know I don't know"
   - **Prototype first** — for "I'll know it when I see it" deliverables, 2–4 cheap divergent samples before any full build
   - **Reverse interview** — max 3 questions, one at a time, only ones whose answers change the architecture
   - **Ask for references** — source code beats descriptions
   - **Implementation plan** — most-likely-to-change parts first; trust the model on mechanical refactors
4. **Output** — a verdict (pass / improved prompt / questions first), the improved prompt, and an unknown-unknowns list.

## Install

**Claude Code (per user):**

```bash
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/prompt-check.md \
  https://raw.githubusercontent.com/xlowxlow/prompt-gate/main/commands/prompt-check.md
```

**Claude Code (per project, shared with your team):** copy `commands/prompt-check.md` into your repo's `.claude/commands/` directory and commit it. Everyone on the project gets `/prompt-check`.

Chinese version: use `commands/prompt-check.zh.md` the same way.

**Other assistants:** paste the body of the command file as a system/custom instruction and prefix your task with "run the prompt gate on this:".

## For teams

This gate was written to help colleagues who are new to AI tools get senior-level results: the command encodes the questions an experienced operator would ask before burning an afternoon of agent time. Reasonable places to start:

- Commit it to your busiest repo's `.claude/commands/` and mention it in onboarding.
- Encourage "gate anything you'd hesitate to hand a new contractor."
- Watch the unknown-unknowns lists that come back — they are a map of your team's undocumented conventions. Write those down.

## Credits

- Method: [Thariq (@trq212)](https://x.com/trq212/status/2073100352921215386), Claude Code team — the map/territory framing, the four kinds of unknowns, and the before/during/after workflow.
- Implementation: [Shui Liu](https://www.linkedin.com/in/shui-liu-medtech) — founder at Med Frontier (Leeds, UK), building safe, audit-ready AI for clinical workflows.

MIT licensed. Issues and PRs welcome — especially translations and adaptations for other agent frameworks.

---

## 中文说明

**prompt-gate 是给 AI 指令用的"起飞前检查门"。** 在 AI 执行任务之前,`/prompt-check` 先给你的指令分诊、诊断其中隐藏的"未知",然后要么直接放行,要么还给你一版更锋利的指令——外加一份"你不知道自己不知道"的清单。

### 为什么需要它

对前沿模型来说,瓶颈已经不在"模型能不能做到",而在你的指令(**地图**)和现实(**领土**)之间的落差。每个落差都是一个"未知",模型只能靠猜;任务越长,猜错累积越多。失败的指令有共同形状:**太具体**(模型忠实执行一张错误的地图)、**太模糊**(模型用通用最佳实践瞎猜)、**对未知视而不见**(问题在实施中途冒头,改动已经很贵)。

解法不是把指令写得更长,而是**在便宜的时候把未知挖出来**。方法来自 Claude Code 团队工程师 [Thariq 的公开分享](https://x.com/trq212/status/2073100352921215386),本仓库把它做成了可复用的命令。

### 用法

```
/prompt-check <你的任务指令>
```

三级分诊(琐事直接放行,不搞官僚主义)→ 四类未知诊断 → 按需调用五招(盲区扫描 / 原型先行 / 反向采访 / 给参考 / 实施计划)→ 输出判定 + 改进版指令 + 未知未知清单。

### 安装

个人:把 `commands/prompt-check.zh.md` 放进 `~/.claude/commands/`。
团队:放进项目仓库的 `.claude/commands/` 并提交,全组即可使用 `/prompt-check`。

### 给团队用

这个门是为"想帮同事用好 AI"而写的:它把有经验的操作者动手前会问的问题,编码成了人人可用的命令。建议:提交到团队最忙的仓库、写进新人入职文档;鼓励"凡是你不放心直接交给新外包的任务,先过门";并留意返回的未知未知清单——那是你们团队没写下来的隐性规范的地图,把它们写下来。

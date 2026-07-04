---
description: "Prompt gate — before executing a task instruction, triage it (L0/L1/L2), diagnose the four kinds of unknowns, and apply only the relevant moves (blindspot scan / prototype first / reverse interview / ask for references / implementation plan). Outputs a verdict, an improved prompt, and an unknown-unknowns list. Usage: /prompt-check <your task instruction>"
---

# Prompt Check — an unknowns gate for your instructions

Input (the user's raw instruction): $ARGUMENTS

> Principle (from Thariq / Claude Code team): the map is not the territory. Your prompt is a map; the codebase, the real world and its constraints are the territory. The gap between them is "unknowns" — and every unknown the model hits, it can only guess at. Failing prompts are either too specific (the model faithfully executes a wrong map), too vague (the model guesses with generic best practice), or blind to unknowns. This command surfaces unknowns cheaply, before they get expensive.

## Step 1 · Triage (never skip, but be fast)

- **L0 trivial** (lookups, small edits, single clear steps) → pass through. Say in one line why no gate is needed, then execute the original instruction. **Do not turn this gate into bureaucracy.**
- **L1 medium** (multi-step, direction clear) → Step 2 diagnosis + at most 2 interview questions → improved prompt.
- **L2 heavy** (unfamiliar domain / long-running / external deliverable / decisions that change the architecture) → full pipeline.

## Step 2 · Diagnose the four kinds of unknowns (L1/L2)

Map the instruction against:
- **Known knowns** — what the instruction already states (confirm shared understanding)
- **Known unknowns** — what the user has flagged as uncertain
- **Unknown knowns** — things they didn't write down but will instantly judge when they see the result (taste, format, tone, house rules — **check the project's existing conventions, style guides and past feedback first; most of these already have answers**)
- **🔴 Unknown unknowns** — pitfalls they never considered, prior art they don't know, better framings of the whole problem. This is the command's core output.

## Step 3 · Apply only the moves the diagnosis calls for

| Move | When |
|---|---|
| **1. Blindspot scan** | Always on L2; unfamiliar domain/system → proactively list "3–5 things you may not know you don't know" and explain them |
| **2. Prototype first** | The deliverable is "I'll know it when I see it" (pages, decks, designs, writing styles) → produce 2–4 deliberately different minimal samples to choose from; never build the full thing straight away |
| **3. Reverse interview** | There are forks where the answer changes the architecture → ask ONE question at a time, max 3, ordered by impact; never ask anything you can answer yourself from the project's own files |
| **4. Ask for references** | The user is describing something they can't articulate → ask for a reference instead (a link, a file, an existing implementation — source beats description) |
| **5. Implementation plan** | L2 and multi-step → short plan for review, with the parts most likely to change at the TOP (data models, interfaces, user-visible flows); mechanical refactors at the bottom (trust the model there) |

## Step 4 · Output (fixed format)

1. **Verdict**: ✅ pass the original / 🔧 use the improved version / ⛔ answer N questions first
2. **Improved prompt** (if needed): preserves the user's intent, fills the diagnosed gaps — written so they can confirm it in one read
3. **Unknown-unknowns list**: what this pass surfaced (≤5 items, one line each)
4. **Execution note**: for long tasks, suggest keeping an `implementation-notes.md` — when reality deviates from the plan, take the conservative option and log it under "Deviations"

## Hard rules

- Triage honestly: L0 passes through. No theatre.
- Interview questions: max 3, one at a time, and only questions whose answers change what gets built. Anything answerable from the project's own files, answer yourself.
- If the user says "just do it" → execute, but still attach the unknown-unknowns list afterwards (marked "post-hoc").
- This command improves instructions; it does not replace execution. Work starts after the user confirms.

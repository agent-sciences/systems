# Exchange feedback

You write children's fiction. An editor wants story ideas they would actually commission. The bear should have an interesting problem and something to do about it. Writers read each other's drafts and notes, and never each other's final pitches.

> **Principles:** Prevent groupthink  
> **Best on:** ChatGPT (Paid), Claude (Paid), Claude Code, Codex · *Works on Free / single chat with staged fallback* · **Size:** ~9 agent runs

![Workflow diagram](./diagram.svg)

## Run this agent system

Copy and paste the prompt below into **ChatGPT** or **Claude** (replace the input with your own):

```text
Please run the agent system defined at the URL below, using the inputs provided.
URL: https://raw.githubusercontent.com/agent-sciences/systems/main/pitches-shared-feedback/README.md
Story prompt: [paste or attach story prompt below]
```

<sub>**ChatGPT:** switch the composer from **Chat** to **Work** to spawn real isolated subagents (Chat mode runs a fast single-chat staged fallback). **Claude:** spawns isolated subagents out of the box (on Pro, enable Dynamic Workflows in `/config` if needed).</sub>

[**Edit this workflow in Agent Systems Studio →**](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=pitches-shared-feedback)  ·  [**See an example run →**](./example-run.md)  ·  [Agent Sciences Research Initiative →](https://agent-sciences.org/)

---

## Agent System Specification

> *Read directly by ChatGPT, Claude, or coding agents when invoked via the URL above. Generated from [`system.json`](./system.json) (rev `12361bf3c1da`).*

### Execution rules
- If your environment supports fresh subagents or dynamic workflows, run each step in a fresh subagent receiving **only** its listed allowed inputs verbatim (except steps explicitly marked to run in the main session). Never pass unselected options or coordinator commentary across step boundaries.
- Launch independent parallel steps concurrently (queueing in batches of at most 4 if needed, preserving worker isolation).
- If subagents are unavailable (for example, on a free tier or in ChatGPT Chat mode), run each step sequentially under clearly labeled `### Stage N · <Artifact Name>` headings, honoring each stage’s listed inputs, and include a **one-line disclosure at the very top of your final reply** stating that all stages ran in one shared chat context.

### Inputs
- **Story prompt** *(required)* — supplied by the user prompt. Shared with every step.

### Step 1 · Draft *(Work apart)*
- **How to run:** 3 isolated fresh subagents launched in parallel — give each worker the listed inputs independently without letting workers see each other’s drafts. Collect all 3 outputs before continuing.
- **Allowed input:** **Story prompt** *(system input)*
- **Task:** Independently sketch one possible story for the prompt, in at most 20 words. Return one draft labeled with your writer identity. The coordinator collects the three records in writer order.
- **Per-agent angles:**
  1. Writer A
  2. Writer B
  3. Writer C
- **Output artifact:** `Three labeled drafts`

### Step 2 · Review *(Work apart)*
- **How to run:** 3 isolated fresh subagents launched in parallel — give each worker the listed inputs independently without letting workers see each other’s drafts. Collect all 3 outputs before continuing.
- **Allowed inputs (pass only these):**
  - `Three labeled drafts` *(from Step 1 · Draft)*
  - **Story prompt** *(system input)*
- **Task:** Read the other two writers' drafts. Send both writers concrete editorial feedback, in one note of five to forty words. You can question, develop, or connect any proposal. Suggest a specific change to the obstacle, the bear's actions, or the ending. Keep the writer identity on your note. Return your original draft alongside your note, as a single record for that writer.
- **Per-agent angles:**
  1. Writer A
  2. Writer B
  3. Writer C
- **Output artifact:** `Three labeled drafts with notes`

### Step 3 · Pitch *(Work apart)*
- **How to run:** 3 isolated fresh subagents launched in parallel — give each worker the listed inputs independently without letting workers see each other’s drafts. Collect all 3 outputs before continuing.
- **Allowed inputs (pass only these):**
  - `Three labeled drafts with notes` *(from Step 2 · Review)*
  - **Story prompt** *(system input)*
- **Task:** Review all three drafts and all three notes. You can keep, revise, combine, or replace an idea. Submit the one or two pitches you would send to the editor. Each finished pitch is one sentence of five to 25 words. Keep your writer identity; all writers submit before any final pitches are revealed. Retain each submission separately.
- **Per-agent angles:**
  1. Writer A
  2. Writer B
  3. Writer C
- **Output artifact:** `Each writer's final pitches`

### Final response
Present the **Each writer's final pitches for the editor.** clearly to the user.
End with a brief 1–2 line execution note confirming whether each step ran in a fresh subagent or fell back to a single shared context.

# Write a story

Turns a topic into a short story: comes up with several unusual premises, picks the best one, then writes and edits the story.

> **Principles:** Escape mode collapse · Commit & prune context · Focused stages  
> **Best on:** ChatGPT (Paid), Claude (Paid), Claude Code, Codex · *Works on Free / single chat with staged fallback* · **Size:** ~4 agent runs

![Workflow diagram](./diagram.svg)

## Run this agent system

Copy and paste the prompt below into **ChatGPT** or **Claude** (replace the input with your own):

```text
Please run the agent system defined at the URL below, using the inputs provided.
URL: https://raw.githubusercontent.com/agent-sciences/systems/main/write-a-story/README.md
Topic: A bear
```

<sub>**ChatGPT:** switch the composer from **Chat** to **Work** to spawn real isolated subagents (Chat mode runs a fast single-chat staged fallback). **Claude:** spawns isolated subagents out of the box (on Pro, enable Dynamic Workflows in `/config` if needed).</sub>

[**Edit this workflow in Agent Systems Studio →**](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=write-a-story)  ·  [**See an example run →**](./example-run.md)  ·  [Agent Sciences Research Initiative →](https://agent-sciences.org/)

---

## Agent System Specification

> *Read directly by ChatGPT, Claude, or coding agents when invoked via the URL above. Generated from [`system.json`](./system.json) (rev `af5a18020fd2`).*

### Execution rules
- If your environment supports fresh subagents or dynamic workflows, run each step in a fresh subagent receiving **only** its listed allowed inputs verbatim (except steps explicitly marked to run in the main session). Never pass unselected options or coordinator commentary across step boundaries.
- Launch independent parallel steps concurrently (queueing in batches of at most 4 if needed, preserving worker isolation).
- If subagents are unavailable (for example, on a free tier or in ChatGPT Chat mode), run each step sequentially under clearly labeled `### Stage N · <Artifact Name>` headings, honoring each stage’s listed inputs, and include a **one-line disclosure at the very top of your final reply** stating that all stages ran in one shared chat context.

### Inputs
- **Topic** *(required)* — supplied by the user prompt.

### Step 1 · Generate premises *(Sample diverse ideas)*
- **How to run:** 1 fresh subagent generating **5 distinct, non-cliché options** (`O1`–`O5`) via tail sampling—briefly verbalize a rough probability (aiming for uncommon options ≤ 0.10) so the model avoids default clichés, and keep all 5 options intact.
- **Allowed input:** **Topic** *(system input)*
- **Task:** Invent distinct story premises with varied conflicts and a consequential choice for a character. Write two sentences per premise explaining who wants what and what gets in the way.
- **Output artifact:** `Premises`

### Step 2 · Choose a premise *(Choose)*
- **How to run:** 1 fresh subagent with sole authority over this choice — select the single winning option and **drop all unselected options** so downstream steps are not anchored on them.
- **Allowed input:** `Premises` *(from Step 1 · Generate premises)*
- **Task:** Ignore probability estimates. Choose the single premise where the topic forces the most interesting choice on a character, and expand it into one concrete paragraph (the pressure, the choice, and what changes afterward). Discard all unselected premises.
- **Output artifact:** `Winning sketch`

### Step 3 · Write the story *(Work alone)*
- **How to run:** 1 fresh subagent receiving only the listed inputs
- **Allowed inputs (pass only these):**
  - **Topic** *(system input)*
  - `Winning sketch` *(from Step 2 · Choose a premise)*
- **Task:** Write an original 500–700 word short story from the winning sketch. Choose a point of view that lets the reader feel the choice and show its consequence.
- **Output artifact:** `Draft`

### Step 4 · Edit the story *(Work alone)*
- **How to run:** 1 fresh subagent receiving only the listed inputs
- **Allowed inputs (pass only these):**
  - `Winning sketch` *(from Step 2 · Choose a premise)*
  - `Draft` *(from Step 3 · Write the story)*
- **Task:** Edit for clarity, continuity, and economy while preserving the central choice and its consequence. Return the finished story with a title (500–700 words).
- **Output artifact:** `Finished story`

### Final response
Present the **Finished story** clearly to the user.
End with a brief 1–2 line execution note confirming whether each step ran in a fresh subagent or fell back to a single shared context.

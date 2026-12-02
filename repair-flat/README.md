# Flat iteration

Three engineers repair one reported bug in four passes, taken in the order A, B, C, B. Each pass sees the current app.py and check.py, and the notes and check output of the passes before. To change the source, give a complete replacement of app.py. To run a check, give a complete test script, check.py. Keep unrelated public behavior.

> **Principles:** Focused stages  
> **Best on:** ChatGPT (Paid), Claude (Paid), Claude Code, Codex · *Works on Free / single chat with staged fallback* · **Size:** ~4 agent runs

![Workflow diagram](./diagram.svg)

## Run this agent system

Copy and paste the prompt below into **ChatGPT** or **Claude** (replace the input with your own):

```text
Please run the agent system defined at the URL below, using the inputs provided.
URL: https://raw.githubusercontent.com/agent-sciences/systems/main/repair-flat/README.md
Bug report and code: [paste or attach bug report and code below]
```

<sub>**ChatGPT:** switch the composer from **Chat** to **Work** to spawn real isolated subagents (Chat mode runs a fast single-chat staged fallback). **Claude:** spawns isolated subagents out of the box (on Pro, enable Dynamic Workflows in `/config` if needed).</sub>

[**Edit this workflow in Agent Systems Studio →**](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=repair-flat)  ·  [**See an example run →**](./example-run.md)  ·  [Agent Sciences Research Initiative →](https://agent-sciences.org/)

---

## Agent System Specification

> *Read directly by ChatGPT, Claude, or coding agents when invoked via the URL above. Generated from [`system.json`](./system.json) (rev `18a62650c382`).*

### Execution rules
- If your environment supports fresh subagents or dynamic workflows, run each step in a fresh subagent receiving **only** its listed allowed inputs verbatim (except steps explicitly marked to run in the main session). Never pass unselected options or coordinator commentary across step boundaries.
- Launch independent parallel steps concurrently (queueing in batches of at most 4 if needed, preserving worker isolation).
- If subagents are unavailable (for example, on a free tier or in ChatGPT Chat mode), run each step sequentially under clearly labeled `### Stage N · <Artifact Name>` headings, honoring each stage’s listed inputs, and include a **one-line disclosure at the very top of your final reply** stating that all stages ran in one shared chat context.

### Inputs
- **Bug report and code** *(required)* — supplied by the user prompt.

### Step 1 · Pass 1 · Engineer A *(Work alone)*
- **How to run:** 1 fresh subagent receiving only the listed inputs
- **Allowed input:** **Bug report and code** *(system input)*
- **Capabilities needed:** running Python / code sandbox
- **Task:** Act as engineer A. Work on the reported bug with your teammates. Choose freely whether to investigate, patch, or test. Leave a short handoff. Forward the entire current app.py, check.py (if present), all previous handoff notes and check output, plus your handoff. Preserve the files verbatim when you leave them alone.
- **Output artifact:** `Workspace after pass 1`

### Step 2 · Pass 2 · Engineer B *(Work alone)*
- **How to run:** 1 fresh subagent receiving only the listed inputs
- **Allowed inputs (pass only these):**
  - **Bug report and code** *(system input)*
  - `Workspace after pass 1` *(from Step 1 · Pass 1 · Engineer A)*
- **Capabilities needed:** running Python / code sandbox
- **Task:** Act as engineer B. Work on the reported bug with your teammates. Choose freely whether to investigate, patch, or test. Leave a short handoff. Forward the entire current app.py, check.py (if present), all previous handoff notes and check output, plus your handoff. Preserve the files verbatim when you leave them alone.
- **Output artifact:** `Workspace after pass 2`

### Step 3 · Pass 3 · Engineer C *(Work alone)*
- **How to run:** 1 fresh subagent receiving only the listed inputs
- **Allowed inputs (pass only these):**
  - **Bug report and code** *(system input)*
  - `Workspace after pass 2` *(from Step 2 · Pass 2 · Engineer B)*
- **Capabilities needed:** running Python / code sandbox
- **Task:** Act as engineer C. Work on the reported bug with your teammates. Choose freely whether to investigate, patch, or test. Leave a short handoff. Forward the entire current app.py, check.py (if present), all previous handoff notes and check output, plus your handoff. Preserve the files verbatim when you leave them alone.
- **Output artifact:** `Workspace after pass 3`

### Step 4 · Pass 4 · Engineer B *(Work alone)*
- **How to run:** 1 fresh subagent receiving only the listed inputs
- **Allowed inputs (pass only these):**
  - **Bug report and code** *(system input)*
  - `Workspace after pass 3` *(from Step 3 · Pass 3 · Engineer C)*
- **Capabilities needed:** running Python / code sandbox
- **Task:** Act as engineer B. Work on the reported bug with your teammates. Choose freely whether to investigate, patch, or test. Leave a short handoff. Return the complete final app.py. There are no further passes.
- **Output artifact:** `Final app.py`

### Final response
Present the **The repaired app.py.** clearly to the user.
End with a brief 1–2 line execution note confirming whether each step ran in a fresh subagent or fell back to a single shared context.

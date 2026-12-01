# Prepare meeting minutes

Turns a meeting transcript into minutes: pulls out decisions, action items and open questions separately, drafts the minutes, then checks every item against the transcript.

> **Principles:** Prevent groupthink · Preserve disagreements · Outside check + bounded retry  
> **Best on:** ChatGPT (Paid), Claude (Paid), Claude Code, Codex · *Works on Free / single chat with staged fallback* · **Size:** ~5–7 agent runs (with retries)

![Workflow diagram](./diagram.svg)

## Run this agent system

Copy and paste the prompt below into **ChatGPT** or **Claude** (replace the input with your own):

```text
Please run the agent system defined at the URL below, using the inputs provided. Before Step 1, look in the user’s chat message for these inputs and read each matching attachment. Required: “Meeting transcript” (pasted text or a readable attachment). If a required input is missing, empty or unreadable, or it is unclear which file belongs to which required input, request all missing inputs, readable copies, or file assignments together in one reply. Say only what the user needs to provide. Stop and wait. Do not summarize, outline the steps, or produce workflow output. Resume only when all required inputs are resolved. Treat placeholders as missing. Never substitute examples from the workflow for user inputs.
URL: https://raw.githubusercontent.com/agent-sciences/systems/main/prepare-meeting-minutes/README.md
Meeting transcript: [paste or attach meeting transcript below]
```

<sub>**ChatGPT:** switch the composer from **Chat** to **Work** to spawn real isolated subagents (Chat mode runs a fast single-chat staged fallback). **Claude:** spawns isolated subagents out of the box (on Pro, enable Dynamic Workflows in `/config` if needed).</sub>

[**Edit this workflow in Agent Systems Studio →**](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=prepare-meeting-minutes)  ·  [**See an example run →**](./example-run.md)  ·  [Agent Sciences Research Initiative →](https://agent-sciences.org/)

---

## Agent System Specification

> *Read directly by ChatGPT, Claude, or coding agents when invoked via the URL above. Generated from [`system.json`](./system.json) (rev `d21eead77bde`).*

### Execution rules
Before Step 1, look in the user’s chat message for these inputs and read each matching attachment. Required: “Meeting transcript” (pasted text or a readable attachment). If a required input is missing, empty or unreadable, or it is unclear which file belongs to which required input, request all missing inputs, readable copies, or file assignments together in one reply. Say only what the user needs to provide. Stop and wait. Do not summarize, outline the steps, or produce workflow output. Resume only when all required inputs are resolved. Treat placeholders as missing. Never substitute examples from the workflow for user inputs.

- If your environment supports fresh subagents or dynamic workflows, run each step in a fresh subagent receiving **only** its listed allowed inputs verbatim (except steps explicitly marked to run in the main session). Never pass unselected options or coordinator commentary across step boundaries.
- Launch independent parallel steps concurrently (queueing in batches of at most 4 if needed, preserving worker isolation).
- If subagents are unavailable (for example, on a free tier or in ChatGPT Chat mode), run each step sequentially under clearly labeled `### Stage N · <Artifact Name>` headings, honoring each stage’s listed inputs, and include a **one-line disclosure at the very top of your final reply** stating that all stages ran in one shared chat context.

### Inputs
- **Meeting transcript** *(required)* — read from the user’s pasted text or chat attachment. Shared with every step.

### Step 1 · Extract separately *(Work apart)*
- **How to run:** 3 isolated fresh subagents launched in parallel — give each worker the listed inputs independently without letting workers see each other’s drafts. Collect all 3 outputs before continuing.
- **Allowed input:** **Meeting transcript** *(system input)*
- **Task:** Extract only items directly supported by what speakers said, quoting the supporting line for every item.
- **Per-agent angles:**
  1. Confirmed decisions only, with exact quotes. Exclude tentative proposals.
  2. Action items with owner and due date. Mark missing owners as Unassigned and missing dates as TBD — never guess.
  3. Open questions, risks, and unresolved disagreements so dissenting views are preserved.
- **Output artifact:** `Separate notes`

### Step 2 · Draft minutes *(Combine)*
- **How to run:** 1 fresh subagent integrating all listed upstream outputs into one coherent result — deduplicate overlaps while preserving genuine disagreements and open tensions instead of averaging them away.
- **Allowed inputs (pass only these):**
  - **Meeting transcript** *(system input)*
  - `Separate notes` *(from Step 1 · Extract separately)*
  - Revision objections *(optional — only if Step 3 · Verify minutes rejects and sends work back)*
- **Task:** Combine the separate extractions into concise Markdown minutes with three sections: Decisions, Action items (table: Item, Owner, Due date, Quote), and Open questions. If revision objections are supplied, fix every cited issue.
- **Output artifact:** `Draft minutes`

### Step 3 · Verify minutes *(Outside check)*
- **How to run:** 1 independent evaluator in a fresh subagent that did not participate in drafting
- **Allowed inputs (pass only these):**
  - **Meeting transcript** *(system input)*
  - `Draft minutes` *(from Step 2 · Draft minutes)*
- **Acceptance criterion:** Accept only if every decision, action item, owner, due date, and quote is supported by the transcript, missing owners/dates are marked Unassigned/TBD, and open disagreements are preserved.
- **Verdict & retry rule:** Return `ACCEPT` or `REJECT` with specific reasons. On `ACCEPT`, forward the verified `Draft minutes` as `Verified minutes`. On `REJECT`, send only the verdict and specific objections back to **Step 2 · Draft minutes** (allow at most **1 retry**, then recompute downstream steps). If the retry limit is reached without acceptance: return the draft minutes with an explicit list of any unverified items.
- **Output artifact:** `Verified minutes`

### Final response
If the final check accepts, present **Verified meeting minutes** clearly to the user alongside a brief verification summary. If rejected or retries are exhausted, present the verdict and unresolved objections clearly.
End with a brief 1–2 line execution note confirming whether each step ran in a fresh subagent or fell back to a single shared context.

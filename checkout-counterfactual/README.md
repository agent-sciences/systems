# Add a counterfactual

Replay the store's records. Use only the receipts supplied in the input, and write each edit as one of the listed return expressions.

> **Principles:** Focused stages  
> **Best on:** ChatGPT (Paid), Claude (Paid), Claude Code, Codex · *Works on Free / single chat with staged fallback* · **Size:** ~3 agent runs

![Workflow diagram](./diagram.svg)

## Run this agent system

Copy and paste the prompt below into **ChatGPT** or **Claude** (replace the input with your own):

```text
Please run the agent system defined at the URL below, using the inputs provided.
URL: https://raw.githubusercontent.com/agent-sciences/systems/main/checkout-counterfactual/README.md
Store records: [paste or attach store records below]
Register lookup table: [paste or attach register lookup table below]
```

<sub>**ChatGPT:** switch the composer from **Chat** to **Work** to spawn real isolated subagents (Chat mode runs a fast single-chat staged fallback). **Claude:** spawns isolated subagents out of the box (on Pro, enable Dynamic Workflows in `/config` if needed).</sub>

[**Edit this workflow in Agent Systems Studio →**](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=checkout-counterfactual)  ·  [**See an example run →**](./example-run.md)  ·  [Agent Sciences Research Initiative →](https://agent-sciences.org/)

---

## Agent System Specification

> *Read directly by ChatGPT, Claude, or coding agents when invoked via the URL above. Generated from [`system.json`](./system.json) (rev `effc816fa074`).*

### Execution rules
- If your environment supports fresh subagents or dynamic workflows, run each step in a fresh subagent receiving **only** its listed allowed inputs verbatim (except steps explicitly marked to run in the main session). Never pass unselected options or coordinator commentary across step boundaries.
- Launch independent parallel steps concurrently (queueing in batches of at most 4 if needed, preserving worker isolation).
- If subagents are unavailable (for example, on a free tier or in ChatGPT Chat mode), run each step sequentially under clearly labeled `### Stage N · <Artifact Name>` headings, honoring each stage’s listed inputs, and include a **one-line disclosure at the very top of your final reply** stating that all stages ran in one shared chat context.

### Inputs
- **Store records** *(required)* — supplied by the user prompt.
- **Register lookup table** *(required)* — supplied by the user prompt.

### Step 1 · Propose the edit *(Work alone)*
- **How to run:** 1 fresh subagent receiving only the listed inputs
- **Allowed input:** **Store records** *(system input)*
- **Task:** Read the newly labeled receipts and what the current code returned on each, with the notes from any earlier round. The register's label is correct, and a single fact decides the discount. Propose the most plausible edit to the offer's function, as one of the listed return expressions. In this same turn, commit to the source receipt, one flag to flip, and the predicted register discount. Keep the other flag fixed. Submit the edit and prediction before seeing the lookup.
- **Output artifact:** `Committed proposal`

### Step 2 · Look up the chosen receipt *(Work alone)*
- **How to run:** Run directly in the **main session** using the listed inputs. Pass only the named output to downstream steps.
- **Allowed inputs (pass only these):**
  - `Committed proposal` *(from Step 1 · Propose the edit)*
  - **Store records** *(system input)*
  - **Register lookup table** *(system input)*
- **Task:** Use the committed receipt and flip exactly its chosen flag. Look up only that row in the supplied register table. Return only its flags, the old and proposed expressions’ outputs there, and that single register label. Carry the proposal through unchanged. Keep the remaining labels private.
- **Output artifact:** `One diagnostic receipt`

### Step 3 · Install the final expression *(Work alone)*
- **How to run:** 1 fresh subagent receiving only the listed inputs
- **Allowed inputs (pass only these):**
  - **Store records** *(system input)*
  - `Committed proposal` *(from Step 1 · Propose the edit)*
  - `One diagnostic receipt` *(from Step 2 · Look up the chosen receipt)*
- **Task:** Read the counterfactual's result: what the old code and the proposed edit return on the changed receipt, and the register's label. Reflect on how each performed and on other rules that could explain the receipts. Then install the best expression. You may keep the old expression, retain the proposed edit or revise it. Report the final expression for this offer and any observed contradiction.
- **Output artifact:** `Installed expression and evidence`

### Final response
Present the **The expression installed for each offer, and whether any receipt contradicted the proposed edit.** clearly to the user.
End with a brief 1–2 line execution note confirming whether each step ran in a fresh subagent or fell back to a single shared context.

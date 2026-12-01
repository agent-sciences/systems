# Review a draft

Reviews a draft from three angles: three reviewers read it separately, their feedback is combined without hiding disagreements, and the review is checked against the draft.

> **Principles:** Prevent groupthink · Synthesize & keep tensions · Counterfactual verification  
> **Best on:** ChatGPT (Paid), Claude (Paid), Claude Code, Codex · *Works on Free / single chat with staged fallback* · **Size:** ~5–7 agent runs (with retries)

![Workflow diagram](./diagram.svg)

## Run this agent system

Copy and paste the prompt below into **ChatGPT** or **Claude** (replace the input with your own):

```text
Please run the agent system defined at the URL below, using the inputs provided.
URL: https://raw.githubusercontent.com/agent-sciences/systems/main/review-a-draft/README.md
Draft text: [paste or attach draft text below]
```

<details>
<summary>Sample input you can copy</summary>

**Draft text**

```text
RFC: To cut p99 checkout latency below 150ms without adding servers, our payment gateway will switch from synchronous fraud checks (currently 90ms p50, 220ms p99) to optimistic authorization: approve orders immediately, run fraud scoring asynchronously within 30 seconds, and auto-refund flagged orders before fulfillment. Because physical goods ship next-day, 30 seconds gives us ample margin, and we can reuse the same flow for instant digital gift cards by holding email delivery for 5 seconds while fraud runs. We will keep our existing 3x automatic retry loop (with 60ms timeout per attempt) on the synchronous payment processor call to maintain 99.99% availability.
```

</details>

<sub>**ChatGPT:** switch the composer from **Chat** to **Work** to spawn real isolated subagents (Chat mode runs a fast single-chat staged fallback). **Claude:** spawns isolated subagents out of the box (on Pro, enable Dynamic Workflows in `/config` if needed).</sub>

[**Edit this workflow in Agent Systems Studio →**](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=review-a-draft)  ·  [**See an example run →**](./example-run.md)  ·  [Agent Sciences Research Initiative →](https://agent-sciences.org/)

---

## Agent System Specification

> *Read directly by ChatGPT, Claude, or coding agents when invoked via the URL above. Generated from [`system.json`](./system.json) (rev `bddb7579452c`).*

### Execution rules
- If your environment supports fresh subagents or dynamic workflows, run each step in a fresh subagent receiving **only** its listed allowed inputs verbatim (except steps explicitly marked to run in the main session). Never pass unselected options or coordinator commentary across step boundaries.
- Launch independent parallel steps concurrently (queueing in batches of at most 4 if needed, preserving worker isolation).
- If subagents are unavailable (for example, on a free tier or in ChatGPT Chat mode), run each step sequentially under clearly labeled `### Stage N · <Artifact Name>` headings, honoring each stage’s listed inputs, and include a **one-line disclosure at the very top of your final reply** stating that all stages ran in one shared chat context.

### Inputs
- **Draft text** *(required)* — supplied by the user prompt. Shared with every step.

### Step 1 · Review from 3 angles *(Work apart)*
- **How to run:** 3 isolated fresh subagents launched in parallel — give each worker the listed inputs independently without letting workers see each other’s drafts. Collect all 3 outputs before continuing.
- **Allowed input:** **Draft text** *(system input)*
- **Task:** Critique the draft strictly from your assigned angle, quoting specific claims and explaining concrete consequences.
- **Per-agent angles:**
  1. Clarity & structure: identify vague terms, unstated assumptions, and where the argument leaps.
  2. Evidence & edge cases: check whether the cited evidence actually supports the claim, including sample-size, variance, or confound risks.
  3. Counterarguments & alternatives: propose the strongest opposing view or a simpler alternative design the author did not consider.
- **Output artifact:** `Angle reviews`

### Step 2 · Synthesize review *(Combine)*
- **How to run:** 1 fresh subagent integrating all listed upstream outputs into one coherent result — deduplicate overlaps while preserving genuine disagreements and open tensions instead of averaging them away.
- **Allowed inputs (pass only these):**
  - **Draft text** *(system input)*
  - `Angle reviews` *(from Step 1 · Review from 3 angles)*
  - Revision objections *(optional — only if Step 3 · Verify claims rejects and sends work back)*
- **Task:** Merge the three critiques into an actionable review with three sections: Blocking issues, Concrete recommendations, and Open tensions (preserve genuine disagreements between reviewers rather than averaging them away). If revision objections are supplied, fix every cited issue.
- **Output artifact:** `Draft review`

### Step 3 · Verify claims *(Test a counterexample)*
- **How to run:** 1 independent evaluator in a fresh subagent that did not participate in drafting
- **Allowed inputs (pass only these):**
  - **Draft text** *(system input)*
  - `Draft review` *(from Step 2 · Synthesize review)*
- **Review procedure:** Construct 2–4 concrete flipped scenarios, boundary cases, or competing explanations that could falsify the draft—executing Python, web, or holdout checks directly if available—and return `REJECT` whenever any probe contradicts the proposal (never merely add a caveat while accepting).
- **Acceptance criterion:** Accept only if every critique accurately quotes the draft (no strawmanning), survives counterfactual checks on the reviewer’s own recommendations, and preserves genuine disagreements.
- **Verdict & retry rule:** Return `ACCEPT` or `REJECT` with specific reasons. On `ACCEPT`, forward the verified `Draft review` as `Verified review`. On `REJECT`, send only the verdict and specific objections back to **Step 2 · Synthesize review** (allow at most **1 retry**, then recompute downstream steps). If the retry limit is reached without acceptance: return the review alongside any unresolved factual or counterfactual objections.
- **Output artifact:** `Verified review`

### Final response
If the final check accepts, present **Verified review** clearly to the user alongside a brief verification summary. If rejected or retries are exhausted, present the verdict and unresolved objections clearly.
End with a brief 1–2 line execution note confirming whether each step ran in a fresh subagent or fell back to a single shared context.

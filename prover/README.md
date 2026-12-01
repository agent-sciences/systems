# The prover

A simplified teaching version of the Agent Management Science prover: agents explore a math problem separately, a team works out a proof together, and an outside judge accepts the proof or sends it back.

> **Principles:** Prevent groupthink · Convergent team refinement · Outside check + bounded retry  
> **Best on:** ChatGPT (Paid), Claude (Paid), Claude Code, Codex · *Works on Free / single chat with staged fallback* · **Size:** ~13–26 agent runs (with retries)

![Workflow diagram](./diagram.svg)

## Run this agent system

Copy and paste the prompt below into **ChatGPT** or **Claude** (replace the input with your own):

```text
Please run the agent system defined at the URL below, using the inputs provided.
URL: https://raw.githubusercontent.com/agent-sciences/systems/main/prover/README.md
Problem: Find all functions f: Z -> Z such that f(x + f(y)) = f(x) + y for all integers x, y.
```

<sub>**ChatGPT:** switch the composer from **Chat** to **Work** to spawn real isolated subagents (Chat mode runs a fast single-chat staged fallback). **Claude:** spawns isolated subagents out of the box (on Pro, enable Dynamic Workflows in `/config` if needed).</sub>

[**Edit this workflow in Agent Systems Studio →**](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=prover)  ·  [**See an example run →**](./example-run.md)  ·  [Agent Sciences Research Initiative →](https://agent-sciences.org/)

---

## Agent System Specification

> *Read directly by ChatGPT, Claude, or coding agents when invoked via the URL above. Generated from [`system.json`](./system.json) (rev `b0cfd6663661`).*

### Execution rules
- If your environment supports fresh subagents or dynamic workflows, run each step in a fresh subagent receiving **only** its listed allowed inputs verbatim (except steps explicitly marked to run in the main session). Never pass unselected options or coordinator commentary across step boundaries.
- Launch independent parallel steps concurrently (queueing in batches of at most 4 if needed, preserving worker isolation).
- If subagents are unavailable (for example, on a free tier or in ChatGPT Chat mode), run each step sequentially under clearly labeled `### Stage N · <Artifact Name>` headings, honoring each stage’s listed inputs, and include a **one-line disclosure at the very top of your final reply** stating that all stages ran in one shared chat context.

### Inputs
- **Problem** *(required)* — supplied by the user prompt. Shared with every step.

### Step 1 · Explore *(Work apart)*
- **How to run:** 3 isolated fresh subagents launched in parallel — give each worker the listed inputs independently without letting workers see each other’s drafts. Collect all 3 outputs before continuing.
- **Allowed inputs (pass only these):**
  - **Problem** *(system input)*
  - Ruled-out approaches *(optional — only if Step 3 · Judge rejects; explore genuinely different directions)*
- **Task:** Work on the problem independently. Propose a candidate answer, challenge one of your own assumptions, and note an alternative angle worth testing.
- **Output artifact:** `Candidates`

### Step 2 · Prove *(Work together)*
- **How to run:** 4 subagents working across 2 synchronized rounds (**Round 1 runs blind and in parallel** so every member surfaces its own analysis before seeing peers; from round 2 onward, each sees its own prior note and peers’ notes from the preceding round—hosts with persistent subagents may resume each member’s thread, otherwise launch fresh round-2+ subagents; finish each round before starting the next), followed by 1 fresh synthesis subagent preserving unresolved disagreements.
- **Allowed inputs (pass only these):**
  - **Problem** *(system input)*
  - `Candidates` *(from Step 1 · Explore)*
- **Task:** Select the strongest candidate answer and work together across rounds to prove or disprove it rigorously. Record every decisive check and open objection.
- **Team roles:**
  1. Construct the main proof clearly from start to finish.
  2. Test edge cases, domain bounds, and potential counterexamples.
  3. Audit every algebraic and logical step for hidden assumptions.
  4. Explore an alternate method or independent verification check.
- **Output artifact:** `Proof`

### Step 3 · Judge *(Outside check)*
- **How to run:** 1 independent evaluator in a fresh subagent that did not participate in drafting
- **Allowed inputs (pass only these):**
  - **Problem** *(system input)*
  - `Proof` *(from Step 2 · Prove)*
- **Acceptance criterion:** Accept only a complete, sound proof with every decisive algebraic and logical step independently re-verified; otherwise reject with the exact logical gap.
- **Verdict & retry rule:** Return `ACCEPT` or `REJECT` with specific reasons. On `ACCEPT`, forward the verified `Proof` as `Verified proof`. On `REJECT`, send only the verdict, ruled-out approaches, and specific objections back to **Step 1 · Explore** (allow at most **1 retry**, then recompute downstream steps). If the retry limit is reached without acceptance: report the unresolved gap and the checks attempted.
- **Output artifact:** `Verified proof`

### Final response
If the final check accepts, present the verified **Proof or gap report** clearly to the user alongside a brief verification summary. If rejected or retries are exhausted, present the verdict and unresolved objections clearly.
End with a brief 1–2 line execution note confirming whether each step ran in a fresh subagent or fell back to a single shared context.

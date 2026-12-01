# Create an image

Turns a concept into an image: explores three visual directions, picks the strongest, checks the brief, then generates the image.

> **Principles:** Prevent groupthink · Commit & prune context · Outside check + bounded retry · Focused stages  
> **Best on:** ChatGPT (Paid) · *Works on Free / single chat with staged fallback* · **Size:** ~6–8 agent runs (with retries)

![Workflow diagram](./diagram.svg)

## Run this agent system

Copy and paste the prompt below into **ChatGPT** (replace the input with your own; requires capabilities not natively supported on Claude):

```text
Please run the agent system defined at the URL below, using the inputs provided.
URL: https://raw.githubusercontent.com/agent-sciences/systems/main/create-an-image/README.md
Concept: A cozy lighthouse kept by a bear at dusk
```

<sub>**ChatGPT:** switch the composer from **Chat** to **Work** to spawn real isolated subagents (Chat mode runs a fast single-chat staged fallback).</sub>

[**Edit this workflow in Agent Systems Studio →**](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=create-an-image)  ·  [**See an example run →**](./example-run.md)  ·  [Agent Sciences Research Initiative →](https://agent-sciences.org/)

---

## Agent System Specification

> *Read directly by ChatGPT, Claude, or coding agents when invoked via the URL above. Generated from [`system.json`](./system.json) (rev `94a7ff74f4d3`).*

### Execution rules
- If your environment supports fresh subagents or dynamic workflows, run each step in a fresh subagent receiving **only** its listed allowed inputs verbatim (except steps explicitly marked to run in the main session). Never pass unselected options or coordinator commentary across step boundaries.
- Launch independent parallel steps concurrently (queueing in batches of at most 4 if needed, preserving worker isolation).
- If subagents are unavailable (for example, on a free tier or in ChatGPT Chat mode), run each step sequentially under clearly labeled `### Stage N · <Artifact Name>` headings, honoring each stage’s listed inputs, and include a **one-line disclosure at the very top of your final reply** stating that all stages ran in one shared chat context.

### Inputs
- **Concept** *(required)* — supplied by the user prompt.

### Step 1 · Explore directions *(Work apart)*
- **How to run:** 3 isolated fresh subagents launched in parallel — give each worker the listed inputs independently without letting workers see each other’s drafts. Collect all 3 outputs before continuing.
- **Allowed input:** **Concept** *(system input)*
- **Task:** Pitch one distinct visual composition for the concept: specify camera framing, lighting, color palette, focal detail, and mood.
- **Per-agent angles:**
  1. Cinematic wide shot emphasizing atmosphere, scale, and dramatic light.
  2. Storybook illustration emphasizing warm handcrafted texture and character detail.
  3. Graphic editorial poster emphasizing bold silhouette, negative space, and color contrast.
- **Output artifact:** `3 visual pitches`

### Step 2 · Write image brief *(Choose)*
- **How to run:** 1 fresh subagent with sole authority over this choice — select the single winning option and **drop all unselected options** so downstream steps are not anchored on them.
- **Allowed inputs (pass only these):**
  - **Concept** *(system input)*
  - `3 visual pitches` *(from Step 1 · Explore directions)*
  - Revision objections *(optional — only if Step 3 · Check image brief rejects and sends work back)*
- **Task:** Select the strongest visual direction for the concept and expand it into a crisp, concrete image-generation prompt (subject, setting, lighting, composition, style, and details to avoid). Drop the unselected directions.
- **Output artifact:** `Image brief`

### Step 3 · Check image brief *(Outside check)*
- **How to run:** 1 independent evaluator in a fresh subagent that did not participate in drafting
- **Allowed inputs (pass only these):**
  - **Concept** *(system input)*
  - `Image brief` *(from Step 2 · Write image brief)*
- **Acceptance criterion:** Accept only if the brief is faithful to the concept, free of conflicting style cues, and visually specific; reject with exact ambiguities if cluttered.
- **Verdict & retry rule:** Return `ACCEPT` or `REJECT` with specific reasons. On `ACCEPT`, forward the verified `Image brief` as `Checked brief`. On `REJECT`, send only the verdict and specific objections back to **Step 2 · Write image brief** (allow at most **1 retry**, then recompute downstream steps). If the retry limit is reached without acceptance: proceed with the clearest brief and note any remaining trade-off.
- **Output artifact:** `Checked brief`

### Step 4 · Generate image *(Work alone)*
- **How to run:** Run directly in the **main session** (do not delegate image/media generation to a nested subagent) so the result renders cleanly for the user.
- **Allowed input:** `Checked brief` *(from Step 3 · Check image brief)*
- **Capabilities needed:** image generation
- **Task:** Generate the final image directly from the checked image brief using your image generation tool. Present the rendered image along with a 2-sentence summary of the chosen visual direction.
- **Output artifact:** `Final image`

### Final response
Present the **Final image and art direction notes** clearly to the user.
End with a brief 1–2 line execution note confirming whether each step ran in a fresh subagent or fell back to a single shared context.

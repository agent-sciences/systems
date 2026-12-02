# Create an image

Turns a concept into an image by building a list of novel ideas. One agent writes 5 options. For 3 iterations, 3 options are sampled at random with code: from those 5 at first, then from the new options of the iteration before. One agent for each sampled option writes 5 counterfactual options, and a novelty agent adds to the list only the ideas that are very new. Then 3 ideas are sampled from the list and rendered. An independent verifier receives the 5 original options and the 3 rendered images, scores each image by what it adds beyond those options (new relationships, actions or interpretations), and picks the one with the most meaningful novelty as the final image.

> **Principles:** Focused stages · Per-item isolation · Commit & prune context  
> **Best on:** ChatGPT (Paid) · *Works on Free / single chat with staged fallback* · **Size:** ~15 agent runs

![Workflow diagram](./diagram.svg)

## Run this agent system

Copy and paste the prompt below into **ChatGPT** (replace the input with your own; requires capabilities not natively supported on Claude):

```text
Please run the agent system defined at the URL below, using the inputs provided.
URL: https://raw.githubusercontent.com/agent-sciences/systems/main/create-an-image/README.md
Concept: A bear taking care of a lighthouse
```

<sub>**ChatGPT:** switch the composer from **Chat** to **Work** to spawn real isolated subagents (Chat mode runs a fast single-chat staged fallback).</sub>

[**Edit this workflow in Agent Systems Studio →**](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=create-an-image)  ·  [**See an example run →**](./example-run.md)  ·  [View the three sampled images](./rendered-options.md)  ·  [Agent Sciences Research Initiative →](https://agent-sciences.org/)

---

## Agent System Specification

> *Read directly by ChatGPT, Claude, or coding agents when invoked via the URL above. Generated from [`system.json`](./system.json) (rev `b3bad1c69eec`).*

### Execution rules
- If your environment supports fresh subagents or dynamic workflows, run each step in a fresh subagent receiving **only** its listed allowed inputs verbatim (except steps explicitly marked to run in the main session). Never pass unselected options or coordinator commentary across step boundaries.
- Launch independent parallel steps concurrently (queueing in batches of at most 4 if needed, preserving worker isolation).
- If subagents are unavailable (for example, on a free tier or in ChatGPT Chat mode), run each step sequentially under clearly labeled `### Stage N · <Artifact Name>` headings, honoring each stage’s listed inputs, and include a **one-line disclosure at the very top of your final reply** stating that all stages ran in one shared chat context.

### Inputs
- **Concept** *(required)* — supplied by the user prompt.

### Step 1 · Write 5 options *(Work alone)*
- **How to run:** 1 fresh subagent receiving only the listed inputs
- **Allowed input:** **Concept** *(system input)*
- **Task:** Write 5 options for a picture of the concept: 5 different ideas, not 5 versions of one. Give each as two to four sentences that someone who has read only the concept would understand, saying what the picture shows, the moment, the viewpoint and the look, concrete enough to render as written and to check an image against. Label them `S1`–`S5`.
- **Output artifact:** `5 options`

### Step 2 · Counterfactuals, iteration 1 *(Work each apart)*
- **How to run:** 1 isolated fresh subagent per item from `5 options` (Step 1 · Write 5 options) (up to 3 items, launched in parallel) — deliver item i exclusively to worker i, passing any other listed inputs and shared workflow inputs as shared context, so no worker sees other items or peer drafts. Collect all individual outputs in order before continuing.
- **Allowed inputs (pass only these):**
  - **Concept** *(system input)*
  - `5 options` *(from Step 1 · Write 5 options)*
- **Capabilities needed:** running Python / code sandbox
- **Task:** **Coordinator:** sample 3 options from the 5 options uniformly at random with code (for example Python’s `random.sample`), not by choosing and not by asking an agent. If you cannot run code, say so in the execution note. The 3 items are the 3 sampled options, one worker each. Give each worker the concept and its one option, and nothing else. When the workers have returned, label the 15 new options `1.1`–`1.15`, each with the label of the option it came from. **Worker:** write 5 counterfactual options from the option you were given. For each, name one thing that option takes for granted about the concept or the picture, suppose the opposite is true, and write the picture that follows. Overturn a different assumption each time. Put the overturned assumption on one line, then the new option as two to four sentences that someone who has read only the concept would understand, saying what the picture shows, the moment, the viewpoint and the look, concrete enough to render as written and to check an image against.
- **Output artifact:** `New options 1`

> **Parallel wave (Step 3, Step 4):** These steps do not depend on each other — run them independently with zero cross-visibility (launching subagent steps concurrently), and wait for all to finish before running downstream steps.

### Step 3 · Novelty list, iteration 1 *(Work alone)*
- **How to run:** 1 fresh subagent receiving only the listed inputs
- **Allowed inputs (pass only these):**
  - **Concept** *(system input)*
  - `5 options` *(from Step 1 · Write 5 options)*
  - `New options 1` *(from Step 2 · Counterfactuals, iteration 1)*
- **Task:** **Coordinator:** give the novelty agent the concept, the list so far (in this iteration, the 5 options from Step 1) and the 15 new options of this iteration with their labels. **Novelty agent:** you keep the novelty list for a search for pictures of the concept. Go through the 15 new options in order and add an option only if it is very new: its central idea, meaning what the picture is of and what makes it different, is one that nothing on the list has, including the options you have just added. A change of style, palette, framing, setting or detail to an idea already on the list is not very new, and neither is the same idea in other words. When in doubt, leave it out. Judge only whether an idea is new, not whether it is good. Return the whole updated list, each entry with its label and its full text unchanged, then one line for each option you left out, naming the entry it was too close to.
- **Output artifact:** `Novelty list 1`

### Step 4 · Counterfactuals, iteration 2 *(Work each apart)*
- **How to run:** 1 isolated fresh subagent per item from `New options 1` (Step 2 · Counterfactuals, iteration 1) (up to 3 items, launched in parallel) — deliver item i exclusively to worker i, passing any other listed inputs and shared workflow inputs as shared context, so no worker sees other items or peer drafts. Collect all individual outputs in order before continuing.
- **Allowed inputs (pass only these):**
  - **Concept** *(system input)*
  - `New options 1` *(from Step 2 · Counterfactuals, iteration 1)*
- **Capabilities needed:** running Python / code sandbox
- **Task:** **Coordinator:** sample 3 options from the 15 new options of iteration 1 uniformly at random with code (for example Python’s `random.sample`), not by choosing and not by asking an agent. If you cannot run code, say so in the execution note. The 3 items are the 3 sampled options, one worker each. Give each worker the concept and its one option, and nothing else. When the workers have returned, label the 15 new options `2.1`–`2.15`, each with the label of the option it came from. **Worker:** write 5 counterfactual options from the option you were given. For each, name one thing that option takes for granted about the concept or the picture, suppose the opposite is true, and write the picture that follows. Overturn a different assumption each time. Put the overturned assumption on one line, then the new option as two to four sentences that someone who has read only the concept would understand, saying what the picture shows, the moment, the viewpoint and the look, concrete enough to render as written and to check an image against.
- **Output artifact:** `New options 2`

> **Parallel wave (Step 5, Step 6):** These steps do not depend on each other — run them independently with zero cross-visibility (launching subagent steps concurrently), and wait for all to finish before running downstream steps.

### Step 5 · Novelty list, iteration 2 *(Work alone)*
- **How to run:** 1 fresh subagent receiving only the listed inputs
- **Allowed inputs (pass only these):**
  - **Concept** *(system input)*
  - `Novelty list 1` *(from Step 3 · Novelty list, iteration 1)*
  - `New options 2` *(from Step 4 · Counterfactuals, iteration 2)*
- **Task:** **Coordinator:** give the novelty agent the concept, the list so far (the novelty list from iteration 1) and the 15 new options of this iteration with their labels. **Novelty agent:** you keep the novelty list for a search for pictures of the concept. Go through the 15 new options in order and add an option only if it is very new: its central idea, meaning what the picture is of and what makes it different, is one that nothing on the list has, including the options you have just added. A change of style, palette, framing, setting or detail to an idea already on the list is not very new, and neither is the same idea in other words. When in doubt, leave it out. Judge only whether an idea is new, not whether it is good. Return the whole updated list, each entry with its label and its full text unchanged, then one line for each option you left out, naming the entry it was too close to.
- **Output artifact:** `Novelty list 2`

### Step 6 · Counterfactuals, iteration 3 *(Work each apart)*
- **How to run:** 1 isolated fresh subagent per item from `New options 2` (Step 4 · Counterfactuals, iteration 2) (up to 3 items, launched in parallel) — deliver item i exclusively to worker i, passing any other listed inputs and shared workflow inputs as shared context, so no worker sees other items or peer drafts. Collect all individual outputs in order before continuing.
- **Allowed inputs (pass only these):**
  - **Concept** *(system input)*
  - `New options 2` *(from Step 4 · Counterfactuals, iteration 2)*
- **Capabilities needed:** running Python / code sandbox
- **Task:** **Coordinator:** sample 3 options from the 15 new options of iteration 2 uniformly at random with code (for example Python’s `random.sample`), not by choosing and not by asking an agent. If you cannot run code, say so in the execution note. The 3 items are the 3 sampled options, one worker each. Give each worker the concept and its one option, and nothing else. When the workers have returned, label the 15 new options `3.1`–`3.15`, each with the label of the option it came from. **Worker:** write 5 counterfactual options from the option you were given. For each, name one thing that option takes for granted about the concept or the picture, suppose the opposite is true, and write the picture that follows. Overturn a different assumption each time. Put the overturned assumption on one line, then the new option as two to four sentences that someone who has read only the concept would understand, saying what the picture shows, the moment, the viewpoint and the look, concrete enough to render as written and to check an image against.
- **Output artifact:** `New options 3`

### Step 7 · Novelty list, iteration 3 *(Work alone)*
- **How to run:** 1 fresh subagent receiving only the listed inputs
- **Allowed inputs (pass only these):**
  - **Concept** *(system input)*
  - `Novelty list 2` *(from Step 5 · Novelty list, iteration 2)*
  - `New options 3` *(from Step 6 · Counterfactuals, iteration 3)*
- **Task:** **Coordinator:** give the novelty agent the concept, the list so far (the novelty list from iteration 2) and the 15 new options of this iteration with their labels. **Novelty agent:** you keep the novelty list for a search for pictures of the concept. Go through the 15 new options in order and add an option only if it is very new: its central idea, meaning what the picture is of and what makes it different, is one that nothing on the list has, including the options you have just added. A change of style, palette, framing, setting or detail to an idea already on the list is not very new, and neither is the same idea in other words. When in doubt, leave it out. Judge only whether an idea is new, not whether it is good. Return the whole updated list, each entry with its label and its full text unchanged, then one line for each option you left out, naming the entry it was too close to.
- **Output artifact:** `Final novelty list`

### Step 8 · Sample 3 and render *(Work alone)*
- **How to run:** Run directly in the **main session** (do not delegate image/media generation to a nested subagent) so the result renders cleanly for the user.
- **Allowed input:** `Final novelty list` *(from Step 7 · Novelty list, iteration 3)*
- **Capabilities needed:** image generation, running Python / code sandbox
- **Task:** Sample 3 ideas from the final novelty list uniformly at random with code (for example Python’s `random.sample`), not by choosing and not by asking an agent. If you cannot run code, say so in the execution note. Generate one image for each sampled idea with your image generation tool, using the idea’s own words as the prompt and adding nothing. Show each image with its idea’s label and text. Generate each once: do not regenerate, retouch or re-prompt. Then show the final novelty list with the 3 sampled ideas marked.
- **Output artifact:** `3 rendered images`

### Step 9 · Verifier picks the final image *(Choose)*
- **How to run:** 1 fresh subagent with sole authority over this choice — select the single winning option and **drop all unselected options** so downstream steps are not anchored on them.
- **Allowed inputs (pass only these):**
  - `5 options` *(from Step 1 · Write 5 options)*
  - `3 rendered images` *(from Step 8 · Sample 3 and render)*
- **Task:** **Coordinator:** give the verifier the 5 options from Step 1 and the 3 rendered images, each image with its label only, and nothing else: not the novelty list, not the ideas the images were rendered from, and no opinion of your own. If an image cannot be handed to a subagent, do this step in the main session from those two things alone, and say so in the execution note. **Verifier:** you are an independent verifier: you took no part in writing the ideas or rendering the images. You have the five seed ideas a search for pictures began with, and three images it produced. Look at each image itself and score it from 0 to 10 by what it adds beyond the seeds: a relationship, an action or an interpretation that none of the five seed ideas has. A change of style, palette, framing or detail to a seed idea adds nothing, and neither does how well an image is made. Give each image its score with one or two sentences naming what it adds. Then pick the image with the most meaningful novelty: it is the final image. Return its label, then the three scores with their reasons.
- **Output artifact:** `Final image`

### Final response
Present the **Final image, its idea, the verifier’s scores and the novelty list** clearly to the user.
End with a brief 1–2 line execution note confirming whether each step ran in a fresh subagent or fell back to a single shared context.

# Agent Systems

Ready-to-run multi-agent workflows grounded in Agent Management Science. Click any workflow to see its diagram and copy a 3-line prompt for ChatGPT or Claude, or open the whole collection in Studio.

[**Open this collection in Agent Systems Studio →**](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main)  ·  [Agent Sciences Research Initiative →](https://agent-sciences.org/)

Each workflow includes a recorded example and a direct answer to the same input on the same model. The [recording sources](./recordings.json) identify the sessions, study trials, and image renders.

## Workflows

| Workflow | What it does | AMS Principles | Best on | Studio |
|---|---|---|---|---|
| [**The prover**](./prover/) | A simplified teaching version of the Agent Management Science prover: agents explore a math problem separately, a team works out a proof together, and an outside judge accepts the proof or sends it back. | Prevent groupthink, Convergent team refinement, Outside check + bounded retry | ChatGPT, Claude | [Edit →](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=prover) |
| [**Write a story**](./write-a-story/) | Turns a topic into a short story: comes up with several unusual premises, picks the best one, then writes and edits the story. | Escape mode collapse, Commit & prune context, Focused stages | ChatGPT, Claude | [Edit →](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=write-a-story) |
| [**Prepare meeting minutes**](./prepare-meeting-minutes/) | Turns a meeting transcript into minutes: pulls out decisions, action items and open questions separately, drafts the minutes, then checks every item against the transcript. | Prevent groupthink, Preserve disagreements, Outside check + bounded retry | ChatGPT, Claude | [Edit →](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=prepare-meeting-minutes) |
| [**Create an image**](./create-an-image/) | Turns a concept into an image by building a list of novel ideas. One agent writes 5 options. For 3 iterations, 3 options are sampled at random with code: from those 5 at first, then from the new options of the iteration before. One agent for each sampled option writes 5 counterfactual options, and a novelty agent adds to the list only the ideas that are very new. Then 3 ideas are sampled from the list and rendered. An independent verifier receives the 5 original options and the 3 rendered images, scores each image by what it adds beyond those options (new relationships, actions or interpretations), and picks the one with the most meaningful novelty as the final image. | Focused stages, Per-item isolation, Commit & prune context | ChatGPT | [Edit →](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=create-an-image) |
| [**Review a draft**](./review-a-draft/) | Reviews a draft from three angles: three reviewers read it separately, their feedback is combined without hiding disagreements, and the review is checked against the draft. | Prevent groupthink, Synthesize & keep tensions, Counterfactual verification | ChatGPT, Claude | [Edit →](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=review-a-draft) |
| [**Work independently**](./pitches-private-notes/) | You write children's fiction. An editor wants story ideas they would actually commission. The bear should have an interesting problem and something to do about it. Each writer sees only their own draft and note, at every step. | Prevent groupthink, Per-item isolation | ChatGPT, Claude | [Edit →](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=pitches-private-notes) |
| [**Exchange feedback**](./pitches-shared-feedback/) | You write children's fiction. An editor wants story ideas they would actually commission. The bear should have an interesting problem and something to do about it. Writers read each other's drafts and notes, and never each other's final pitches. | Prevent groupthink | ChatGPT, Claude | [Edit →](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=pitches-shared-feedback) |
| [**Flat iteration**](./repair-flat/) | Three engineers repair one reported bug in four passes, taken in the order A, B, C, B. Each pass sees the current app.py and check.py, and the notes and check output of the passes before. To change the source, give a complete replacement of app.py. To run a check, give a complete test script, check.py. Keep unrelated public behavior. | Focused stages | ChatGPT, Claude | [Edit →](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=repair-flat) |
| [**Design–build–test**](./repair-pipeline/) | Three engineers repair one reported bug in four passes, taken in the order A, B, C, B. Each pass sees the current app.py and check.py, and the notes and check output of the passes before. To change the source, give a complete replacement of app.py. To run a check, give a complete test script, check.py. Keep unrelated public behavior. | Focused stages | ChatGPT, Claude | [Edit →](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=repair-pipeline) |
| [**Receipts only**](./checkout-receipts/) | Replay the store's records. Use only the receipts supplied in the input, and write each edit as one of the listed return expressions. | Focused stages | ChatGPT, Claude | [Edit →](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=checkout-receipts) |
| [**Add a counterfactual**](./checkout-counterfactual/) | Replay the store's records. Use only the receipts supplied in the input, and write each edit as one of the listed return expressions. | Focused stages | ChatGPT, Claude | [Edit →](https://agent-sciences.github.io/builder/?repo=agent-sciences%2Fsystems&ref=main&path=checkout-counterfactual) |

## Try one right now (Write a story)

Paste these 3 lines into **ChatGPT** or **Claude**:

```text
Please run the agent system defined at the URL below, using the inputs provided.
URL: https://raw.githubusercontent.com/agent-sciences/systems/main/write-a-story/README.md
Topic: A bear
```

<sub>**ChatGPT:** switch from **Chat** to **Work** for real isolated subagents (Chat mode runs a fast single-chat staged fallback). **Claude:** runs isolated subagents out of the box.</sub>

---

<sub>Generated by Agent Systems Studio · Machine-readable catalog in [`index.json`](./index.json)</sub>

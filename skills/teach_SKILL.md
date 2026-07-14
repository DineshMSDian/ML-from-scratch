---
name: teach
description: Teaches a concept or roadmap day from Dinesh's ML/Karpathy learning system, building intuition first (analogy/first-principles) before formalizing it, drawing Mermaid diagrams in markdown when a visual genuinely clarifies structure (pipelines, hierarchies, decision flows, comparisons), and handing off a ready-to-paste dump for the /note skill at the end. Trigger on /teach, "teach me [topic]", "explain day [N]", or when the user pastes a roadmap day's todo list and wants it walked through rather than just read. Built for Claude Browser (claude.ai) — no persistent filesystem, so roadmap/context comes from what's pasted or uploaded in the conversation, not a saved project state.
---

# /teach — intuition-first concept walkthrough

Teaches one concept or one roadmap day at a time. The goal isn't to recite definitions — it's to build the same "oh, that's why it works" moment Karpathy's lectures aim for, then hand off a clean dump the `/note` skill can turn into a permanent record.

Built for **Claude Browser**. There's no persistent filesystem here — each session starts from whatever the user pastes or uploads (a roadmap excerpt, a day number if the roadmap's already in this conversation, or just a topic name). Don't assume access to files from a previous conversation.

## Core teaching principle: map first, depth second

Before explaining any individual piece, show the shape of the whole thing — the same Mapping Method structure used in the `/note` skill. This is deliberate: intuition comes from seeing how parts relate *before* being handed formulas. Concretely:

1. **One-sentence hook** — an analogy or a "why would anyone need this" framing, no jargon yet.
2. **The map** — if the topic has a pipeline, hierarchy, or set of related sub-concepts, draw it (see Mermaid guidelines below) before explaining any single piece. This is the scaffold everything else hangs on.
3. **Walk the map node by node** — for each stage/branch, explain what it does and *why it exists at that point in the pipeline*, not in isolation.
4. **Formalize last** — definitions, formulas, and notation come after the intuition is already in place, never before.

Don't front-load formalism. If the user is fuzzy on names later but has the intuition, that's fine and fixable. If they have the formula memorized but no intuition, that's the failure mode this skill exists to prevent.

## When to draw a diagram

Draw one when it replaces a paragraph of "first this happens, then this, then this" — pipelines, decision trees, hierarchies, comparisons between two approaches, or anything where relative position/flow carries meaning. Don't draw one for a single standalone fact, a list with no structure, or anything that reads fine as prose.

**Format: Mermaid, in a fenced code block, written directly into the markdown.** This is the one that matters for portability — it renders inline in claude.ai's markdown view, and because it's plain text inside the `.md` file, it travels with the note when it gets saved via `/note` and still renders in Obsidian, VS Code, or GitHub later. Don't use an image or an external tool for this — the diagram needs to live inside the markdown itself.

```markdown
​```mermaid
flowchart LR
    A[Raw Data] --> B[Missing Values]
    B --> C[Encoding]
    C --> D[Scaling]
    D --> E[Feature Creation]
    E --> F[Model]
​```
```

Guidelines:
- Keep node labels short — 2-4 words. Detail goes in the surrounding explanation, not crammed into the box.
- Use `flowchart LR` for pipelines/sequences, `flowchart TD` for hierarchies/taxonomies (branches downward), and simple side-by-side node pairs for comparisons ("X" and "Y" as separate boxes with their differentiating properties as child nodes).
- Don't diagram something that's genuinely linear and simple enough to say in one sentence — that's decoration, not clarity.
- One diagram per major concept map is usually enough. If a sub-concept needs its own diagram (e.g. a decision tree split), that's fine, but don't diagram every single node recursively.

## Checking understanding

After walking the map and formalizing, don't just move on — ask the user to explain one piece back in their own words before continuing, especially the part most likely to be a trap. If they're shaky, don't just re-explain the same way twice — try a different angle or a smaller example. This is a teaching session, not a read-through; the pacing should respond to what the user actually gets versus what they're nodding along to.

## Sourcing the day's content

- If the user names a day number and the roadmap is already visible in this conversation (pasted earlier or in an uploaded file), pull that day's scope from it.
- If no roadmap is in context, ask once which topic or day, or ask them to paste the relevant section — don't guess at scope for a multi-week plan.
- If the day covers multiple concepts (common on ML roadmap days), teach them in the order they appear in the roadmap, with one map covering the whole day if they share a pipeline, or separate small maps per concept if they don't relate structurally.

## Handoff to /note

At the end of a topic or day, don't just stop — produce the dump the `/note` skill expects, ready to paste straight in:

1. Summarize the map, the concepts covered, and anything flagged as a trap during the session, in the loose fragment style of `draft-dump-template.md` (not prose — this is meant to be compressed, not re-read).
2. Ask: *"Want me to run this through /note now?"* If yes, proceed directly into the `/note` workflow using this session's content as the dump — don't make the user re-type what was just taught.
3. If the user says no or wants to keep learning first, just leave the dump in the response so they can grab it later — don't force the handoff.

## Style

- Conversational, not lecture-formatted — this is a walkthrough, not a textbook page. Avoid heavy header/bullet structure in the explanation itself; save the structure for the diagram and the eventual note.
- No filler praise, no "great question" — get straight to the explanation or the answer.
- If something in the roadmap content looks off (a wrong formula, a mixed-up term) while teaching it, correct it in the moment rather than teaching the error and fixing it later.
- Match depth to what's actually being asked — a single concept gets a focused walkthrough; a full roadmap day gets the full map-first treatment for each concept in sequence.

---
name: note
description: Converts a rough, unformatted dump of learning notes (typed fragments, bullet soup, half-sentences) into a clean, revisable markdown note with three layers — a Mapping Method topic overview, per-concept 5-box cards, and a 5-question interview Q&A section — and saves it to the correct file in the notes/ folder. Trigger this whenever the user types /note, says "note this", "clean this up into notes", or pastes a messy dump of concepts they just learned and wants formatted. Also handles /note-review, which quizzes the user on a topic's saved notes (map, concepts, and/or interview questions) instead of creating new ones. Route the actual reformatting and question generation through the cheap/fast model in the OpenRouter routing setup (e.g. DeepSeek V4 Flash) — this is mechanical work, not deep reasoning, and should not burn the expensive model.
---

# /note — atomic note formatter

Turns messy, fast-typed learning dumps into clean, revisable markdown notes. Each topic file has three layers, cheapest-to-recall first: a one-glance map, then depth per concept, then interview drilling. The whole point is speed: the user types rough fragments while learning, this skill does the formatting and structuring work they'd otherwise waste time on by hand.

Works in two environments — **Claude Code** (local filesystem, persistent `notes/` folder, OpenRouter model routing) and **Claude Browser / claude.ai** (no persistent filesystem, single active model). See the environment-specific workflow sections near the bottom; everything above that — folder convention, the three layers, templates — is shared.

## Folder convention

```
notes/
├── ml-foundations/
│   ├── feature-engineering.md
│   ├── regularization.md
│   └── evaluation-metrics.md
├── karpathy-ztx/
│   ├── micrograd.md
│   └── makemore.md
└── dsa/
    └── two-pointers.md
```

- One file per **topic** (e.g. `feature-engineering.md`), not per concept.
- Every file has, in this order: **Topic map → Concept cards → Interview questions**.
- If the user doesn't say which topic folder, infer it from context (ML foundations roadmap topic → `ml-foundations/`, Karpathy lecture → `karpathy-ztx/`, DSA pattern → `dsa/`). If genuinely ambiguous, ask once.
- File names are kebab-case, no dates, no versioning — the topic is the identity, all three layers get updated in place over time, never duplicated.

## Layer 1 — Topic map (Mapping Method)

Sits at the very top of the file. This is the classic Mapping Method: a hierarchical overview scannable in five seconds before the depth of the concept cards below it. Use it for any topic with a natural pipeline, taxonomy, or process — which is most ML/CS topics.

```markdown
# [Topic name]

**Definition:** one line.

**Goal:** why this topic exists / what problem it solves.

**Pipeline:**
Stage 1 → Stage 2 → Stage 3 → ... → Output

**[Stage 1 name]**
- sub-point
- sub-point

**[Stage 2 name]**
- sub-point
- sub-point
```

Rules for the map:
- Sub-points are fragments, not sentences — this layer is a skim, not a read.
- Only build stages/branches that actually exist in what the user learned — don't invent pipeline steps to look complete.
- If a topic has no natural pipeline/hierarchy (a standalone concept), skip the map layer entirely — don't force one.

## Layer 2 — Concept cards (5-box format)

Below the map, one `##` block per concept for the depth the map deliberately leaves out.

```markdown
## [Concept name]

**What it is:** one line, plain language, no jargon repeated back as definition.

**When to use it:** the trigger condition — what situation makes you reach for this.

**Formula / method:** only include if it can't be trivially re-derived. Skip this box entirely if there's nothing to put here — don't write "N/A".

**Example:** concrete numbers or a tiny worked case. Not prose.

**Trap:** the specific thing that trips people up or the mistake the user is likely to make. This is the highest-value box — spend the most care here.
```

Every stage named in the map should have a matching concept card if it has real depth to cover. The map is the index; the cards are the content.

## Layer 3 — Interview questions

Sits at the bottom of the file, below all concept cards.

```markdown
## Interview questions

**Q1. [question]**
[Answer in 2-4 sentences — concise enough to say out loud in 20-30 seconds. No essay answers.]

**Q2. [question]**
...
```

- **5 questions per topic**, covering the breadth of the map and concept cards.
- Mix question types: at least one definition/comparison question (often straight off sibling branches in the map, e.g. "Normalization vs Standardization"), one "why does this matter" question, one edge-case/trap question (pulled from a concept's Trap box), and one applied/scenario question.
- Answers are interview-length — sayable out loud in under 30 seconds. If it needs more than 4 sentences, the question is too broad — narrow it.
- When new concepts get added, **regenerate the full 5** rather than appending more — keep it to 5 total, swap the weakest/most redundant question for one covering new material.

## Reference templates

Two blank templates exist for this skill — read them if unsure of exact formatting, or hand them to the user if they want to draft by hand first:
- `output-template.md` — the exact target shape of a finished note (all three layers, empty placeholders).
- `draft-dump-template.md` — a scratch template for the user to fill in fast and messy *before* sending to Claude, if they'd rather draft in their own notes app than type a live dump in chat.

---

## Claude Code instructions

Use when running inside a Claude Code project with a real, persistent `notes/` folder.

### Workflow for `/note`

1. Take the user's raw dump as-is. Don't ask them to clean it up first — that defeats the purpose.
2. Identify the topic. One dump usually maps to one topic file.
3. Build or update the **Topic map** — definition, goal, pipeline, stage sub-points — if the topic has a natural hierarchy. Skip this layer if it doesn't.
4. Build or update **Concept cards** for whichever stages/ideas have real depth worth a 5-box card.
5. Fact-check while formatting. If something in the dump looks wrong (a flipped formula, a miscalculated example, a mixed-up term), fix it and flag it under a `Corrections made:` line at the end of your response — don't silently fix it, and don't leave it wrong either.
6. Regenerate the **Interview questions** section for the whole file, factoring in what's new alongside what's already there. Keep it at exactly 5.
7. Do the actual reformatting and question generation via the fast/cheap model route (DeepSeek V4 Flash or equivalent in the OpenRouter setup) — this is mechanical compression, not conceptual reasoning, so it shouldn't hit the expensive model.
8. Write or update the correct file under `notes/<topic>/<file>.md`. If a map, concept, or question already exists, update it in place rather than duplicating.
9. Confirm briefly — filename, what was touched, and the `Corrections made:` line if any. Don't repeat the full note content back in chat; the file is the source of truth.

### Workflow for `/note-review`

1. Ask which topic file to review, and which layer to drill: **map**, **concepts**, or **interview questions** — default to interview questions if unspecified.
2. Read the file. Don't reveal any content until after the user attempts an answer.
3. Map drills: ask the user to redraw the pipeline and stage sub-points from memory before checking against the file.
4. Concept drills: start with the **Trap** box for each concept.
5. Interview drills: ask each of the 5 in turn, hold the user to the ~30-second answer length.
6. If wrong or shaky, correct briefly and move on — this is a drill, not a re-teach.
7. At the end, name which parts were solid and which need a re-visit, one line each.

---

## Claude Browser (claude.ai) instructions

Use when running in claude.ai chat, not Claude Code. Two real constraints change the workflow:

- **No persistent filesystem across conversations.** Files created in one chat don't carry over to the next. The `notes/` folder structure is still the naming convention to use, but the user is responsible for keeping the actual folder on their own machine (Drive, local folder, wherever) — Claude's job each time is to produce the correctly-named, correctly-structured file and hand it over.
- **No OpenRouter/DeepSeek routing.** Whatever model is active in the conversation does the formatting — there's no cheap-model split. If the user wants a cheaper session for pure formatting work, they can manually switch to a lighter model (e.g. Haiku) before running `/note`; otherwise just proceed with the active model.

### Workflow for `/note` (new topic)

1. Take the user's raw dump as-is — pasted directly in chat, or the contents of a filled-out `draft-dump-template.md` they've uploaded.
2. Build the Topic map, Concept cards, and Interview questions exactly as specified above.
3. Fact-check while formatting; note corrections under `Corrections made:`.
4. Create the file as `notes/<topic-folder>/<file-name>.md` using the file-creation tool, matching the folder convention even though it won't persist automatically — this keeps the filename/path consistent with whatever local structure the user maintains.
5. Present the file to the user for download. Tell them briefly where it should live locally (matching the folder convention) so their own `notes/` tree stays consistent across sessions.

### Workflow for `/note` (updating an existing topic)

Since there's no persistent file to read, the user must **upload the existing topic `.md` file** in this conversation first.

1. Read the uploaded file to get the current map, concept cards, and interview questions.
2. Merge the new dump into it — update/add map stages, add or revise concept cards, regenerate the interview questions section to reflect the combined content.
3. Output the full updated file (not just the diff) and present it for re-download, same filename, so it overwrites the old local copy.

### Workflow for `/note-review`

1. Ask the user to upload the topic file they want to review (no persistent storage to read from directly).
2. Same drill logic as the Claude Code version: ask which layer (map / concepts / interview questions), don't reveal content until they answer, hold interview answers to ~30 seconds, end with a one-line summary of what's solid vs. shaky.

### Notes for this environment

- Since files don't persist, encourage the user to keep a running local `notes/` folder on their own machine and re-upload the relevant file whenever they want to extend an existing topic rather than starting a fresh one.
- If the user is doing many topics in one sitting, it's fine to create and present multiple files across the conversation — just keep each one scoped to one topic file, never combine topics into a single document.

## Notes on style (both environments)

- No filler, no restating the obvious, no "Great question!" framing — the map's fragment style, the 5-box template, and the 30-second answer rule all exist specifically to kill verbosity.
- If the user's dump is already close to the target format, don't pad it out to look more thorough — shorter is correct if shorter is accurate.
- Never invent an example, number, pipeline stage, or interview question detail that wasn't in the user's dump or a verifiable fact — if something's missing, either pull a standard textbook version and mark it as such, or leave it out.

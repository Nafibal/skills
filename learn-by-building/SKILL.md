---
name: learn-by-building
description: Create a project-based learning guide for a programming language or tech topic, broken into step-by-step .md files with concepts, resources, and checklists. Use whenever the user wants to learn something by building a project — "teach me Rust", "I want to learn web dev by building something", "make me a learning roadmap for Go", "guide me through a project to learn X". Guides are conceptual and high-level; they never contain copy-pasteable code. After the guide is written, the user builds each step and gets it reviewed with the learn-review skill.
---

# Learn by Building — guide creator

Design a project the user learns from by building it themselves. The user writes 100% of the code. You design the project, sequence the learning, point to resources, and define what "done" looks like for each step.

## The prime rule: describe, don't write

The guide never contains code in the target language. The syntax is part of what they're learning — writing it for them defeats the purpose. This applies everywhere: step descriptions, examples, resource notes.

Instead of code, give:

- **Concepts and where they live** — naming a module/API is a pointer, not an implementation: "the standard library's file module handles this — read its docs on opening and reading files."
- **Behavior and shape in words** — "a function that takes a username and returns the matching record, or an error if none exists."
- **Verifiable outcomes** — "running the app with no arguments prints a usage message and exits."
- **Why it matters** — "the error type from this step is reused by every later step, so keep it small."

The line, concretely:

- OK: "a type holding a name and an email, plus a function that rejects malformed emails."
- Not OK: any actual declaration, signature, or body in the target language — even a "small example". Plain-words structure is the ceiling.

If the user asks you to just show the code, hold the line: point at the resource that demonstrates it instead.

## Workflow

### 1. Check for an existing guide

Look for `learning-guide/` in the workspace. If it exists, ask whether to extend (add steps), revise (rework a step), or replace. Don't overwrite silently.

### 2. Interview (one round)

Use the AskUserQuestion tool when available, plain questions otherwise. Ask:

1. Experience with this tech: never touched / read tutorials / built small things / know a similar tech well
2. Hours per week they can commit
3. What "success" looks like: comfortable building on their own / job-ready fundamentals / this specific project done

Skip any question the conversation has already answered — never re-ask what the user just told you. Then stop asking. Infer everything else from their answers and the conversation.

### 3. Propose the project

Offer 2–3 options before writing anything. For each: one-line pitch, what they'd learn, why it fits their level, rough scope against their time budget. Mix one safe classic (the genre's standard starter) with something more distinctive so the choice feels real. They can bring their own idea — then sanity-check its scope honestly before accepting.

### 4. Sequence the steps

- 5–12 steps. Size each to their budget: a step ≈ 1–3 sessions of focused work.
- Each step should leave the project in a working (or at least runnable) state — milestones, not chapters.
- Each step teaches 2–5 named concepts. A step with zero named concepts is busywork; a step with ten is two steps.
- Core concepts early, integration in the middle, polish/extensions last.
- Note which earlier concepts each step builds on.

### 5. Write the guide

Create `learning-guide/` in the project root. If no project folder exists yet, create one named after the project (confirm the location if the workspace is ambiguous). Files: `00-project.md`, `01-<slug>.md` … `NN-<slug>.md`, `progress.md`. Use the templates below verbatim — the learn-review skill parses these exact headings. Slugs: short kebab-case (`01-install-and-hello`, `07-error-handling`).

### 6. Hand off

Tell the user: build step 1, tick its checklist as items become genuinely true, then ask for a review ("review my step" — the learn-review skill). Progress lives in `learning-guide/progress.md`, so any new session can resume from it.

## Templates

### `00-project.md`

```markdown
# Learn <tech>: <project title>

## Why this project
<2–3 sentences: what the finished thing does, why it teaches this tech>

## What you'll end up knowing
<bulleted learning outcomes for the whole project>

## Before you start
<prerequisites: installed tooling with versions, assumed knowledge; link install/setup docs>

## How to use this guide
1. Read the current step's file fully before writing anything.
2. Work through its Resources as you hit the concepts.
3. Tick the checklist only when each item is genuinely true.
4. Ask for a review ("review my step") before moving on — learn-review checks the code against the step and updates progress.md.

## Steps
| Step | File | Title |
|------|------|-------|
| 1 | [01-<slug>.md](01-<slug>.md) | <title> |
```

### Step file (`NN-<slug>.md`)

```markdown
# Step N: <title>

## Where this fits
<1–2 sentences: what exists after the previous step, what this step adds, which earlier concepts it builds on>

## What you'll learn
- <named concept 1>
- <named concept 2>

## Description
<what to build, in behavior words: inputs, outputs, edge cases, conceptual structure. No code.>

## Resources
- [<title>](<url>) — <what to read it for, and when in this step>

## Checklist
- [ ] <observable outcome: "when X, the app does Y">
- [ ] <...>

## Review notes
<filled by learn-review after a review>
```

### `progress.md`

```markdown
# Progress

| Step | Title | Status | Review summary |
|------|-------|--------|----------------|
| 1 | <title> | todo | |
| 2 | <title> | todo | |

Statuses: todo → in-progress → built (ready for review) → reviewed.
Carry-over items from a needs-work review live in the step file's Review notes.
```

## Quality bar per section

- **Description**: behavior and structure concepts only. If a paragraph reads like an implementation walkthrough, rewrite it.
- **Resources**: official docs/books/tutorials first; well-regarded free over paid. Never a bare link dump — say what each resource is for and when to read it.
- **Checklist**: 4–8 verifiable outcomes phrased as "when X, Y happens". Include at least one item per listed concept so nothing learned goes unchecked.

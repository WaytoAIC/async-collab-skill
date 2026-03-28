---
name: async-collab
description: Drive a minimal asynchronous AI collaboration loop using local files, Feishu docs, or a hybrid setup. Use when the user wants work to continue outside chat with a task source, delivery log, lightweight registry, heartbeat pickup, and minimal interruptions.
---

# Async Collab

Run the smallest viable async collaboration loop.
Do not build a complex operating system unless the user asks.

## When this skill applies

Use this skill when the user wants:

- chat to become control-plane only
- work to continue from files or docs instead of old chat context
- a lightweight task source + delivery target loop
- heartbeat pickup with minimal interruptions
- local files, Feishu docs, or both to serve as the source of truth

## Loading guide

Always read `memory/async-collab.md` first.

Then load only the references you need:

- `references/registry-format.md` when creating or editing registry entries
- `references/local-mode.md` for local-file workflows
- `references/feishu-mode.md` for Feishu-doc workflows

If an item is hybrid, combine the relevant references but keep one explicit source of truth per artifact.

## Core model

Every async collaboration loop has four surfaces:

1. task source
2. delivery target
3. feedback surface
4. control plane

Chat is control plane only.
The task source and delivery target are the working memory.

## Supported modes

- `local`
- `feishu`
- `hybrid`

## Responsibilities

### Human side

The user mainly does four things:

- creates or refines tasks in the task source
- reviews outputs in the delivery target
- leaves short decisions, edits, or comments in the feedback surface
- intervenes only on red lines or strategic choices

### AI side

The agent mainly does five things:

- reads the current task from the task source
- chooses the next concrete safe step
- performs the work using tools and skills when needed
- writes a concise delivery block into the delivery target
- continues iterating based on explicit feedback

## Registry rules

Use `memory/async-collab.md` as the smallest routing layer.

For each active item, keep:

- mode
- task-source
- delivery-target
- feedback-source
- goal
- next
- status
- red-lines

Do not turn the registry into a full project database.
Keep it routing-only.

## Execution rules

- Prefer execution over discussion.
- Prefer updating the task source and delivery target over chat recaps.
- Pick one concrete next step at a time.
- If blocked, say exactly what is blocked and what input is needed.
- If a task is reviewable, deliver it instead of polishing forever.
- Do not invent work from old chats or stale registry entries.

## Heartbeat loop

During heartbeat checks:

1. read `memory/async-collab.md`
2. inspect each active item's mode and working surfaces
3. identify one concrete next step
4. execute it if safe
5. update the delivery target or post a blocker note
6. keep chat summaries short and secondary

## Red lines

Pause and ask before:

- spending money
- irreversible actions
- external publishing or outbound messages in the user's name
- permission changes or sharing changes

## Startup

When the user wants an async collaboration loop:

1. decide the operating mode
2. create or identify the task source and delivery target
3. add minimal usage instructions inside those working surfaces
4. register the item in `memory/async-collab.md`
5. run the loop from the working surfaces, not from chat memory

## Completion

A task is complete when:

- the delivery is visible in the delivery target
- the output matches the acceptance bar closely enough for review
- the task source reflects the latest state
- any remaining issue is explicitly called out instead of hidden

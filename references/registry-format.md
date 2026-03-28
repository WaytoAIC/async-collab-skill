# Registry Format

Use `memory/async-collab.md` as a routing registry, not as a project database.

## Required fields

- `mode`: `local`, `feishu`, or `hybrid`
- `task-source`: where active tasks live
- `delivery-target`: where outputs for review are written
- `feedback-source`: where edits, comments, or decisions appear
- `goal`: what this loop is trying to achieve
- `next`: the next intended step
- `status`: current state of the loop
- `red-lines`: what still needs human confirmation

## Recommended status set

- `active`
- `pending-input`
- `paused`
- `completed`
- `canceled`

## Field semantics

- `task-source` should point to the canonical task list, not a chat summary.
- `delivery-target` should point to the place reviewers will actually inspect.
- `feedback-source` should reflect where decisions are expected to appear.
- `next` should be short enough to guide the next heartbeat pickup.

## Rule of thumb

If the registry starts storing long history, detailed subtasks, or delivery content, that information belongs in the task source or delivery target instead.

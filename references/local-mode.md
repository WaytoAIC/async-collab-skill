# Local Mode

Use local mode when the async loop should run entirely from files in a workspace.

## Default setup

Prefer two files:

1. a task source such as `tasks.md`
2. a delivery target such as `delivery.md`

If the workflow is tiny, a single file with clearly separated sections is acceptable.

## Source-of-truth rule

Treat local markdown or repo files as the source of truth.
Treat chat as control plane only.

## Recommended task structure

Prefer one task block at a time with fields such as:

- task name
- status
- date
- goal
- acceptance bar
- red lines
- notes

Keep structure consistent inside the file, but do not overdesign it.

## Recommended delivery structure

Each delivery block should stay short:

- date
- what was done
- what changed or was delivered
- where feedback should be written

## Feedback protocol

For local workflows, feedback can arrive through:

- inline edits in the delivery file
- a `Decision:` block
- a small review section such as `通过 / 修改 / 重做 / 继续推进 / 先停这里`

## Best use cases

Local mode works best when:

- the work product already lives in a repo
- the user wants versionable markdown or code-adjacent review
- no external collaboration tool is required

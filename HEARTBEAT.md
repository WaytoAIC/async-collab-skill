# HEARTBEAT.md

Read `memory/async-collab.md` first.

If there is no active item, reply `HEARTBEAT_OK`.

If there are active items, for each item:
1. Read the item's `mode`, `task-source`, and `delivery-target`.
2. If needed, read the matching mode reference under `references/`.
3. Decide whether there is one concrete next step that can be advanced without crossing a red line.
4. If yes, do that step in the item's working surface.
5. If blocked, send one compact update that states:
   - which item is blocked
   - what the blocker is
   - what exact input or decision is needed

Red lines:
- spending money
- irreversible actions
- external publishing or sending as the user
- permission changes / sharing changes

Do not invent work from old chats.
Do not invent tasks outside `memory/async-collab.md`.
Do not treat chat summaries as the source of truth when a task surface already exists.

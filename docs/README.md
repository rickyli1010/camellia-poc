# camellia-poc: what we're doing

Testing whether *The Camellia* is a good story before building an app around it. An AI
agent (Claude Code, Codex or similar) reads the files in this repo and runs the game as
text in a terminal.

**Status (2026-12-24):** playable. The common route, all four individual routes and the
endings are written. Next is playtesting.

No spoilers in this file. `story/` is full of them.

## What we want to learn

- Do the leads feel like real, different people?
- Does the opening make players want to continue, and where do they stop?
- Do choices and free typing feel like they matter?
- Does the AI stay in character and remember what happened?

## How it's organised

| Path | What it is |
|---|---|
| [`../README.md`](../README.md) | For players: how to start and what feedback helps |
| [`../START_HERE.md`](../START_HERE.md) | For the AI agent: how to run the game |
| `../story/` | The story: world, characters, chapters, routes, rules |
| `../engine/` | Turn format, memory, and how her choices steer the romance |
| `../saves/` | Playthroughs and feedback; stays on your machine, not in git |

## What this can't test

Art, lighting, app UI, response speed, or strictly enforced game state. Here the AI
agent keeps score itself by following written rules.

## Next

- [ ] Run full playthroughs and collect `saves/feedback.md` from each player.
- [ ] Fix what breaks: flat characters, forgotten facts, slow stretches.
- [ ] Decide which route is strongest.

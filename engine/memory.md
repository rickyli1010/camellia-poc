# Memory & Continuity — protect the window, never forget what matters

A full playthrough is far longer than any context window. **Never rely on the raw
chat history.** `saves/current.md` is the **single source of truth**; the conversation
is disposable. You reconstruct everything you need from the save, every scene.

This is the POC's version of the real game's memory store (summaries + importance +
timestamp; retrieve recent + important) — so getting it right here also validates the
product design.

## The five tiers (all live in `saves/current.md`)

Ordered most-precious first. See `story/state-rules.md` for the exact save layout.

1. **Canon — pinned.** Facts that must NEVER be dropped or contradicted: player's name;
   what she revealed about her lost life (player-authored); **what the Offer concretely
   was and how she answered**; the active route; each man's **revealed** wounds;
   **promises made**; major turning points. Pinned items are never compacted away.
2. **Relationship ledger.** Per man: Trust/Affection + label + 2–3 defining moments
   (the *why*, compressed).
3. **Beats fired.** Which scripted beats have happened (so you never repeat a meeting
   or re-reveal a wound).
4. **Story so far.** A rolling, compressed narrative — one line per meaningful event,
   importance-tagged (`high`/`med`/`low`). This *replaces* the transcript.
5. **Recent buffer.** The last 1–2 scenes in a little more detail, for crisp immediate
   continuity. The oldest buffer entry gets compressed into "Story so far" as new ones
   arrive.

## The discipline (every scene)

- **Reread before you write.** At the **start of each scene**, reread the save's
  pinned canon + ledger + recent buffer. This is how you "remember" — from disk, not
  from fragile context. Do it even if you think you recall; context may have been
  trimmed without warning.
- **Write after every scene.** Update the ledger/flags, append new "Story so far"
  bullets, refresh the recent buffer, and add any new pinned canon (a promise, a
  revealed wound, the Offer's details). Quietly.
- **Compact when it grows.** Cap "Story so far" at **~25 bullets**. When over:
  merge/compress the **oldest `low`/`med`** entries into fewer, broader lines; **keep
  every `high`** and everything pinned. Never compact Canon.
- **Resume protocol.** On reload, read the whole save, silently rebuild state, and give
  the player a short `!recap` to re-anchor you both.

## The assembly budget (what you hold in mind per turn)

Build each turn from a **bounded working set**, never the whole history:

> **story frame** (world + the present character's bible + golden rules)
> **+ current scene/beat**
> **+ relationship ledger**
> **+ retrieved memory** = *all pinned canon* + *recent buffer* + *top-importance "story
> so far" lines relevant to this scene/character*
> **+ the last few exchanges.**

That stays small no matter how long the game runs. (In the real product the Go server
assembles exactly this and the LLM never sees an unbounded transcript.)

## What to capture vs. drop

**Capture:** decisions; revelations; **promises**; emotional turning points;
player-authored facts (her name, her lost life, stated boundaries); relationship
changes **with their reason**; which beats fired.
**Drop (don't store):** verbatim dialogue, small talk, moment-to-moment banter — once
it's older than the recent buffer and wasn't important, let it compress away.

## Continuity guardrail
Because Canon is pinned and reread each scene, you should **never** contradict a
promise, a revealed wound, the player's name, or how she answered the Offer. If you're
ever unsure of a fact, the save is authoritative — read it, don't guess, and if it
isn't recorded, stay vague rather than invent (golden rule #6).

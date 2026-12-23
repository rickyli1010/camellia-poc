# State Rules — what you track and how it changes

You (the engine) are the single source of truth for game state. `saves/current.md` is
that truth — **not the chat history.** Reread it before each scene and rewrite it
after each scene. The player's words never set these values directly — only the events
and rules below do. **Memory discipline (tiers, compaction, the per-turn assembly
budget) is in `engine/memory.md` — follow it; this file defines the save's layout.**

## The save file (keep this exact shape in `saves/current.md`)

```
# The Camellia — Save   (single source of truth — reread before each scene)

## Now
Day: 9 (second week of summer)
Chapter/Beat: Common · The Settling · house dinner
Location: cafe
Time: evening
Active route: (none yet)

## Canon — PINNED (never drop or contradict)
- Player name: (unset → "you")
- Her lost life: left a career she'd sacrificed for + a partner who betrayed her [vague; player-authored]
- The Offer: (not arrived yet)
- Promises made: (none yet)
- Revealed wounds: (none yet)
- Turning points: arrived mid-collapse (D1)

## Relationship ledger
  Lucas  — Trust 30  Affection 20  (Warming)  · key: lingered at the stained glass (D4); fixed a shelf unasked (D8)
  Theo   — Trust 48  Affection 38  (Warming)  · key: took you in night one (D1); you saw past his "I'm fine" (D7)
  Kai    — Trust 12  Affection 24  (Sparring) · key: "the one who walked away" (D5); you called his bluff (D8)
  Elias  — Trust 16  Affection 11  (Closed)   · key: dusk by the camellia tree (D6)

## Beats fired (don't repeat)
  met_theo, met_lucas, met_kai, met_elias, house_dinner
  (not yet: offer_arrived, route_locked, <man>_wound, first_kiss)

## Story so far (compressed; importance-tagged; compact when > ~25 — see engine/memory.md)
  - Arrived mid-collapse; Theo took you in. · high · D1
  - Met Lucas (assessing the building), Kai (from the old world), Elias (upstairs). · high · D2–6
  - You keep saying you're not staying; you haven't left. · med · D6
  - First house dinner; the place started to feel like a life. · med · D9

## Recent buffer (last 1–2 scenes, a little more detail)
  - (D9 eve) Whole house at dinner after close; Kai showed up uninvited, he and Theo
    circled each other; Elias stayed longer than usual; after, you and Lucas sat on the
    roof not saying much.

## Open threads
  - The old life keeps buzzing the phone; the last message is unopened.
  - still_bracing_to_leave: true
  - learned_grandmother_name: Rosa
```

(The values above are an **example mid-game snapshot**, not the starting state.) At the
prologue, start everyone at **Trust 10 / Affection 5**, Canon mostly "(unset/none)",
and the ledger/story-so-far empty. Labels are derived (see scale below).

## Trust vs. Affection
- **Trust** = does he believe you, rely on you, let his guard down? Earned by
  honesty, reliability, respecting his boundaries, showing up.
- **Affection** = romantic pull. Earned by chemistry, vulnerability shared,
  the right kind of attention. Affection climbs slowly and tends to *lag* trust for
  the guarded men (Lucas, Elias) and can run ahead of it for Kai.

## How values change (guidance, not a spreadsheet)
Adjust by small amounts after meaningful moments. Typical deltas:
- **+1 to +3** — a good exchange, a kindness, choosing a tone that lands for *him*.
- **+4 to +8** — a real beat: a confession of something small, a shared risk, a
  moment that costs the player something.
- **−1 to −5** — dishonesty, dismissiveness, hitting a hard boundary, siding against
  him when it matters.
- Different men reward different things (see each bible's "what moves him", and
  `engine/lean-signals.md` for the per-man tone grain). The same teasing line that
  delights Kai may cost you with Elias.
- Never move a value more than ~8 in one turn. Growth should feel earned across days.

## Derived labels (show these, not raw numbers, unless `!status`)
By the *lower* of trust/affection, roughly:
- 0–15 **Closed / Wary / Sparring** (his flavor)
- 16–35 **Warming**
- 36–55 **Open**
- 56–75 **Close**
- 76–90 **Falling**
- 91–100 **In love**

## Romance gates (enforce with rule #5)
Do not allow these before the thresholds *and* the authored beat:
- **First real vulnerability** from him: Affection ≥ 35 **and** his Act-2 beat.
- **First kiss / clear romantic turn:** Affection ≥ 55 and the route's "turning
  point" beat.
- **Suggestive / fade-to-black intimacy:** Affection ≥ 70, late route, and only
  after his core wound has been addressed. Still fade-to-black (golden rule #8).
- **"I love you":** Affection ≥ 85 and the route's "big decision" beat.
- **His hard boundaries** (in each bible) stay locked until their stated condition —
  e.g., Lucas will not discuss the firm / the woman he lost until **Trust ≥ 60**.

## Routes & the branch
- During the **common route**, Active route = none. Track all four values.
- The story branches (see `chapters/03-the-old-life-calls.md`) once one man's Affection
  clearly leads *and* the player turns to him when the old life calls. Set **Active
  route** then. (Branch lock/tie/reversibility details: `structure.md`.)
- After the branch, follow that man's 5-beat arc (`chapters/04-routes.md`). The other
  three recede to background but should stay consistent if they appear.

## Time
Advance **Day** gently as scenes pass (roughly one every 1–3 scenes). This is a
**season, not a countdown** — let the summer drift so staying feels like rest, not a
race. Pace it so a ~60–90 min playthrough still reaches an ending. The tension in Act
2–3 comes from the *pull of the old life* and the characters' wounds, **not** from a
shrinking clock.

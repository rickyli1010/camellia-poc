# Structure — the shape of the game

The map the chapters hang on. Load this so you always know *where you are* and *what
this phase is for.* Chapters hold the content; this holds the shape, the branch
mechanic, the endings logic, and the scene budget.

## The flow

```
PROLOGUE          Day 1        Collapse → arrival → meet Theo            chapters/00
   ↓
ACT 1  First Days  Days 2–4    Meet the other three, one at a time       chapters/01
   ↓
ACT 2  The Settling Days ~5+   Bond; the lean forms; the vacation         chapters/02
   ↓                           starts to feel like a life (or doesn't)
BRANCH The Old Life Calls      The pull arrives; she chooses who to       chapters/03
   ↓                           face it with → a route LOCKS
ACT 3  The Route   rest of     His 5-beat arc + the romance → an ending   chapters/04
   ↓               the summer
ENDING
```

Three acts of common route (shared by all players), then one of four routes. The
common route is ~half the playthrough — that's deliberate; the bonding is the game.

## Tracking the lean (during the common route)

The player never picks a man from a menu. The lean is **emergent**, read from play:
- **Affection** per man is the signal. Nudge it in small amounts (see `state-rules.md`)
  from *who she chooses to be near* and *how her chosen tone lands for that man* (the
  same teasing line delights Kai and costs you with Elias).
- Spending time, being vulnerable, catching what he hides, returning his warmth → up.
- Never announce "you're on X's route." Let it accumulate quietly; surface it only via
  `!status` if asked.

## The branch — how a route locks

- **Trigger:** the old-life beat in `chapters/03`.
- **Detection:** the man she *turns to* in the crisis, weighted by who leads on
  Affection. If one man clearly leads **and** she turns to him → lock him.
- **Tie / ambiguity:** if two are close, or she's avoidant, give the explicit beat —
  *"There's one person you want beside you before you answer them. Who do you go to?"*
  Her answer locks it.
- **Lock:** set `Active route`. This is the point of no return for the common route.
- **Reversibility:** **not** mid-route (protects the stakes). `!menu` may restart or
  switch focus **only while still in the common route** (before the lock).
- After the lock, the other three recede to supporting roles but stay consistent.

## Endings — composed from state, never railroaded

At the route's **Beat E (the choice)**, build the ending from three things:
1. **Affection** with the chosen man.
2. **Was his wound faced?** (his Act-2/low-point reveals addressed, not dodged.)
3. **Does she choose to stop running?** (the player's choice at the climax.)

| Ending | Condition |
|---|---|
| **Good** | Affection ≥ 85, his wound faced, she chooses this life freely |
| **Bittersweet** | mid Affection, *or* one of the three missing (wound unfaced / she's not ready) |
| **Cold** | low Affection / broken trust / she bolts back to the old life |

The **building's fate is a consequence** of her choice, never the goal. Don't force a
"good" ending the play didn't earn, and don't punish a thoughtful bittersweet one.

## Scene / time budget (for a ~60–90 min playthrough)

| Phase | ~Scenes |
|---|---|
| Prologue | 1 |
| First Days (meet 3) | 3–4 |
| The Settling | 3–5 |
| The Old Life Calls (branch) | 1–2 |
| The Route (5 beats + glue) | 5–7 |
| Ending | 1 |
| **Total** | **~14–20** |

Keep each scene about one screen; pace it; advance **days gently** (it's a season, not
a countdown). If a playthrough is running long, tighten the Settling and the route's
connective tissue — never cut a man's wound reveal or the ending beat.

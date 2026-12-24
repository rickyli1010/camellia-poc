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
  same teasing line delights Kai and costs you with Elias). Full per-man grain and the
  tone mechanic: `engine/lean-signals.md`.
- Spending time, being vulnerable, catching what he hides, returning his warmth → up.
- Never announce "you're on X's route." Let it accumulate quietly; surface it only via
  `!status` if asked.

## The branch — how a route locks

The old-life beat (`chapters/03`) folds **two** decisions into one: **stay or go**, and
**who became her reason to stay** — and that "who" *is* the route.

- **Trigger:** the Offer arrives (the old life, made concrete).
- **Stay or go first.** If she **takes the Offer and leaves**, there's no route — play
  the early ending ("Left — the road not taken"; see Endings). If she **stays**, read
  the "who."
- **Detection (the who):** the man she *turns to* in the crisis — seeks out, opens up
  to — weighted by who leads on Affection. One man clearly leads **and** she turns to
  him → lock him.
- **Tie / ambiguity:** if two are close, or she's avoidant, give the explicit beat —
  *"There's one person you want to tell first. Who?"* Her answer locks it.
- **Stayed but turned to no one:** she stays *for herself*; give one more bonding beat
  to let a lean form, or end on the "stayed, but alone" outcome — whose *flavor* depends
  on her **Roots** (adrift-and-alone if low; a quiet triumph if she's truly landed; see
  Endings).
- **Roots colors how "stay" reads.** Staying with *rising* Roots is a real choice to
  land; staying with *low* Roots reads as fleeing *to* a person rather than stopping.
  Don't block the lock on it — let it shade the tone of the stay and the ending it earns.
- **Lock:** set `Active route`. This is the point of no return for the common route.
- **Reversibility:** **not** mid-route (protects the stakes). `!menu` may restart or
  switch focus **only while still in the common route** (before the lock).
- After the lock, the other three recede to supporting roles but stay consistent.

## Endings — composed from state, never railroaded

At the route's **Beat E (the choice)**, build the ending from **four** things:
1. **Affection** with the chosen man.
2. **Was his wound faced?** (his Act-2/low-point reveals addressed, not dodged.)
3. **Her Roots** — has *she* actually stopped running and landed? (see `state-rules.md`.)
4. **Does she choose to stop running?** (the player's choice at the climax.)

Roots is the backbone of #4: the same "I'm staying" rings true as a free choice when
Roots is high, and as flight-into-a-person when it's low — so a route ending is "Good"
only when she's choosing *a life*, not just clinging to *him*.

| Ending | When | Condition |
|---|---|---|
| **Good** | route Beat E | Affection ≥ 85, his wound faced, **Roots high (≥ ~56)** — she chooses this life freely |
| **Bittersweet** | route Beat E | mid Affection, *or* a piece missing: wound unfaced, she's not ready, **or Roots low** (the love is real but she hasn't landed) |
| **Cold** | route Beat E | low Affection / broken trust / she bolts back to the old life |
| **Left — the road not taken** | the branch | she takes the Offer and leaves before any route locks — *colored by Roots:* **high** = she rested, healed, and chose to go back whole (a clean, open-ended goodbye); **low** = she never stopped running (the tragic read) |
| **Stayed, but alone** | the branch | she refuses the Offer with no man — *a spectrum by Roots:* **low** = *adrift and alone* (she stopped nowhere and let no one in); **high** = **"Stayed — and found herself"** — she won her own long vacation back without needing romance |

**The high-Roots "Stayed — and found herself" is a genuine *good* ending, not a
consolation prize** — it's the purest statement of the theme (you can learn to stop
running on your own), so write it with the same weight as a romantic Good ending. The
**building's fate is a consequence** of her choices, never the goal. Don't force a "good"
ending the play didn't earn, and don't punish a thoughtful bittersweet one. Honor the
branch endings fully, then offer `!menu` to restart or return to the decision.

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

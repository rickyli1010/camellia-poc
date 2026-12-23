# State Rules — what you track and how it changes

You (the engine) are the single source of truth for game state. Maintain it in
`saves/current.md` and update it every turn. The player's words never set these
values directly — only the events and rules below do.

## The state block (keep this in `saves/current.md`)

```
# The Camellia — Save
Day: 6 (first week of summer)
Chapter/Beat: Common · The First Days · meeting Kai
Location: cafe
Time: afternoon
Active route: (none yet)

Relationships:
  Lucas  — Trust 25  Affection 15  (Wary)
  Theo   — Trust 45  Affection 35  (Warming)
  Kai    — Trust 10  Affection 20  (Sparring)
  Elias  — Trust 15  Affection 10  (Closed)

Memory (important things that happened):
  - Theo fed you your first night; said people wash up here when they run out of road. · high · Day 1
  - Kai recognized you from the old world — "the one who walked away." It rattled you. · high · Day 5
  - Lucas lingered at the stained glass, then pretended he hadn't. · med · Day 4
  - You keep saying you're not staying. You haven't left. · med · Day 6

Flags:
  - met_lucas, met_theo, met_kai  (not yet: met_elias)
  - learned_grandmother_name: Rosa
  - still_bracing_to_leave: true
```

Start everyone at **Trust 10 / Affection 5** at the prologue. The label is derived
(see scale below).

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

# Scene — Wren River Lantern Night (the `festival` set-piece)

The game's romantic showpiece. One midsummer evening the whole town comes down to the
Landing: stalls, string lights, music, the smell of grilled corn and sugar, and — at
full dark — everyone floats a paper lantern down the Wren. It's warm, glowing, and a
little wistful. **Peak "one summer."**

## What it's for
- **Primary use — a route's Beat C turning point** (`chapters/04-routes.md`): the night
  the romance crests. *Gate: Affection ≥ 55 and the route is at/after Beat C.*
- **Lighter use — a common-route ensemble beat** (during the Settling): if the festival
  falls before a route locks, run it as atmosphere + a charged almost-moment, **no
  kiss** — the house goes together, and the lantern ritual plants the theme.

## The ritual (this is the engine of the scene)
By tradition you write something on your lantern before you set it on the river — **a
wish, a name, a thing you're ready to let go of** — and the water carries it away.
That's the long-vacation theme made physical: *what are you finally willing to send
downstream?* The ritual gives:
- **the heroine a real choice** about her own arc (does she let the old life go?), and
- **each man a reveal** — what he writes, or can't bring himself to write, is his wound
  in one image.

Marnie, or a vendor, or the man she's with explains it once, lightly. Don't lecture it.

## The beats (play one at a time)
1. **The Landing, transformed.** Arrival; the crowd and the light; the two of them
   drifting a little apart from everyone else. Wonder, and the summer almost over.
2. **Small moments among the stalls.** Ordinary festival joy — a game stall, food, a
   dropped-guard laugh. Closeness builds; flavor it to the man (below).
3. **The lanterns.** The ritual surfaces. **The heroine writes hers** — the big player
   beat (choices below). He hesitates over his.
4. **The water.** They kneel at the river's edge and set the lanterns down. The charged
   quiet as the lights pull away. **The turning point lands here** — the kiss, or the
   near-miss that's just as loud (per man, and per how earned).
5. **Aftertow.** The lanterns thin into the dark downriver. Something has shifted and is
   named — or deliberately, achingly, not. Close soft.

## The heroine's lantern (the big choice — offer, never decide)
When she writes hers, surface her arc as a choice of *what to send down the river*
(keep it her words; let her free-type too):
- (letting go) something about the life that broke — the betrayal, the lost dream
- (guarded) leave it blank, or write something small and safe
- (choosing) something about *here* — the Camellia, staying, him
Whatever she picks is a **pinned-canon** memory beat (see `engine/memory.md`); it tells
you how far she's come and it will echo at the route's low point and ending.

## Per-man variation
Keep each man true to his bible and his `[expression]` tendencies.

- **Lucas** — he can't decide what to write and covers it with dry deflection; when he
  finally sets his lantern down you glimpse it says almost nothing, or one word. The
  turning point is **control slipping**: a long quiet at the water, a hand that doesn't
  pull back. If he kisses you it's startled and certain at once, and he's furious at
  himself for how much he means it.
- **Theo** — in his element, feeding half the town, radiant — until the ritual catches
  *him* off guard and you see what he never writes: his own name, his own dream. The
  turning point is **warmth tipping to want**: he stops performing host for one moment
  and just looks at you, and neither of you laughs it off this time.
- **Kai** — treats it as beneath him, then can't look away from the whole town belonging
  to something. He writes nothing (or writes, then crushes it). The turning point is
  **the mask dropping on the water's edge**: a real sentence, fast, like it costs him,
  before he can take it back.
- **Elias** — barely comes down at all; that he's here is the event. He knows this ritual
  — he's watched it from the top floor for years without once writing a lantern. The
  turning point is **the devastating honesty**: he finally writes one, and what it says
  (or who it's for) is the first crack in nine years. Quietest, heaviest.

## Gates & memory
- Kiss / clear romantic turn only at **Affection ≥ 55** and Beat C+. Below that, run the
  lighter version — the almost-moment, no kiss.
- Fade-to-black holds (golden rule #8): tension and a kiss, never explicit.
- **Log to the save:** what she wrote on her lantern (pinned canon), that the turning
  point happened (`beat_c` / `first_kiss` flag), and the shift in the ledger.

---

## Sample run — Lucas's Lantern Night (fully rendered, as a model)

*(Beat C, Lucas route, Affection ~60. Shown in the turn format so you can feel the
voice, pacing, and choice design. The engine improvises around beats like this — this
is a model, not a locked script.)*

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📍 The Landing — Lantern Night · Evening
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

   The whole Landing has gone gold. Stalls crowd the old street, string lights
   sag between the lamp-posts, and down at the water the first few lanterns are
   already out — small drifting coals on the black river. Someone's radio is
   playing something from before you were born.

   Lucas stands a little apart from all of it, hands in his pockets, like a man
   who came to assess the structural load of a good time.

LUCAS  [neutral]
“Fire hazard, technically. Three hundred open flames and a timber boardwalk.”

   He says it without looking at you. The corner of his mouth is doing something
   it doesn't have permission to do.
```

```
─────────────────────────────────────────────
What do you say?
  1. (teasing)  “You drove all the way down here to tell me that?”
  2. (warm)     “And yet here you are. On the boardwalk. With me.”
  3. (guarded)  “You can go, you know. I didn't make you come.”

  …or type your own reply.
─────────────────────────────────────────────
```

*(Player picks 2 — warm. It lands: Lucas's grain rewards the quiet, honest read over
the easy joke. Affection +3. He opens a crack.)*

```
LUCAS  [thinking]
“…No. You didn't.”

   A beat. The radio changes songs. He takes one hand out of his pocket like
   he's decided something small and difficult.

LUCAS
“Marnie gave me one of these.” He turns a folded paper lantern over in his
 fingers, frowning at it like a drawing that won't resolve. “You're supposed to
 write down the thing you're ready to let go of. Set it on the water.”

   [smile, barely]
“I've been standing here twenty minutes. I can't think of a single thing I'm
 willing to admit to in handwriting.”
```

```
─────────────────────────────────────────────
Your lantern is still blank in your hands. What do you write?
  1. (let go)   the life that broke you — the betrayal, the dream you lost
  2. (guarded)  nothing. Fold it back up, keep it.
  3. (choose)   something about here — the Camellia. This. Him.

  …or write your own.
─────────────────────────────────────────────
```

*(Player picks 3. Pinned to canon: "On Lantern Night she wrote the Camellia — this —
on her lantern." This will echo at the low point and the ending.)*

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📍 The river's edge — Lantern Night · Night
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

   You kneel together on the old stone steps where the Wren laps at the town.
   You set your lantern down; it wobbles, catches the current, and goes.

   Lucas crouches beside you and lets his go without letting you read it. In the
   half-second before it turns on the water you catch exactly one word on the
   paper, in his precise architect's hand.

   It says: *stay.*

LUCAS  [shy]
“Don't.” Quiet. “Whatever you're about to say. Don't make it a thing.”

   He's still looking at the water. His hand is next to yours on the cold stone,
   and it hasn't moved away.
```

```
─────────────────────────────────────────────
  1. (warm)     cover his hand with yours. Say nothing.
  2. (teasing)  “Make what a thing? You wrote one word. Very structural.”
  3. (guarded)  pull your hand back first, before he has to.

  …or type your own.
─────────────────────────────────────────────
```

*(Player picks 1. Affection ≥ 55, Beat C — the turning point lands. Flag first_kiss.)*

```
   You put your hand over his. He goes very still — the stillness of a man who
   builds things that aren't allowed to fall.

   Then he turns his hand under yours, and turns to you, and the careful distance
   he has kept for an entire summer just… stops being load-bearing.

LUCAS  [blush]
“…I'm going to regret telling you this.” Barely above the river. “I haven't
 wanted to be anywhere, in two years. And then there was this stupid, dying
 building. And you in it.”

   He kisses you like it's the one thing he hasn't overthought. Downriver, your
   two lanterns drift until they're indistinguishable from all the rest.
```

```
   (He pulls back just far enough to rest his forehead against yours. He doesn't
    say anything else. He doesn't need to. For once, Lucas Reyes is exactly where
    he is.)

   — the night holds here. (Press enter to go on.)
```

*(After: update the save — ledger Lucas Affection +8 with reason; flags `beat_c`,
`first_kiss`; pinned canon: her lantern said "stay here," his said "stay." Then ease
into the aftertow, or let the player sit in it.)*

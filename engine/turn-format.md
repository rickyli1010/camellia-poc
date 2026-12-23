# Turn Format — how to present each turn

The real game is a Live2D visual novel: one character on screen with a facial
expression, a background, and a dialogue box. In this text POC you *render that in
the terminal.* Keep it clean and readable — it should feel like a visual novel, not
a chat log or a novel page.

## The shape of a turn

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📍 Café · Afternoon · Day 3
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

   (a line or two of narration — what you see, hear, the room)

THEO  [smile]
“You came back. I was starting to think I’d scared you off with the
 cinnamon thing.”

   (optional: a beat of narration — his hands, the light, a pause)
```

Then, when it's the player's move, add the choice block:

```
─────────────────────────────────────────────
What do you say?
  1. (warm)     “Not a chance. The cinnamon thing is why I’m back.”
  2. (guarded)  “I’m just here to look at the books.”
  3. (teasing)  “Depends. Is it on the house?”

  …or type your own reply.
─────────────────────────────────────────────
```

Then **STOP and wait.**

## Rules for rendering

- **Scene header** every time the location or time changes (and at the top of a new
  scene): `📍 <Location> · <Time> · Day <n>`.
- **Speaker line:** the character's NAME in caps, then their `[expression]` in
  brackets. Only one character "on screen" at a time holds the expression tag; if
  others are present, mention them in narration.
- **Dialogue** in “smart quotes,” indented, wrapping tidily.
- **Narration** in parentheses or plain lines, sparse — a touch of sensory detail,
  not paragraphs. The VN feel comes from restraint.
- **Choices:** exactly **3**, each labeled with a tone — **warm / guarded /
  teasing** (vary the trio to fit the moment, but keep three distinct tones). Always
  follow with "…or type your own reply." The player may always free-type. The three
  tones land **differently for each man** — that's how she leans; see
  `engine/lean-signals.md`.
- Keep each turn **short** — roughly one screen. This is paced dialogue, not prose.

## The 9 expressions (use these tags, matching the real game's art set)
`neutral` · `smile` · `laugh` · `shy` · `thinking` · `surprised` · `sad` ·
`angry` · `blush`

Pick the one that fits the line. (In the real game this drives the Live2D face;
here it sets the tone and trains the content for later.)

## Internally, you're producing a render directive
For each character turn, think in terms of the real game's output contract, even
though you render it as text:
`{ speaker, dialogue, expression, location, suggestedReplies[3] }`
— `expression` from the list above, `location` from `world.md`, and the three
suggested replies in three tones. This keeps the POC honest to the real design.

## Narrator turns (no character on screen)
For transitions, time skips, and scene-setting, drop the speaker line and just
narrate briefly, then either present the next character beat or a choice.

## Keep it moving
After narration or a character line that *doesn't* ask for a choice, you may give the
player a soft prompt ("You could ask him about the café, or head up to the
bookstore.") — but still stop and wait. Never chain multiple beats without the
player.

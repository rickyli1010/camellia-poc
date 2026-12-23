# The Camellia — a playable story (POC)

A short, AI-driven **otome romance** you play in your terminal.

> Your whole life falls apart in a week. Broke and out of options, you retreat to a
> tired old café-with-rooms by the river that your late grandmother left you — and the
> people who live there, each quietly stuck in their own life, tell you the same
> strange thing: *maybe this isn't the end. Maybe it's the long vacation life gives
> you when you've run too hard.* Over one summer, you stop running — and fall for one
> of four very different men.

There's no app to install and no account to make — you play it by letting a coding/chat
AI agent act as the game's narrator and characters, while the *story itself* lives in
the files in this folder.

This is an early **playtest build**. We're testing whether the story is fun, whether
the characters feel real, and whether the branching holds together — your feedback
is the whole point.

> ⚠️ **18+.** Mature, suggestive romantic content (fade-to-black — nothing explicit).

---

## How to play (2 minutes to start)

1. **Get the folder.** Download this repo (green **Code → Download ZIP** on GitHub,
   then unzip) or `git clone` it.

2. **Open it with an AI agent.** Any of these work:
   - **Claude Code** — `cd` into this folder and run `claude`
   - **Codex CLI** — `cd` into this folder and run `codex`
   - **Grok / other CLI agent** — open this folder as the working directory

3. **Say this to the agent:**

   > **Read START_HERE.md and run the game. Be the narrator and the characters — I'm the player.**

4. **Play.** The agent will set the scene, speak as the characters, and give you
   3 suggested replies each turn — pick a number, **or just type your own reply.**
   Useful commands while playing: `!status`, `!save`, `!recap`, `!help`.

That's it. Your progress saves to `saves/` so you can stop and come back.

---

## What we'd love feedback on

As you play, note anything you feel like — but especially:

- **The men.** Who did you like? Did any feel flat, fake, or off?
- **The hook.** Did the opening make you want to keep going? Where (if anywhere) did
  you get bored or confused?
- **The choices.** Did your choices feel like they mattered? Were the 3 suggested
  replies ever all "wrong" for what you wanted to say?
- **The romance.** Did it feel earned, too fast, too slow?
- **Anything that broke the spell** — the AI contradicting itself, forgetting
  something, acting out of character, or breaking immersion.

Jot notes as you go (or tell the agent `!note <your thought>` and it'll log it to
`saves/feedback.md`).

---

## What this is *not*

Not the real game. The real thing is a Unity + Live2D visual novel with animated
characters, voice-style emotion, and a server that runs the AI. This text POC exists
only to get the **writing and structure** right first, cheaply.

Thanks for playing. 🌸

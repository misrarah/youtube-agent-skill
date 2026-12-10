---
name: yt-script
description: >-
  Write a YouTube video script from a raw idea - hook options off 21
  formulas, scored, then the full spoken script with the retention beats
  marked. Use whenever the user wants a video script, a hook, an opening
  line, "what should I say", "write my next video", or is about to record
  and does not have the first fifteen seconds yet.
---

# yt-script

One idea into a script somebody finishes.

Two tools live in this folder and both actually run. Use them. Do not eyeball the hook.

```bash
python3 hookscore.py hooks.txt              # rank your hook options
python3 hookscore.py --hook "one line"      # score a single one
```

## Before you write

1. **Load the channel profile.** Use the `yt-channels` skill (in a repo checkout:
   `../yt-channels/SKILL.md`). Settle which channel this is for - Misra Ji Decodes (Hindi),
   MisraGDecodes (English) or a DoubleCheck guest spot - and read that channel's file, plus
   `channels/hindi.md` for anything in Hindi. A script in the wrong voice or the wrong language is
   worse than no script, because Rahul has to read it out loud. If a section the task needs is
   marked TO FILL, ask for three of his own videos and infer it; do not invent a voice.
2. Never invent a number, a result or a source. If a figure would strengthen it and you do not have
   one, ask for it or write the line without it.

## The shape

**The first 15 seconds is the whole job.** It does three things or the video leaks: confirm the
click the title promised, open a question the viewer cannot close, and prove the payoff exists.

1. **Hook.** Write FIVE against [the 21 formulas](hooks.json), run them through `hookscore.py`,
   keep the top two, and show the user both with their scores. Never hand over one hook.
2. **The turn** (0:15-0:45). Say what the video is going to do, in one sentence, and start doing it.
   No channel intro, no "before we get started", no subscribe pitch. Those are the single most
   common cause of the 0:30 cliff.
3. **The body.** One idea per beat. Mark each beat with what is ON SCREEN, not just what is said -
   a talking head with nothing to look at is a podcast. Use the channel file's mark-up:
   `[ON CAMERA]`, `[NARRATION over ...]`, `[ANIMATION: ...]`, `[NEWS CLIP: source, what it shows]`,
   `[SCREEN: ...]`. For animated episodes, Rahul narrates; keep other characters' lines to a minimum
   unless he asks for dialogue.
4. **The payoff.** Deliver the thing the hook promised, explicitly, and say that you are delivering
   it: "that is the prompt, it is in the description".
5. **The close.** One ask. Not three.

## Per channel

- **Misra Ji Decodes** - the whole script in Devanagari, per `channels/hindi.md`. `hookscore.py`
  reads Hindi, but it was calibrated on English hooks: show the panel as a checklist of the five
  properties and pick the hook on judgement, saying so.
- **MisraGDecodes** - re-write, do not translate. Ask which audience this English version is for
  if the channel file still says it is undecided.
- **DoubleCheck** - talking points for Rahul's guest segment, not a full script (see
  `channels/doublecheck.md`). No hook panel; the host opens the segment.

## What to hand back

- the two best hooks with their scored panels
- the script, beat by beat, with the on-screen mark-up on every beat
- the runtime estimate at the channel's measured speaking rate (see its channel file; if it is
  still unmeasured, give a range and say so - 150 wpm is an English figure, not a Hindi one)
- one line naming which formula the winning hook used and why it fits this idea

## The gate

Nothing here publishes. This skill writes and you publish. Every output ends in a block the user
copies, and the last line of every run is the question: **ship it, or change it?**

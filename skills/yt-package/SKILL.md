---
name: yt-package
description: >-
  Write and lint the title and thumbnail for a YouTube video as one pairing,
  checking truncation, duplication and vagueness before publish. Use for
  "title ideas", "what should I call this", "thumbnail text", "my CTR is
  bad", packaging, or any request to rename or repackage an existing video.
---

# yt-package

The title and the thumbnail are ONE unit. Writing them separately is why most packaging fails: the
thumbnail repeats the title, and half the click surface says the same thing twice.

```bash
python3 title.py --title "..." --thumb "AI RAN IT"
python3 title.py titles.txt            # one per line, ranked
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

## Rules the tool enforces, and why

- **60 characters** is where desktop search truncates, **40** is a mobile home feed. Both are
  reported because they fail differently: a desktop cut loses the tail, a mobile cut can lose the
  subject.
- **The thumbnail must not repeat the title.** Different words, same promise.
- **Three words maximum on the thumbnail.** At feed size a fourth word is a grey smear.
- **A number, a name or a date** beats every adjective available to you.
- **Two all-caps words is the ceiling** before a title reads as spam.
- **Devanagari** is measured in visible characters, not code points, so a matra does not count as a
  letter. The limits are still approximate for Devanagari - check the real title in a mobile preview
  before publishing.

## Write ten, keep two

For Misra Ji Decodes, write the titles in Devanagari with acronyms in Latin letters (UPI, OTP), and
let one Latin keyword carry the search term where it fits (see `channels/hindi.md`). For
MisraGDecodes, write English titles for the audience named in its channel file.

Generate ten titles, run them all through `title.py`, show the user the top three with their scores
and the specific issue on each. For the winner, write the thumbnail brief: the expression, the
framing, the three words, and what the background has to do to hold contrast at feed size. Devanagari thumbnail text needs a
heavier weight and more size than Latin text to survive at feed size; say so in the brief.

## The gate

Nothing here publishes. This skill writes and you publish. Every output ends in a block the user
copies, and the last line of every run is the question: **ship it, or change it?**

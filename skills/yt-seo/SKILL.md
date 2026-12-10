---
name: yt-seo
description: >-
  Write the description, tags and search-facing text for a YouTube video,
  aimed at the query a real person types. Use for "write my description",
  "tags", "SEO", "help this video get found", "nobody is finding this".
---

# yt-seo

Search is a smaller lever than packaging and a bigger one than people think for evergreen videos.
For a video aimed at the subscriber feed, say so and spend the effort on `/yt-package` instead.

## Before you write

1. **Load the channel profile.** Use the `yt-channels` skill (in a repo checkout:
   `../yt-channels/SKILL.md`). Settle which channel this is for - Misra Ji Decodes (Hindi),
   MisraGDecodes (English) or a DoubleCheck guest spot - and read that channel's file, plus
   `channels/hindi.md` for anything in Hindi. A script in the wrong voice or the wrong language is
   worse than no script, because Rahul has to read it out loud. If a section the task needs is
   marked TO FILL, ask for three of his own videos and infer it; do not invent a voice.
2. Never invent a number, a result or a source. If a figure would strengthen it and you do not have
   one, ask for it or write the line without it.

## The description

- **The first two lines are the only ones anyone reads.** They show above "...more" and they are
  the search snippet. Say what the video gives them, in the words they would have typed.
- Then the link or the resource, if there is one, so it is above the fold.
- Then chapters (`/yt-chapters` writes them).
- Then the long version: what is covered, who it is for, what it assumes.

## Tags, honestly

Tags are a weak signal and YouTube has said so. Use them for disambiguation - spellings, the tool
names, the abbreviations people actually type - and stop. Fifteen is plenty. A wall of tags is not
a strategy and stuffing unrelated ones is against the terms.

## The query test

For Misra Ji Decodes, the three queries are one in Hindi (Devanagari), one in romanised Hinglish and
one in English, because Indian viewers search all three ways. The description's first two lines
should carry the Devanagari query and work in the romanised and English spellings naturally lower
down. Tags are where the alternative spellings go.

Before handing anything over, write the three search queries this video should win, and check the
title and first two description lines contain the words in those queries. If they do not, the
problem is the title, not the description.

## The gate

Nothing here publishes. This skill writes and you publish. Every output ends in a block the user
copies, and the last line of every run is the question: **ship it, or change it?**

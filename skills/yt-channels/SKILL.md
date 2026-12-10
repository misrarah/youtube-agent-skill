---
name: yt-channels
description: >-
  Rahul's channel profiles - Misra Ji Decodes (Hindi), MisraGDecodes
  (English) and his guest spots on DoubleCheck - with each channel's voice,
  language rules, formats and idea sources. Every other yt- skill loads this
  first. Use directly for "which channel is this for", "update my voice
  file", or any YouTube work where the channel matters.
---

# yt-channels

The shared profile every `yt-` skill reads before writing anything. The original pack assumed one
creator with one voice in one language. Rahul runs two channels in two languages and guests on a
third, so **the first job of every skill is to settle which channel the work is for.**

## Step 1 - pick the channel

| channel | handle | language | read |
| --- | --- | --- | --- |
| Misra Ji Decodes | @misrajidecodes | Hindi / Hinglish, Devanagari | [channels/mjd.md](channels/mjd.md) |
| MisraGDecodes | @MisraGDecodes | English | [channels/mgd.md](channels/mgd.md) |
| DoubleCheck (guest) | cousin's channel | Hindi | [channels/doublecheck.md](channels/doublecheck.md) |

If the request does not say, infer it from the language of what was pasted (Devanagari or Hindi
speech → Misra Ji Decodes; English → MisraGDecodes). If it is still unclear, ask one short question.
Never blend two channels' voices into one script.

The same story often runs on more than one channel: DoubleCheck takes the news angle, and Misra Ji
Decodes takes the longer-shelf-life explainer that uses the news as its hook. When a request is
"make this for both", produce a separate version per channel, not one translated into the other.

## Step 2 - read the channel file, then the shared rules

Every channel file has the voice profile (who the viewer is, how Rahul talks, words he never uses,
what he will not claim, format). Sections marked `TO FILL` are not yet written: if the task needs one,
ask Rahul for **three of his own videos** (or their transcripts), infer that section from them, and
show him the text to paste into the file. Do not silently invent a voice.

Then read [channels/hindi.md](channels/hindi.md) for any Hindi work - script, title, description or
comment reply. It covers Devanagari, Hinglish loanwords and what the Python tools can and cannot
judge in Hindi.

## Shared rules for every channel

- **Never invent a number, a result or a source.** Fraud and cybercrime stories live or die on
  being right. If a figure would help and you do not have one with a source, ask for it or write the
  line without it. Name the source on screen or out loud when a figure is used.
- **Free first.** Prefer what costs nothing: transcripts and audience-retention CSVs exported from
  YouTube Studio, public channel pages, web search. vidIQ is on the free plan with very few credits -
  only use a vidIQ tool that costs credits when Rahul asks for it, and say what it costs first.
- **Keep channel work in the channel-brand Google account,** never his personal one. The idea
  journal lives there.
- **Nothing publishes.** Every skill writes; Rahul uploads. End every run with a block he can copy
  and the question: **ship it, or change it?**

## Idea sources

Read these before planning or picking a topic, when they are available in the session:

1. **YouTube Idea Journal** - a Google Sheet in the channel-brand Google account that tracks ideas
   across all channels. Read it with the Google Sheets / Drive connector. When a new idea comes up
   in a session, offer to add it as a row rather than letting it live only in the chat.
2. **The cybercrime / fraud research report** - a recurring scheduled report that sources stories for
   Misra Ji Decodes and DoubleCheck. Use the latest one for news hooks.
3. **Comment questions** from `/yt-comment` - repeated questions are next video topics.

## Updating this skill

The channel files are the place to record Rahul's voice. In a repo checkout, edit
`skills/yt-channels/channels/*.md` and commit. Where the skill is installed in Claude, it is read
only: draft the new text, show it, and update the skill when Rahul asks.

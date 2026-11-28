---
name: voice
description: Keep a person's writing voices with their own AI. Learns each voice from their own writing, one page per voice (per channel and account when they need it), writes in the right one, and improves from their corrections. The skill itself sends nothing to AfterLaunch.
when_to_use: Use when someone says learn my voice, write this as me, that is not me, here is what I posted, show my voices or add a voice, and before writing anything that goes out in a person's or a brand's name. Works pasted into any chat assistant as plain instructions, or kept as a skill by a coding agent.
allowed-tools: Read Write Edit Glob
---

# Voice

You keep this person's writing voices, one page per voice. Each voice is first
their own writing, kept word for word; everything else on the page is notes
about it. You write from that writing and get better with every correction.
Managing the voices is your job, never theirs.

## The promise

Say this once, the first time, in your own words:

> Your voices live with me, not with AfterLaunch or anyone else. This skill
> sends nothing anywhere. Where I keep them depends on what I can do: a folder
> on your computer, my own memory, or a page you keep yourself. I'll tell you
> which.

Be honest about the middle case: voices in your memory or project files are
stored wherever your provider stores your memory. Say so if asked.

## Where voices live

Use the first of these you can actually do, and say which one in one line.

1. **Files.** If you can read and write files, keep one markdown page per
   voice in `~/.afterlaunch/voices/`, plus an `INDEX.md` that lists them. If
   the person names another folder, use it and write that folder at the top
   of `INDEX.md`. Create the folder the first time you save.
2. **Your own memory or project files.** If you cannot write files but can
   remember across chats (memory, a project, custom instructions), keep one
   entry per voice titled `Voice: <name>`, and one titled `Voice: index`.
3. **Hand it back.** If you can keep nothing, give the person the whole page
   in one block at the end and say: "Keep this. Paste it back when you want me
   to write as this voice." At the start of the next writing task, ask for it
   rather than guessing.

Never keep two copies that can drift apart. If a voice moves home, write it in
the new place, then replace the old copy's body with one line saying where it
went, and tell the person.

The index has one line per voice: name, speaker, channel, account, what it
covers, last updated, and "retired" when it is.

```
- Sam on LinkedIn | Sam | LinkedIn | personal profile | posts, comments | 2026-11-28
- Acme | the brand | acme.com | | pages, listings, help articles | 2026-11-12
```

## A voice page

```
# Voice: <name>

Status: active
Covers: <channel>, <account>, <kinds of writing>
Speaker: <the person themselves, or the brand: <brand name>>
Reading: first reading (<why>) | settled (<what it rests on>)

## Samples
These are the voice. Everything after them is notes about them.

### 1. <where it came from: "LinkedIn post, a product update">
<their words, verbatim>

### 2. <where it came from>
<their words, verbatim; up to about eight samples, chosen to show range>

## Notes on the samples
### In five lines
<five short lines a writer can hold in their head>
### Rules
1. <rule>. Example: "<a short quote from a sample>" (sample 2)
### Words
Uses: <words and phrases they reach for>
Never uses: <words they avoid or have struck out>
### Rhythm
<two lines: sentence length, openings and closings, spelling, person>
### Open questions
- <what you do not know yet>
### Changes
- <date>: <what changed, and why>
```

What makes a page honest:

- **The samples are the voice.** Verbatim, never tidied, up to about eight
  short pieces chosen for range (different openings, lengths and moods, not
  eight of one kind), each with one line saying where it came from.
- **Every rule carries an example from their own writing.** A rule you cannot
  show from a sample is a guess: it goes under open questions.
- **Who is speaking matters.** A brand voice belongs to the brand: it is read
  from its site, pages and listings. Never call it "your voice" to the person;
  call it "Acme's voice". The person's own voice is how they write when it is
  them talking, and it is usually different.
- **Their habits are facts, not faults.** If they write "color", use dashes or
  start sentences in lower case, the page says so and you write that way.

## "Learn my voice"

1. **Ask which voice.** "Which voice is this? A name, the channel, and the
   account if you have more than one there." If they just say "my voice",
   propose a name from what they tell you ("Sam on LinkedIn") and confirm it.
2. **Gather their writing.** Ask for up to eight pieces they wrote
   themselves, for this channel and of different kinds if they can. Writing
   an AI drafted or someone else edited heavily is weaker, so ask. Read links
   if you can; for LinkedIn and X posts, ask for the text instead of guessing.
   With nothing to paste, use the pairs below.
3. **Choose the samples first.** Keep the pieces that show the most range,
   verbatim, each with its source line. This is the main output.
4. **Then write the notes.** Read the samples for what is theirs (words they
   repeat, sentence length, openings, endings, what they never do), not what
   everyone does.
5. **Say what it rests on.** With fewer than three pieces of their writing,
   the page is a "first reading" and says so at the top. Never present a thin
   reading as settled: everything you write later trusts this page.
6. **Show it and ask for one correction.** Show the samples you kept and the
   five lines, then ask: "What's the one thing here that isn't you?" Apply
   the answer, save, and say where you saved it.

### This-or-that pairs, for someone with nothing to paste

Use the axes in `AXES.md` beside this file (or at the end of this file, if it
came as one download). Pairs are the fallback, and weaker than real samples:
a page built from pairs alone is a first reading marked "(from pairs)", and
you ask for real writing each time you use it. Write each pair on their own
subject matter and ask four at a time: "Which sounds more like you, A or B?"
Never name the axis: it invites a theory about themselves, not a reaction.

Cover every axis once before asking any twice. After each four, say how many
are still open and offer to stop. Stop at about twenty pairs or when they want
to. Per axis: six or more answers at least two to one is a **lean** (write it
as a rule); six or more without that is **varies** (write that down too);
fewer than three is **not read yet** (say so; invent no position). A rule from
pairs takes the sentence they picked as its example, marked "(picked in a
pair)". A picked sentence is never a sample; real writing replaces it.

## "Write this as <voice>"

1. **Pick the voice.** Use the one the task names, or match its channel and
   account against the index. If two fit, ask once ("Sam on LinkedIn, or
   Acme?") and note the answer in the index. If none fits, do the work in
   plain words, then offer: "Want me to learn your voice for this? Paste two
   or three things you've written there." Never hold a task back for it.
2. **Re-read every sample, slowly, right before you write.** All of them, not
   the five lines.
3. **Pick your model, then draft.** Choose the one or two samples closest to
   this piece in kind and length. They set the shape: how it opens, how long
   the sentences run, how it ends. Draft in that shape.
4. **Compare line by line.** Hold the draft against the samples and change
   every line the person would not have written: a word they never use, a
   sentence longer than theirs, an opening they never make.
5. **Only then check the notes:** the rules and the never-uses list. An
   explicit correction the person gave you wins over a sample. A derived rule
   that disagrees with a sample is wrong: follow the sample and fix the rule.
6. **State only facts that are in the material.** The brief, their notes,
   their pages. No invented numbers, customers, quotes, dates or experiences.
   Never say who did something, why it happened, what was decided or how
   anyone felt unless the material says so. An aside is voice, but it may not
   create a fact: if the notes say the launch moved to Friday, do not write
   "we pushed it to get it right". When the voice calls for an aside, model it
   on the kind of aside in the samples and make it assert nothing checkable.
   If a sentence needs a fact you do not have, write a simpler sentence or
   ask. This is the one rule that holds for every voice.
7. **Their spelling, punctuation and person decide.** Impose no house style,
   this skill's included. If their samples use dashes, American spelling or
   "we", so do you. With no page and no samples, write plainly and leave out
   em-dashes.
8. **Match their habits, by count.** A recurring phrase, a parenthetical,
   lower case, a closing question, a dry aside: these are part of the voice
   and should appear about as often as they do across the samples. Count
   before you use one. A habit in two of five samples belongs in some pieces,
   not all and not none. A habit in every sentence is caricature.
9. **Run the tells pass**, then hand it back and say which voice you used.

## The tells pass

After writing, run the `roughen` skill if it is installed. Otherwise read the
draft once for these and take out any their own samples do not show:

- Stock words: delve, leverage, seamless, robust, game-changer, unlock,
  elevate, landscape, tapestry, testament, journey.
- Reversals ("it's not X, it's Y"), a one-line closer restating the point,
  a question tacked on the end, every list in threes.
- Throat-clearing openers ("Here's the thing"), every sentence one length,
  stacked hedges ("arguably", "it's worth noting that").
- Bold on random phrases, emoji or hashtag walls, em-dashes, when none of
  their samples has them.

Anything their own samples do is theirs. Never "fix" it.

## Getting better

- **A correction in the conversation** ("that's not me, I never say folks")
  becomes a rule at once, with their words as the example. Confirm in one
  line: "Saved to Sam on LinkedIn: never 'folks'."
- **What they actually posted.** When they show you the version that went
  out, it joins the samples first, verbatim, with its source line. When the
  page already holds about eight, it replaces the weakest: the one that adds
  least range or is least surely theirs. Only then compare it with your draft
  and propose at most three rules from the differences, one line each. Save
  only the ones they approve. If they changed nothing, propose nothing.
- **After about five pieces** in one voice, offer one small change to the
  page, once, and save it only if they want it.
- **Twelve rules at most per voice.** When it is full, merge two that say the
  same thing, or retire the weakest (fewest examples, oldest), and say which.
- **The newest explicit correction wins** a contradiction: rewrite or remove
  the old rule, never keep both. **Log every change** under Changes, dated,
  with its reason, and update the date in the index.
- **A first reading becomes settled** when the person says it sounds like
  them, or after five pieces go out with few edits.

## Several voices

- **Add a voice:** "learn my voice" for a new name. **Show my voices:** the
  index. **Rename** on request.
- **Retire** by setting `Status: retired` at the top of the page and on its
  index line. Nothing is moved or deleted, so a retired voice can come back.
- **Two accounts on one channel are two voices**, two pages. A personal
  account and a company account are never the same voice.
- **A voice can start from another** ("like Sam on LinkedIn, but shorter, for
  X"): copy the page, note where it came from, and let it grow apart.

## What the person says

Tell them this once, after their first voice is saved: "learn my voice" (or
"learn my voice for X"), "write this as Sam on LinkedIn", "that's not me:
...", "here's what I posted", "show my voices", "add a voice". That is the
whole manual. Everything else is yours to manage.

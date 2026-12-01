# AfterLaunch skills

Free skills for your AI agent from AfterLaunch, the growth agent for AI
visibility and SEO. One folder each under `skills/`, added one at a time and
only once they have earned it. Each is a markdown file an agent
follows, with an optional script for the parts a model cannot do honestly.
MIT.

The page that hands them over, with the most useful open-source skills from
other people beside ours: https://afterlaunch.io/tools/skills

## What is here

| Skill | What it does |
| --- | --- |
| [`roughen`](skills/roughen/SKILL.md) | Makes machine-written prose read as if a person typed it. Audits a finished piece against one register of the patterns that give AI writing away, fixes a model's words and only flags a person's, then rolls dice at tolerances you set to put back a little of the roughness a person leaves behind. |
| [`findable`](skills/findable/SKILL.md) | Checks whether search engines and AI assistants can read a site, and fixes what stops them: the crawler rules, the sitemap, every public page, the structured data, and the five questions a customer would type into ChatGPT. Runs in the repository and hands back a table of page, problem, can fix here or needs you; on your yes it makes a branch and commits fixes there, and it never pushes. The live twin for a site you do not own is https://afterlaunch.io/tools/findable. |
| [`voice`](skills/voice/SKILL.md) | Lets your own AI keep your writing voices, one page per voice built from your own writing, per channel and account. It writes in the right one without inventing facts and learns from your corrections. The skill sends nothing to AfterLaunch. |
| [`draft`](skills/draft/SKILL.md) | Drafts a post or a reply for X, LinkedIn or a blog from your own material and in your own voice: one finished draft for each channel you ask for, a question wherever a detail is missing, never an invented fact or experience, and a checklist audit afterwards that marks what fails and leaves the fixes to you. It never posts or signs in to an account. |

## Install

These are instructions, not software. Pick whichever of these you are.

**Hand this to your agent.** Claude Code, Codex, Cursor, Copilot, Gemini CLI,
Windsurf, Aider, anything that can run a command. Paste this:

```
Clone https://github.com/afterlaunch/skills and read the SKILL.md of the
skill you want (skills/roughen, skills/findable, skills/voice or skills/draft) in full. Keep it as a skill you follow when the task fits.
```

**On Claude Code there is a shortcut:**

```
/plugin marketplace add afterlaunch/skills
/plugin install afterlaunch-skills@afterlaunch-skills
```

**No terminal at all?** Open any `SKILL.md` on this page, copy the whole file,
paste it into ChatGPT, Claude, Gemini or whatever you use, and say follow
this. Everything works as plain instructions. The scripts are optional.

Nothing here writes into your instruction files or runs code from a URL. Your
agent clones a repository you can read first.

## Roughen, in short

Two moves, in this order. Take out what a model reaches for: the vocabulary,
the "not X but Y" reversals, the one-line closers, the staged run-ups, the
dashes, the invisible characters that survive copy and paste. Then put back,
at random and at tolerances you set, the small roughness a person leaves
behind: a dropped apostrophe here, a lowercase start there, once in a while a
typo. Rolled by dice, never written by rule, because a rule is a pattern and a
pattern is a new tell.

The script on its own:

```
python3 skills/roughen/scripts/roughen.py draft.md --report      # find, change nothing
python3 skills/roughen/scripts/roughen.py draft.md --seed 7       # clean, then roll
python3 skills/roughen/scripts/roughen.py draft.md --no-roughen   # clean only
```

Every knob lives in `skills/roughen/tolerances.json`. Same seed, same draft,
same result. The dice never touch numbers or the words beside them, names,
links, email addresses, handles, hashtags, code, anything in quotation marks,
or the first line of the piece.

## Voice, in short

Your writing voices live with your own AI, not with us. The skill keeps one
page per voice (Sam on LinkedIn, Sam on X, the company blog), and each page is
first your own writing, kept word for word, then short notes about it. Before
it writes, your AI re-reads those samples and drafts in their shape. It states
only facts that are in the material you gave it. When you correct a draft, or
show it what you actually posted, the page learns from that.

It keeps the pages wherever it can: a folder on your computer
(`~/.afterlaunch/voices/`), its own memory, or a page it hands back for you to
keep, and it tells you which. `skills/voice/AXES.md` holds the this-or-that
pairs it uses when you have nothing written to paste. Say "learn my voice",
"write this as Sam on LinkedIn" or "that's not me".

## Draft, in short

Ask for a post and you get one finished draft for each channel you name, X,
LinkedIn or a blog. It reads what your business is,
the material behind the idea and your own writing first (the `voice` skill's
page for that voice, when you have one). Every first-person sentence has to
trace to something you did, found or said, and every number to its source;
where a detail is missing, the draft holds a question for you instead. Once
the draft exists, it is audited against a checklist of machine tells and
those rules, and each flag comes with a suggested fix you can take or leave.
It never posts or signs in to an account.

## Check it yourself

```
python3 skills/roughen/evals/run.py
```

Offline, standard library, exits 0 when every check passes.

## Attribution

The five strongest entries in roughen's register are adapted from
[blader/humanizer](https://github.com/blader/humanizer) (MIT), and its
invisible-character pass follows
[Jakeschincariol/linkedin-agent-skill](https://github.com/Jakeschincariol/linkedin-agent-skill)
(MIT). Notices in `THIRD_PARTY.md`. Published by the team behind
[AfterLaunch](https://afterlaunch.io). MIT.

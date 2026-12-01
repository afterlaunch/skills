# For any agent

Every skill in this repository is a folder under `skills/` with a `SKILL.md`
you follow literally. Read the whole file before running one.

## roughen

`skills/roughen/SKILL.md` audits a finished piece of prose for the patterns
that give machine writing away, fixes a model's words or flags a person's,
then runs a dice pass at the tolerances in `skills/roughen/tolerances.json`.
The script at `skills/roughen/scripts/roughen.py` is optional and needs only
Python 3. Use `--report` to find without changing, and `--seed` so a run can
be repeated. Show the writer every change the dice made; any one may be
refused. Never add roughness by hand, never invent a fact to make a piece
sound lived in, and never rewrite words a person wrote themselves.

## findable

`skills/findable/SKILL.md` checks whether search engines and AI assistants
can read the repository's site and fixes what stops them. Five steps, in
order: the crawler rules in robots.txt, the sitemap, every public page (a
unique title, a description, one h1, and main text in the HTML the server
sends rather than after a script runs), the structured data on the home and
pricing pages, and the five questions a customer would type into ChatGPT
before they had heard of the product, with the page that answers each.
Change nothing until the person says yes: first hand back a table of page,
problem, can fix here or needs you. On their yes, make a branch called
findable-fixes and fix what you can on it, in small commits. Do not push. No
script; everything is instructions.

## voice

`skills/voice/SKILL.md` keeps a person's writing voices, one markdown page per
voice (per channel and account), in `~/.afterlaunch/voices/` with an
`INDEX.md` when it can write files, otherwise in its own memory, otherwise
handed back to the person. Each page holds their own writing verbatim first
and notes about it after. Re-read every sample before writing, state only
facts that are in the material, let their samples decide spelling and
punctuation, and turn each correction into a rule (twelve at most per voice).
`skills/voice/AXES.md` holds the axes for the this-or-that pairs. No script.
Nothing goes back to AfterLaunch.

## draft

`skills/draft/SKILL.md` drafts a post or a reply for X, LinkedIn or a blog:
one finished draft per channel asked for, from what the business is, the
material behind the idea and the person's own writing (the `voice` skill's
page when there is one). First person only for what the person actually did,
found or said; every number with its source; a missing detail left as
`{{ask: ...}}` and asked. After the draft exists, audit it against the
checklist in the skill and report flags with one suggested fix each; never
rewrite on the strength of a flag. `FORMATS.md`, `HOOKS.md` and `STYLE.md`
beside it are optional examples and craft notes. No script. Never post,
schedule, message or sign in to any account.

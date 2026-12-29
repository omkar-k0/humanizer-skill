# Humanizer

An agent skill that strips AI-sounding patterns from text and writes plain,
direct prose. It works as a lint: 25 coded patterns, and every edit cites the
code that caused it.

It has two modes:

- **Diff-Pass** takes a text you already have. It returns a violation count,
  a table of each exact phrase with its replacement and code, a list of
  sentences it left alone on purpose, and the clean text.
- **Write** produces new text that already obeys every code.

Diff-Pass changes style only. Meaning, facts, names, numbers and the order of
ideas stay as written; a sentence that cannot be fixed without changing its
meaning is flagged, not edited.

## The codes

| Set | Codes | What they cover |
| --- | --- | --- |
| Core rules | R1 to R10 | Em dashes, filler phrases, reflexive triplets, compulsive summaries, hedging stacks, empty intensifiers, chat openers, symmetric rhythm, corporate abstractions, preamble and postamble |
| Wider catalogue | C1 to C15 | Contrast framing ("not X, but Y"), staged reveals, signposting, quotable closers, self-answered questions, sincerity markers, inflated significance, vague attribution, trailing analysis, synonym cycling, staccato fragments, chat residue, copula avoidance, decorative formatting, unasked reassurance |

The full wording of each code is in
[`skills/humanizer/SKILL.md`](skills/humanizer/SKILL.md).

## Add it

The skill is one Markdown file with no scripts, no network access and no
dependencies. Read it before you add it; that takes two minutes.

**By hand, for Claude Code.** Copy the folder into your skills folder:

```sh
git clone https://github.com/omkar-k0/humanizer-skill.git
mkdir -p ~/.claude/skills
cp -R humanizer-skill/skills/humanizer ~/.claude/skills/humanizer
```

For one project only, copy it to `.claude/skills/humanizer` inside that
project instead.

**With the `skills` command line tool** (published by Vercel Labs, run through
`npx`), which also supports other agents:

```sh
npx skills add omkar-k0/humanizer-skill
```

**In the Claude apps.** Zip the `skills/humanizer` folder and upload it under
Settings, Capabilities, Skills.

## Use it

Ask in plain words, or name the skill:

```text
Humanize this: <your text>
Does this sound like AI? <your text>
/humanizer write a short LinkedIn post about <topic>
```

The skill was written for and checked with Claude Fable 5.2. Other models that
read agent skills can use it; results there are untested.

## Examples

[`examples/`](examples/) holds three AI-sounding texts and the unedited output
of a Diff-Pass on each.

## Change it

The codes are the skill. To propose a change, open a pull request against
`skills/humanizer/SKILL.md`:

- A new pattern gets the next free code, a one-line definition with two or
  three example phrases, and the action to take. Say whether it is mechanical
  (exact match, always edited) or judgment (edited with a stated reason).
- Codes are never renumbered, so diffs people already have keep their meaning.
- Add or update a file in `examples/` that shows the change working.

To fit the skill to your own style without a pull request, fork the repository
and edit the lists.

## License

MIT. See [`LICENSE`](LICENSE).

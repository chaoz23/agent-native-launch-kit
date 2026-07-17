# Asset templates

Feed each template to a cheap local model for a first draft, then edit. Context
fields matter:

```
TOOL: <name>
ONE-LINER: <x>
PROBLEM: <as the sufferer phrases it>
DIFFERENT: <wedge>
GUARANTEES: <deliberate design constraints — sell these, never list as limitations>
LIMITATIONS: <actual limitations only>
QUICKSTART: <uvx one-liner>
LINK: <repo url>
```

Notes: always give a title character budget (HN ≈ 80) or the model reuses the
one-liner verbatim as the title; always split GUARANTEES from LIMITATIONS or
design constraints get misfiled as weaknesses; for X, add "no hashtags, no
emoji, first person singular" or small models emit recognizable slop. Body
prose is ~80% usable; titles need a synthesis pass.

**Verify the draft actually came back before you depend on it.** Local-model
draft pipelines fail *silently* — empty output with a zero exit code — often
enough that "the batch ran" is not evidence it produced text. Check the output is
non-empty (and looks like the ask) before building on it; fall back to drafting
directly rather than shipping a blank. A launch packet with empty draft sections
is worse than one you wrote by hand.

## Show HN

```
Show HN: <tool> – <concrete one-liner, no adjectives>

<2–4 sentences: the problem, what it does, the one thing that's different.>
<Copy-paste quickstart (the uvx/npx one-liner).>
<Link. What feedback you want. That you built it / will be in comments.>
```

## Reddit (story-first)

```
Title: I built a tool to <do X> because <pain> — <tool>

Body: <the real story of the pain>. <what it does in 2 lines>.
<quickstart one-liner>. <honest limitations>. <ask for feedback / what to add>.
<link at the end, not the top>
```

## X thread

```
1/ <problem hook — no link>
2/ <what it does + a demo GIF/asciinema>
3/ <the strongest design guarantee, stated as a rule>
4/ <the agent-native angle: uvx one-liner / spec implementable by agents>
5/ <link + "PRs welcome">
```

## MCP registry submission (per registry schema)

```json
{
  "name": "<tool>",
  "description": "<trigger-phrase-rich, problem-first>",
  "repository": "<repo url>",
  "install": "uvx <tool>",
  "transport": "stdio",
  "tools": ["<tool_name from tool.json>"]
}
```

## Demo GIF (vhs)

```
brew install vhs   # if absent
# Narrative that sells a verdict tool: FAIL → apply the exact fix it gave → PASS → echo $?
# Tape gotchas:
#  - ASCII only in typed comments — em-dashes get scrambled by the shell line editor
#  - Width 1080 / FontSize 15 avoids wrapping long output lines
#  - verify with: ffmpeg -sseof -1 -i demo.gif -vframes 1 end.png
#    (image preview of a GIF shows only the first frame — always inspect the END frame)
# Commit demo.gif to repo root; reference right under the intro.
```

## Upstream example PR plan

```
Target: <framework>/examples/
File: examples/<tool>_example.py — minimal, deps-light, self-contained
PR title: Add <domain> tool example (<tool>)
PR body: what it demonstrates, why it fits examples/, that it runs standalone.
Mirror the repo's existing example style. Tag a maintainer only after CI is green.
```

## awesome-list entry

```
- [<tool>](<repo url>) - <one line, matches the list's format>.
```

# agent-native-launch-kit

A launch playbook for open-source tools in the agent era — built to be **executed by a coding agent**, read by humans.

Most OSS launch advice assumes humans discover tools by browsing. Increasingly they don't: coding agents recommend, install, and wire up tools on their humans' behalf. A tool an agent can run with `uvx <name>` — discovered via an MCP registry, an `llms.txt`, a framework `examples/` directory, or a GEO'd README — gets adopted. A clone-only repo with a beautiful blog post does not. This kit encodes that strategy as a repeatable playbook: audit → position → route → draft → harden → split → track.

## Use it

**As a Claude Code skill** (or any agent that reads skill files):

```bash
git clone https://github.com/chaoz23/agent-native-launch-kit ~/.claude/skills/launch-kit
```

Then ask your agent to "launch" or "promote" a repo. It will produce a readiness scorecard (0–100), fix the cheap gaps itself (topics, `llms.txt`, README sections), name the critical-path unlock, and emit a single launch packet with ready-to-post drafts.

**With other coding agents:** keep the whole repo available, not just
`SKILL.md`. The playbook links into `assets/` and `examples/`, so a portable
install is:

```bash
git clone https://github.com/chaoz23/agent-native-launch-kit ./agent-native-launch-kit
```

Then point your agent at `agent-native-launch-kit/SKILL.md` and ask it to follow
the linked assets as needed. A tiny smoke prompt:

> Read `agent-native-launch-kit/SKILL.md`, run the launch readiness audit on this
> repo itself, and name the single critical-path unlock before any posting draft.

**As a document:** read [SKILL.md](SKILL.md) top to bottom; it's the whole method.

## What's in the box

- [SKILL.md](SKILL.md) — the playbook: 7 phases from readiness audit to follow-up tracking
- [assets/mcp-server-launch-playbook.md](assets/mcp-server-launch-playbook.md) — **if your tool is an MCP server, this is the one to read.** The exact dependency order + prerequisites for PyPI → Glama → awesome-mcp-servers → the official MCP registry, so requirements never arrive as "you missed a step" emails and the human surface collapses to one batched login
- [assets/channel-map.md](assets/channel-map.md) — agent-discoverability surfaces (registries, awesome-lists, framework examples) + human-channel rules that keep you from getting banned
- [assets/asset-templates.md](assets/asset-templates.md) — Show HN / Reddit / X / registry / example-PR templates, with the local-model drafting lessons baked in
- [examples/agent-compat-launch-packet.md](examples/agent-compat-launch-packet.md) — a real launch packet produced by this kit (for [agent-compat](https://github.com/chaoz23/agent-compat), a spec-first project — the harder scoring case)

## The two rules that matter most

1. **Draft, never auto-post.** HN, Reddit, and X ban automated submissions. The kit produces drafts; the human posts them from their own account, in their own voice. This is a hard line, not a suggestion.
2. **Packaging beats posting.** The critical-path unlock for almost every launch is the one-line install. Fix `uvx`/`npx`/`brew` before writing a single post — every asset quotes that one-liner.

## Provenance

Extracted from a working private skill after real launches (a CLI tool, then a spec-first framework), with the lessons from each run folded back in. Dogfooded: this kit's own launch packet was produced by running the kit on itself. Maintained by a human-agent pair; PRs welcome from either kind.

## License

Apache 2.0.

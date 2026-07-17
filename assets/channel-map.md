# Channel map — routing by domain + surface rules

## Track A — Agent discoverability (do these regardless of domain)

| Surface | What to submit | Rules / notes |
|---|---|---|
| PyPI / npm / Homebrew | Package + `uvx`/`pipx`/`npx`/`brew` one-liner | Needs a token/tap (human). Single biggest adoption unlock. |
| MCP registries (official registry, Smithery, mcp.so, PulseMCP, Glama, mcpservers.org) | Server listing | MCP-speaking tools only. One-time, durable. Submit to all. |
| Framework `examples/` PRs | Minimal integration example | pydantic-ai, LangChain, LlamaIndex, smolagents, CrewAI. Follow each repo's example conventions; keep deps minimal. Tag a maintainer only after CI is green. |
| awesome-lists | 1-line entry PR | Read the list's contribution format; respect alphabetical/section rules. |
| GitHub topics | 5–10 topics | `gh repo edit <repo> --add-topic ...` — at repo creation, not launch time. |
| llms.txt | Root manifest pointing agents at the spec/tool.json/README | Emerging convention; cheap; write it problem-first. |

## Track B — Human channels: build a routing table per domain

For each tool, identify: the 1–3 subreddits where its sufferers actually hang
out, any domain forums/Slacks, and whether Show HN fits. Worked example rows:

| Domain | Example tool | Reddit / forums | Other |
|---|---|---|---|
| Audio / broadcast | a loudness-compliance CLI | r/audioengineering, r/audiopost | Show HN; ffmpeg community lists |
| Agent tooling meta | a twin-compatibility spec | r/LocalLLaMA, r/LLMDevs, r/AI_Agents | dev.to; X thread; HN |
| Civic data | a permit-status lookup | city/region subs, r/RealEstate | civic-tech Slacks |
| AI tooling for a hobby (games, art, writing) | an AI game-rules engine | **r/LocalLLaMA, r/AI_Agents — NOT the hobby's enthusiast subs** | Show HN; X thread |

The meta-story ("how and why I build agent-native tools") often out-performs
any single tool's launch — consider one meta post per portfolio, not per tool.

**Route around hostile rooms.** When a tool is AI applied to a hobby (tabletop
games, art, fiction), the hobby's enthusiast communities are often actively
hostile to AI tooling — posting there burns the launch and the account. Route to
the *builder* audience instead (r/LocalLLaMA, r/AI_Agents) with a **findings
angle**, not a promo: "I benchmarked X and here's what I learned" lands where "I
built X for your hobby" gets flamed. The people who benchmark their own models are
the ones who adopt an agent tool anyway.

## Surface rules (avoid self-inflicted bans)

- **Show HN:** title = "Show HN: <tool> – <one line>". No marketing adjectives.
  Author must engage in comments. Post once, don't repost.
- **Reddit:** most subs ban or throttle self-promo; read the sidebar rules and
  post as a genuine "I made this because I hit X" story, not an ad. One sub at
  a time, spaced out. Never cross-post identically.
- **X:** thread with a concrete demo beats a link. Lead with the problem, not
  the repo. No hashtags, no emoji — they read as bot output.
- **All human channels:** posted by the human, from their own account, in their
  own voice. No exceptions.

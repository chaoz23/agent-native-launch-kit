# Example: a real launch packet produced by this kit

*(For [agent-compat](https://github.com/chaoz23/agent-compat), a spec-first project — the harder scoring case. Lightly redacted: portfolio-internal follow-ups removed.)*

# agent-compat — launch packet (2026-07-03)

## Scorecard

| Dimension | At audit | After execution | Notes |
|---|---|---|---|
| Packaging (25) | 5 | 24 | **PyPI 0.1.0 live, `uvx agent-compat` verified cold**; zero-arg bundled demo, drift-guarded |
| Agent surface (20) | 8 | 17 | Spec-first reinterpretation: one-method conformance implementable from spec alone; llms.txt; CLI exit codes 0/1/2. No MCP server (deliberate, see roadmap) |
| README/GEO (20) | 12 | 18 | Quickstart + For agents + proof excerpt added; wedge-vs-arc already strong |
| Proof (10) | 3 | 7 | Sample report committed + excerpted in README. Remaining: vhs GIF of demo run |
| Metadata (10) | 4 | 9 | 9 topics set; trigger-rich description |
| License+CONTRIBUTING (10) | 7 | 10 | CONTRIBUTING.md added (3 surfaces + ground-truth fast lane) |
| Signal (5) | 1 | 1 | Day-old repo; CI green |
| **Total** | **40** | **≈86** | |

**Critical path (CLEARED 2026-07-03):** PyPI packaging with zero-arg demo. Every asset below quotes `uvx agent-compat`.

## Positioning

- **One-liner:** Open framework for simulating compatibility between agents — pair two digital twins, run stress scenarios, get a report of how the pairing behaves under pressure. Never a single match score (the schema rejects one).
- **JTBD:** "Cofounder conflict kills startups and nothing shows me behavior-under-stress before I commit — interviews measure stated preferences, not what happens when the equity conversation goes sideways."
- **Wedge:** every matching system outputs a score; agent-compat structurally can't. Spec + reference runner, not an app (OpenTimelineIO positioning: the unowned interchange layer).
- **Launch argument:** ADR-0001 — chat-only interface vs. elicitation API, all counterarguments public. "Come argue with our reasoning" is the hook.

## Final drafts (the human posts; bodies local-drafted on gemma3, synthesized)

### Show HN (title 78 chars)

> **Show HN: agent-compat – simulate how two agents behave under stress, no score**
>
> Cofounder conflict is a top startup killer, and nothing surfaces behavior-under-stress before you commit — interviews and questionnaires measure stated preferences. agent-compat pairs two digital twins, runs them through parameterized stress scenarios (equity renegotiation, unequal workload discovery), and reports friction points with transcript evidence, repair attempts, and sycophancy diagnostics. The one hard rule: there is no compatibility score — the report schema structurally rejects one, enforced in CI.
>
> Try the demo pairing (no API key, stub twins): `uvx agent-compat`
>
> https://github.com/chaoz23/agent-compat
>
> It's Phase 0: stub twins, one scenario, predictive validity unproven (calibration harness is the Phase 2 gate, and a null result will be published as-is). The founding design debate — should twins expose a structured elicitation API, or does direct value-asking just launder questionnaire answers? — is recorded with all counterarguments in decisions/ADR-0001. I'd genuinely like HN to attack the methodology. I'll be in the comments.

### Reddit — r/AI_Agents (title 96 chars)

> **Title:** I built a cofounder-compatibility simulator that refuses to give you a compatibility score
>
> I've watched a stunning number of startups crash from cofounder disagreement even when execution was solid. Interviews and questionnaires don't cut it — people tell you what they think they'll do, not what happens when a messy equity split is on the table.
>
> So I built `agent-compat`. It pairs "digital twins" (deterministic stubs today; LLM-backed is the roadmap) and runs them through stress scenarios like an equity renegotiation. Instead of a compatibility score — deliberately, the schema rejects one — it produces a report of friction points with transcript evidence, repair attempts, and a sycophancy diagnostic (two twins agreeing instantly is low-information, and gets flagged as such).
>
> See it run in one line, no API key: `uvx agent-compat`
>
> Honest caveats: it's very early. Stub twins, one toy scenario, naive sycophancy detection, predictive validity totally unproven — a calibration harness against real cofounder outcomes is the Phase 2 gate. The interesting part today is the spec: a conformant twin is one method, and the founding design argument (chat-only interface vs. elicitation API) is public in the repo's ADR with all counterarguments recorded. If you build agent/persona platforms I'd love your read on that decision specifically.
>
> https://github.com/chaoz23/agent-compat

### X thread (no hashtags, no emoji)

> 1/ Cofounder conflict kills more startups than bad code, and everything we use to prevent it — interviews, questionnaires, vibes — measures stated preferences, not behavior under stress.
>
> 2/ agent-compat: pair two digital twins, run them through an equity-split renegotiation with an injected betrayal, and read the report — friction points with transcript evidence, repair attempts, sycophancy flags.
>
> 3/ The design rule that defines it: no compatibility score, anywhere. The report schema structurally rejects a single number. Distributions and evidence or nothing.
>
> 4/ It's agent-native: `uvx agent-compat` runs a full demo pairing with no API key, and a conformant twin is one method — an agent can implement the spec in an afternoon.
>
> 5/ Phase 0, spec open, the founding design debate is a public ADR with the losing arguments recorded. Come argue: https://github.com/chaoz23/agent-compat

## Track A remaining (autonomous)

| Action | Surface | Notes |
|---|---|---|
| awesome-list PRs | e2bdev/awesome-ai-agents, awesome-digital-twins lists | 1-line entry, follow each list's format |
| Upstream example PR | pydantic-ai `examples/` | "Wrap a pydantic-ai agent as an agent-compat conformant twin" — one file, stdlib+pydantic-ai only; also seeds R15 (human↔agent matching) |
| vhs demo GIF | repo README | Narrative: `uvx agent-compat` → report scrolls → jq the sycophancy block. ASCII-only, verify END frame |
| MCP server (roadmap, not now) | registries | An MCP tool `run_pairing(scenario, twin_a, twin_b)` makes sense once LLM backends exist — Phase 1 item, don't list vaporware |

## Execution split

| Action | Who | Status |
|---|---|---|
| PyPI publish + cold verify | Agent | DONE 2026-07-03 |
| Topics, llms.txt, CONTRIBUTING, README GEO | Agent | DONE |
| HN / Reddit / X posts | **human only** | Drafts above, ready |
| awesome-list + example PRs | Agent | Next session |

## Tracking

- Signals: `gh repo view chaoz23/agent-compat --json stargazerCount`, PyPI downloads, issues on ADR-0001.

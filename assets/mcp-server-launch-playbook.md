# MCP server launch playbook

Launching an MCP server across PyPI + Glama + awesome-mcp-servers + the official
MCP registry has a **fixed dependency order** and a **fixed set of prerequisites**.
Teams discover them reactively — via "you missed a step" bot emails and a drip of
one-off human actions. This playbook front-loads all of it so that:

- **No requirement is discovered by email.** Every gate is satisfied before the
  submission that checks it.
- **Human actions collapse to ONE batched handoff** ("open these tabs, log in")
  plus running 2–3 canonical commands — not a scattered series.
- **Nothing is published unverified.** Every publish is followed by a machine
  check; "it seemed done" is never trusted.

> This is hard-won: the same pipeline can be run once and still re-thrash on the
> next tool if the lessons aren't captured as a checklist. That's what this file
> is — the checklist, so the second launch is not an archaeology dig.

## The core insight: order is everything

The thrash comes from doing steps in the natural-feeling order and hitting
requirements backward. The correct order inverts it:

```
glama.json + Dockerfile + server.json + ownership marker   (repo readiness, BEFORE any publish)
        ↓
PyPI publish  (must already contain the mcp-name marker — see Gotcha 6)
        ↓
Glama  (auto-indexes from glama.json; needs the Dockerfile to build/introspect)
        ↓
awesome-mcp-servers PR  — opened WITH the Glama badge already in the entry
        ↓
official MCP registry  (mcp-publisher; needs marker-in-PyPI + GitHub login)
```

awesome-mcp-servers is LAST with its badge pre-included, not first — because it
**requires** a Glama score, which requires the Dockerfile. Everyone who opens that
PR first gets the "add a Glama badge" email.

## Phase A — repo readiness (fully autonomous, before ANY submission)

Do all of this before a single account is touched. Each item kills a specific
piece of thrash:

1. **`glama.json` at the repo root** — `{"$schema":
   "https://glama.ai/mcp/schemas/server.json", "maintainers": ["<user>"]}`. Glama
   auto-crawls public repos and reads this for ownership + reindex. **This is the
   autonomous Glama path and it removes the human Glama login** — the manual "Add
   Server" web form is a fallback, not the default.
2. **Dockerfile that runs the stdio MCP server**, tested to pass introspection.
   Glama builds it and runs `initialize` + `tools/list`. Verify without Docker by
   installing from source into a clean venv and piping those two JSON-RPC messages
   to the server entry point — confirm it returns the tool list. Add a
   `.dockerignore` so large source assets (PDFs, corpora) stay out of the image.
3. **`server.json` whose launch command starts the SERVER, not a CLI.** If the
   package's default `uvx <pkg>` runs a CLI, the MCP launch needs `runtimeArguments`
   expressing `uvx --from <pkg> <mcp-console-script>`. **Test it for real:**
   `uvx --from ./dist/<wheel> <mcp-script>` must launch and list tools. Keep the
   `server.json` description **≤ ~100 chars** or the official registry rejects it.
4. **Ownership marker in the README BEFORE the first PyPI publish.** The official
   registry verifies you own the PyPI package by finding
   `mcp-name: io.github.<user>/<pkg>` in the published package description. PyPI
   versions are immutable — ship it without the marker and you're forced into a
   point release just to add it. Put it in from v0.1.0.
5. **README ↔ reality truth pass.** The tool count and tool list in the README
   must match what the server actually serves. Generate or test this; a doc-truth
   check that reads a manifest won't catch stale README prose.
6. **Adversarial hardening pass.** Feed nonsensical inputs and confirm the tool
   refuses (honest error) instead of emitting a confident wrong answer — that's
   the screenshot that torches a launch. Make output scope-legible before you
   amplify.
7. **Package-name availability** and **green tests**. Only promote green.

## Phase B — the single human handoff ("open these tabs, log in")

Batch every account/credential action into ONE message so the human authenticates
once, not five times across the launch:

> Open these and sign in (or authorize via password manager), then tell me:
> 1. **pypi.org** — API token (or `~/.pypirc` with `username = __token__`). Prefer
>    a password-manager credential request over pasting a token; a token in shell
>    history/`.pypirc` is a plaintext leak (rotate if exposed).
> 2. terminal: `mcp-publisher login github` — interactive OAuth for the
>    `io.github.<user>/*` namespace.

Two items, because `glama.json` handles Glama auto-claim. (Add a third — glama.ai
GitHub sign-in — only if you must use the manual Add Server form because
auto-index hasn't picked the repo up yet.) If the human is doing more than this,
the playbook wasn't front-loaded.

## Phase C — publish (canonical commands; verify each)

**PyPI** — the keyring-safe, no-install, non-hanging invocation (on macOS, twine
hangs on the Keychain keyring, and may not even be installed):
```bash
cd <repo> && PYTHON_KEYRING_BACKEND=keyring.backends.null.Keyring \
  uvx twine upload --non-interactive --verbose dist/*
```
Then VERIFY (never trust "it seemed done"):
```bash
curl -s -o /dev/null -w "%{http_code}\n" https://pypi.org/pypi/<pkg>/json   # want 200
# clean-room install from PyPI; run the CLI + MCP introspection; confirm data bundled
```
Confirm the uploaded wheel/sdist SHA-256 match your local build so a stale
artifact never ships.

**Glama** — with `glama.json` committed, it auto-indexes; confirm the page shows
tools detected and a real score (not "analyzing"). Fallback: the Add Server web
form (needs the account login) — same result, more human steps.

**awesome-mcp-servers** — open the PR with the Glama badge **already in the entry**
(convention: badge immediately after the repo link, before the emoji tags), and
add the maintainer's agent-contribution tag to the PR title if they use one:
`- [owner/repo](url) [![owner/repo MCP server](https://glama.ai/mcp/servers/owner/repo/badges/score.svg)](https://glama.ai/mcp/servers/owner/repo) 🐍 🏠 - description`
Merges are slow for everyone — not a blocker; the listing feeds crawlers once
merged.

**Official registry** — `mcp-publisher validate ./server.json` (reports all
issues at once), then `mcp-publisher publish`. Marker must already be in the
published PyPI package (Phase A.4); description ≤ ~100 chars (Phase A.3).

## Phase D — autonomous verification gates (no email can surprise you)

- PyPI JSON API 200 + clean-room install + MCP handshake + tools detected.
- Glama page: tools introspected, real score, badge SVG renders (not pending).
- awesome PR: badge in entry, plus a comment confirming the Glama eval (quality
  grade + tool count) so the maintainer bot's check passes on first look.

## The gotchas table (each = one avoided email / thrash cycle)

| Symptom | The guard that prevents it |
|---|---|
| "Published" but PyPI 404 (twine not installed / never ran) | Verify JSON API 200 + clean install; `uvx twine` needs no install |
| twine hangs "doing nothing" (macOS Keychain) | `PYTHON_KEYRING_BACKEND=...null.Keyring` + `--non-interactive` |
| API token leaked in shell history | Password-manager credential request; never echo/paste tokens; rotate if exposed |
| awesome-mcp emails "add a Glama badge" | Sequence Glama first; open the PR with the badge already in |
| Glama can't build/introspect | Ship a tested Dockerfile; commit `glama.json` for auto-index |
| server.json launches the CLI, not the server | `runtimeArguments: --from <pkg> <mcp-script>`, tested with `uvx --from <wheel>` |
| Forced point release just to add the ownership marker | Put `mcp-name:` in the README from v0.1.0 |
| Official-registry publish rejected | Keep the `server.json` description ≤ ~100 chars |
| README tool count ≠ served tools | README ↔ server truth pass before launch |
| Confident wrong answer on garbage input | Adversarial hardening pass before amplifying |

## What stays human-only (and why)

Posting to Show HN / Reddit / X (platform ToS: no automated submission — draft
only) and the two logins in Phase B. Everything else in an MCP-server launch is
autonomous or a single canonical command.

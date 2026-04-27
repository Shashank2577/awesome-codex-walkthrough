# OpenAI Codex · Commands & Configuration Cheatsheet (Deep Edition)

> Every slash command, CLI flag, sandbox mode, approval mode, MCP install, AGENTS.md template, and config example you'll need.
> Print double-sided. Pin to wall. Don't memorize — bookmark.

---

## 1. Slash commands · session control

| Command | Effect | Example |
| ------- | ------ | ------- |
| `/model` | List models; switch the active model mid-session | `/model` then pick, or `/model o5-pro` |
| `/status` | Show model, sandbox, approval, writable roots, tokens | Run anytime — your "what mode am I in?" |
| `/approval <mode>` | Switch approval mode mid-session | `/approval on-request` |
| `/sandbox <mode>` | Switch sandbox mode mid-session | `/sandbox read-only` |
| `/clear` | Wipe transcript, reset session | Between unrelated tasks |
| `/mcp` | List connected MCP servers + tools | Quick view of tool surface |

## 2. Slash commands · workflow

| Command | Effect |
| ------- | ------ |
| `/plan` | Force plan mode for the next task — Codex writes plan and waits for sign-off |
| `/review` | Ask Codex to review the current staged / branch diff |
| `/save <name>` | Persist the conversation under a named key |
| `/load <name>` | Resume a saved conversation |
| `/resume` | Resume the most recent saved session |
| `/copy` | Copy the last response to your clipboard |
| `/fast <on/off/status>` | Toggle small-model fast responses for chatty back-and-forth |
| `/personality` | Switch conversational tone |
| `/experimental` | Toggle experimental features (Apps, Smart Approvals, Skills) |
| `/help` | Built-in help |
| `/<your-custom>` | Any markdown file in `.codex/prompts/` |

## 3. Keyboard

| Key | Action |
| --- | ------ |
| `Ctrl+C` | Interrupt the current agent turn (twice to exit) |
| `Ctrl+D` | Exit Codex |
| `Esc` | Cancel current tool call (mid-execution) |
| `↑` / `↓` | Recall previous prompts |
| `Ctrl+R` | Reverse-search prompt history |
| `Shift+Enter` | Newline in composer (without sending) |
| `Enter` | Send the prompt |
| `Ctrl+L` | Clear the visible terminal (keeps the session) |
| `Tab` | Autocomplete file paths in prompts |
| `Cmd+K` (IDE) | Inline edit on selection |
| `Cmd+Shift+I` (IDE) | Open Codex chat sidebar |

## 4. CLI flags

```bash
codex                                        # interactive REPL in $PWD
codex --version                              # version check
codex login                                  # sign in (ChatGPT or API key)
codex --model <name>                         # boot with specific model
codex --profile <name>                       # boot with a named profile
codex --sandbox <mode>                       # set sandbox: read-only|workspace-write|trusted|danger-full-access
codex --ask-for-approval <mode>              # set approval: untrusted|on-failure|on-request|never
codex --full-auto                            # shortcut: workspace-write + on-request
codex --dangerously-bypass-approvals-and-sandbox  # escape hatch (VMs only)
codex --allow <path>                         # let Codex read paths normally blocked
codex resume                                 # resume the most recent saved session
codex review <branch>                        # review a branch against main, print comments
codex config                                 # print effective config after layering
codex exec "<prompt>"                        # one-shot, non-interactive, prints + exits
codex exec --full-auto "<prompt>"            # one-shot in workspace-write + on-request
codex exec --output-format json              # machine-readable output
codex exec --quiet                           # suppress banners and progress
codex mcp list                               # list configured MCP servers
codex mcp call <server> <tool>               # manually invoke a tool (debug)
codex plugin marketplace add <src>           # add a plugin marketplace
codex plugin search <keyword>                # browse marketplace
codex plugin install <name>                  # install plugin
codex plugin info <name>                     # what it brings (MCPs, skills, prompts)
codex plugin remove <name>                   # uninstall
codex plugin list                            # what's installed
```

`codex exec` is great for shell scripts:
```bash
SUMMARY=$(codex exec --quiet "summarize the last commit in 1 sentence")
echo "$SUMMARY" >> CHANGELOG.md
```

---

## 5. Sandbox modes (the security dial)

| Mode | Effect | Enforced by | Use for |
| ---- | ------ | ----------- | ------- |
| `read-only` | Read any file; no writes | macOS Seatbelt / Linux landlock | Reviews, audits, explanations |
| `workspace-write` | Write inside repo; no network | Seatbelt / landlock + seccomp | Most editing tasks (default) |
| `trusted` | Write inside repo + network | Seatbelt / landlock | Tasks that install dependencies |
| `danger-full-access` | Full host, full net | (not enforced) | Ephemeral VMs only — never daily-driver |

Set in `~/.codex/config.toml` as `sandbox_mode = "..."` or per-session via `--sandbox`.

`writable_roots` (config.toml) extends what `workspace-write` can touch — useful when you want Codex to write to `/tmp/codex/` or another absolute path outside the repo.

---

## 6. Approval modes (the trust dial)

| Mode | Effect | Use for |
| ---- | ------ | ------- |
| `untrusted` | Asks before every edit / command | Unfamiliar repos, first hour |
| `on-failure` | Asks only when a command fails | Tasks with clear success criteria |
| `on-request` | Asks on risky / network / out-of-sandbox | Default for `--full-auto`. Most everyday work. |
| `never` | Never asks | CI / cron / VM-bound automation |

Set in `~/.codex/config.toml` as `approval_policy = "..."` or per-session via `--ask-for-approval`.

**The combinations that pay off:**

| Combo | Use for |
| ----- | ------- |
| `read-only` + `untrusted` | Explain / audit / review subagent |
| `workspace-write` + `on-request` | Daily driver (default) |
| `workspace-write` + `untrusted` | First hour in an unfamiliar repo |
| `workspace-write` + `never` | Trusted automation in a VM |
| `trusted` + `on-request` | Tasks that need to fetch packages |
| `danger-full-access` + `never` | Ephemeral VM |

---

## 7. AGENTS.md walk order

Codex reads, in order, from the cwd up to the git root:

1. `<cwd>/AGENTS.override.md` — most-specific override
2. `<cwd>/AGENTS.md` — directory-level
3. `<repo>/AGENTS.override.md` — project override
4. `<repo>/AGENTS.md` — project default
5. `~/.codex/AGENTS.override.md` — global override
6. `~/.codex/AGENTS.md` — global

If AGENTS.md is missing, Codex consults `project_doc_fallback_filenames` in config — typically `CLAUDE.md`, `.cursorrules`, `.windsurfrules`. Multi-tool teams set this once and any agent works.

---

## 8. AGENTS.md template (under 50 lines)

```markdown
# <repo-name>

This repo is the <one-line summary>.

## Dev loop

```bash
make install    # bun install
make test       # vitest run
make dev        # bun run dev (port 8787)
make typecheck  # tsc --noEmit
```

## Conventions

- TypeScript strict; no `any` without a comment.
- Errors: throw `AppError` (see `src/errors.ts`); don't swallow.
- Logging: `logger.info({ event, ...fields })`; never `console.log`.
- Database: every query through `src/db/`; no inline SQL in handlers.
- HTTP: handlers in `src/handlers/`; responses via `respond.ok` / `respond.err`.

## Where to look

- Architecture: `docs/architecture.md`
- API spec: `docs/api.md` (OpenAPI; source of truth)
- ADRs: `docs/adr/`

## Don't

- Modify `src/generated/*` by hand. Regenerate via `make codegen`.
- Touch `migrations/` outside of a migration PR.
- Commit anything in `.env*`.
- Add new dependencies without a justification in the PR description.
```

---

## 9. config.toml — the canonical settings file

`~/.codex/config.toml` (global) or `<repo>/.codex/config.toml` (repo override):

```toml
# Global defaults
model = "gpt-5.5"
model_reasoning_effort = "medium"      # low | medium | high
sandbox_mode = "workspace-write"
approval_policy = "on-request"
writable_roots = ["/tmp/codex", "~/scratch"]
project_doc_fallback_filenames = ["CLAUDE.md", ".cursorrules", ".windsurfrules"]

# MCP servers available everywhere
[mcp_servers.github]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-github"]
env = { GITHUB_PERSONAL_ACCESS_TOKEN = "$GITHUB_TOKEN" }

[mcp_servers.postgres]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-postgres", "$DATABASE_URL"]

[mcp_servers.playwright]
command = "npx"
args = ["-y", "@playwright/mcp"]

# Profiles — selectable with `codex --profile <name>`
[profiles.reviewer]
model = "o5-pro"
sandbox_mode = "read-only"
approval_policy = "untrusted"

[profiles.cron]
model = "gpt-5-mini"
sandbox_mode = "workspace-write"
approval_policy = "never"
mcp_servers = ["github"]              # subset only

[profiles.research]
model = "gpt-5.4"
sandbox_mode = "read-only"
approval_policy = "never"

# Subagent profiles — Codex can spawn these from your main session
[agents.researcher]
model = "gpt-5.4"
sandbox = "read-only"
approval = "never"
mcp_servers = ["web", "github"]
instructions = """
You are a research subagent. Read broadly. Do not edit.
Summarize findings into 200-word reports.
"""

[agents.implementer]
model = "gpt-5.5"
sandbox = "workspace-write"
approval = "on-request"
instructions = """
You are an implementation subagent. Apply edits. Run tests.
Report a single-paragraph diff summary back.
"""

[agents.reviewer]
model = "o5-pro"
sandbox = "read-only"
instructions = """
You are a code reviewer. Review the staged diff against AGENTS.md conventions.
Write a report with sections: correctness, tests, security, style.
"""

[agents.security-audit]
model = "o5-pro"
sandbox = "read-only"
tools = ["rg", "trufflehog"]
instructions = """
Read the diff. Look for hardcoded secrets, OWASP Top 10 vulns, SQLi vectors.
Write a report; never edit.
"""

[agents.doc-writer]
model = "gpt-5.5"
sandbox = "workspace-write"
writable_roots = ["docs/", "README.md"]
task_template = """
Refresh docs for ${package}. Match the org style guide.
"""

[agents.migrator]
model = "gpt-5.3-codex"
sandbox = "workspace-write"
approval = "on-request"
task_template = """
Write forward + down migrations for ${change}. Seed only minimal rows.
"""

# Skills — directories scanned on session start
[skills]
directories = ["~/.codex/skills", "<repo>/.codex/skills"]

# Experimental
[experimental]
skills = true
smart_approvals = false
apps = false
```

---

## 10. Config paths (the file map)

| Path | Scope |
| ---- | ----- |
| `~/.codex/AGENTS.md` | Global instructions for every session |
| `~/.codex/AGENTS.override.md` | Global override (rare) |
| `<repo>/AGENTS.md` | Repo-level instructions |
| `<repo>/<subdir>/AGENTS.override.md` | Directory-scoped override |
| `~/.codex/config.toml` | Global settings, profiles, MCPs, subagents |
| `<repo>/.codex/config.toml` | Repo-level overrides |
| `<repo>/.codex/prompts/<name>.md` | Repo-level custom prompts → `/<name>` |
| `~/.codex/prompts/<name>.md` | Global custom prompts |
| `~/.codex/skills/<name>/SKILL.md` | Global skills |
| `<repo>/.codex/skills/<name>/SKILL.md` | Repo skills |
| `<repo>/.codexignore` | Files Codex must never read (additive to .gitignore) |
| `~/.codex/sessions/` | Saved session transcripts |

**Resolution order:** repo-level overrides global. Subdirectory overrides repo. The `<repo>/.codex/` is preferred for team-shared config; `~/.codex/` for personal.

---

## 11. MCP — install matrix

```bash
# Inspect
codex mcp list                               # what's currently loaded
codex mcp call <server> <tool>               # manually invoke a tool
```

To register an MCP server, add it to `[mcp_servers.<name>]` in `config.toml`. Most servers are NPX one-liners.

### Servers worth knowing (April 2026)

```toml
# GitHub (issues, PRs, actions, code search)  — first-party-recommended
[mcp_servers.github]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-github"]
env = { GITHUB_PERSONAL_ACCESS_TOKEN = "$GITHUB_TOKEN" }

# Postgres (read-only by default)
[mcp_servers.postgres]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-postgres", "$DATABASE_URL"]

# Playwright (browser automation, E2E)
[mcp_servers.playwright]
command = "npx"
args = ["-y", "@playwright/mcp"]

# Linear (issues, comments, state moves)
[mcp_servers.linear]
command = "npx"
args = ["-y", "@linear/mcp-server"]
env = { LINEAR_API_KEY = "$LINEAR_API_KEY" }

# Sentry (errors)
[mcp_servers.sentry]
command = "npx"
args = ["-y", "@sentry/mcp-server"]
env = { SENTRY_AUTH_TOKEN = "$SENTRY_AUTH_TOKEN" }

# Notion (pages, databases)
[mcp_servers.notion]
command = "npx"
args = ["-y", "@notionhq/notion-mcp-server"]
env = { NOTION_API_KEY = "$NOTION_API_KEY" }

# Figma (frames as JSON)
[mcp_servers.figma]
command = "npx"
args = ["-y", "@figma/mcp-server"]
env = { FIGMA_API_KEY = "$FIGMA_API_KEY" }

# Atlassian (Jira + Confluence bundle)
[mcp_servers.atlassian]
command = "npx"
args = ["-y", "@atlassian/mcp-server"]
env = { ATLASSIAN_API_TOKEN = "$ATLASSIAN_API_TOKEN" }

# Filesystem (outside the repo)
[mcp_servers.fs]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "~/work"]

# Slack (messaging)
[mcp_servers.slack]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-slack"]
env = { SLACK_BOT_TOKEN = "$SLACK_BOT_TOKEN" }

# Web (general HTTP fetch + search)
[mcp_servers.web]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-fetch"]

# Memory (cross-session persistence)
[mcp_servers.memory]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-memory"]
```

### Writing your own MCP server

The MCP spec is small — JSON-RPC over stdio. Minimum viable Node server:

```javascript
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';

const server = new Server({ name: 'my-internal-api', version: '1.0.0' });

server.setRequestHandler('tools/list', async () => ({
  tools: [{
    name: 'fetch_user',
    description: 'Fetch a user from our internal API by ID',
    inputSchema: {
      type: 'object',
      properties: { id: { type: 'string' } },
      required: ['id']
    }
  }]
}));

server.setRequestHandler('tools/call', async (req) => {
  if (req.params.name === 'fetch_user') {
    const user = await fetch(`https://api.internal/users/${req.params.arguments.id}`)
      .then(r => r.json());
    return { content: [{ type: 'text', text: JSON.stringify(user) }] };
  }
});

await server.connect(new StdioServerTransport());
```

Half a day for a working prototype. Worth it for any internal system queried 10+ times a week.

---

## 12. Plugins

```bash
codex plugin marketplace add github:openai/codex-marketplace
codex plugin marketplace list
codex plugin search <keyword>
codex plugin install <name>
codex plugin info <name>            # MCPs, skills, prompts it brings
codex plugin remove <name>
codex plugin list
codex plugin update <name>
```

**Worth trying:** `github`, `linear`, `playwright`, `postgres`, `sentry`. Pick one. Don't install five at once.

**Anatomy of a plugin** — a folder with:
```
my-plugin/
├── plugin.toml          ← manifest
├── prompts/             ← custom prompts shipped
├── skills/              ← skills shipped
├── mcp_servers/         ← MCP server definitions
├── agents/              ← subagent profiles
└── README.md
```

Install from any source `marketplace add` accepts: a GitHub repo, a git URL, or a local directory.

---

## 13. Custom prompt templates

### `/onboard` — explain this repo to a new engineer

`<repo>/.codex/prompts/onboard.md`:
```markdown
You are onboarding a new engineer to this repo.

1. Read AGENTS.md and confirm you understand the dev loop.
2. List every external service this repo talks to (databases, APIs, queues).
3. Identify the three files a new engineer should read first, in order.
4. Summarize the testing strategy in under 50 words.
5. Flag any onboarding pain points you spot in the code.

Keep total output under 400 words.
```

### `/review-pr <pr-number>` — apply our PR review rubric

`<repo>/.codex/prompts/review-pr.md`:
```markdown
You are reviewing PR #$ARGUMENTS using the team rubric below. Use the github MCP
to read the diff and post comments back as PR review comments.

Rubric (in priority order):
1. Correctness — does the change match the spec? Any obvious bugs?
2. Tests — coverage of the change, including edge cases.
3. Security — secrets, input validation, authz.
4. Performance — obvious N+1, unnecessary loops, memory growth.
5. Style — only after 1-4 are clean.

Output format:
- A "blocker" comment if any of 1-3 fail.
- A "recommend" comment for 4.
- A "nit" comment for 5.
```

### `/runbook <service-name>` — generate a runbook

`<repo>/.codex/prompts/runbook.md`:
```markdown
Generate an incident runbook for the service: $ARGUMENTS.

Sections:
- What this service does (1 paragraph)
- SLO + SLI (current + targets)
- Top 3 alert types and what they mean
- Diagnostic commands (logs, metrics, traces — be specific)
- Common failures and resolutions (last 90 days)
- Escalation contacts

Output as markdown for `runbooks/$ARGUMENTS.md`.
```

### `/standup` — daily standup from yesterday's commits

`~/.codex/prompts/standup.md`:
```markdown
Read the last 24 hours of git log across this repo.
Summarize for daily standup, three bullets:
- Done yesterday
- Today's plan
- Blockers (if obvious from comments / tests)

Keep under 80 words. No fluff.
```

### `/perf-profile` — propose top wins

`<repo>/.codex/prompts/perf-profile.md`:
```markdown
Run lighthouse against the dev server (port 8787) and clinic.js doctor against
the test suite. Read the outputs. Propose the top 3 performance wins, ranked by
impact-to-effort ratio. Cite the lighthouse / clinic line numbers in your reasoning.
Do not edit code; just report.
```

---

## 14. Skill templates

Skills live under `~/.codex/skills/<name>/SKILL.md` (or repo-level under `<repo>/.codex/skills/`). They auto-invoke when their `description` matches the prompt situation.

### `debugging.md` — root-cause-first

```markdown
---
name: debugging
description: Use when investigating a bug — root cause first, fix second
---
1. Reproduce the bug deterministically. If you can't reproduce, ask for a minimal repro before changing code.
2. Form a hypothesis BEFORE changing code. Articulate it explicitly.
3. Add a failing test that captures the bug. Run it; confirm red.
4. Fix until the test passes.
5. Add at least one regression guard.
6. Summarize the root cause in 2 sentences for the commit message.

Resist:
- The urge to "try a fix and see."
- Skipping reproduction because the bug "looks obvious."
- Adding the fix without a regression test.
```

### `tdd.md` — test-first feature work

```markdown
---
name: tdd
description: Use when starting a new feature — test-first discipline
---
For every new function or behavior:
1. Write the failing test first. Watch it fail for the right reason.
2. Implement the minimum to make it pass. No extra features.
3. Refactor with the test as a safety net.
4. Add edge-case tests; iterate.

Resist:
- Writing the implementation first and the test after.
- Skipping the red-green dance.
- Implementing more than the test asks for.
```

### `brainstorm.md` — open-ended → structured

```markdown
---
name: brainstorm
description: Use when the question is open-ended ("how should we...", "what could we...")
---
Structure every answer as:
1. Three concrete options with one-line summaries.
2. For each option: implementation effort, risk, key trade-off.
3. Your recommended option, with reasoning.
4. One question for the user that would change your recommendation.
```

### `code-review.md` — apply rubric on a diff

```markdown
---
name: code-review
description: Use when asked to review a diff or PR
---
Apply this rubric in priority order:
1. Correctness vs spec.
2. Test coverage of the change including edges.
3. Security — secrets, validation, authz.
4. Performance — N+1, unnecessary loops, memory growth.
5. Style — only after 1-4.

Format: blocker / recommend / nit.
```

---

## 15. Demo recipes

### Recipe A — block destructive shell via approval gating

The cleanest way is the approval policy. Run with `--ask-for-approval untrusted` for the first hour in any unfamiliar repo. Codex will pause before every shell command — read the proposed command, then approve.

For automated guardrails, use a custom prompt that wraps known foot-guns:

`<repo>/.codex/prompts/safe-cleanup.md`:
```markdown
You may delete files in this repo, BUT:
- Never use `rm -rf` with a path containing a wildcard.
- Never delete inside `migrations/`, `src/generated/`, or `vendor/`.
- Always run `git status` first and confirm the working tree is clean before any deletion.
- Always ask before deleting more than 5 files.
```

Then `/safe-cleanup` invokes that policy explicitly.

### Recipe B — auto-test on edit (subagent pattern)

Define an implementer subagent that runs tests after every meaningful edit:

```toml
[agents.implementer-with-tests]
model = "gpt-5.5"
sandbox = "workspace-write"
approval = "on-request"
instructions = """
After every edit to a .ts or .py file, run the related test:
- For TS: `vitest run --findRelatedTests <file>`
- For PY: `pytest --testmon <file>`

If a test fails, fix it before proceeding to the next edit. Do not batch edits;
each edit must leave the test suite green.
"""
```

Dispatch with: `> implementer-with-tests: <task>`.

### Recipe C — require ticket ID via custom prompt

`<repo>/.codex/prompts/work.md`:
```markdown
You are doing work for ticket: $ARGUMENTS.

Before starting:
1. Verify $ARGUMENTS matches `[A-Z]{2,5}-\d+`. If not, refuse and explain.
2. Search the repo for any existing references to this ticket — link them.
3. Use the linear MCP to fetch the ticket details. Confirm scope.

Now proceed with the work below.
```

Invoke as `/work PROJ-1234` — failure to pass a ticket ID stops the agent.

### Recipe D — subagent research swarm

```
> dispatch three subagents in parallel:
  1. researcher: read every file in src/billing/ and summarize the data model in 200 words
  2. researcher: read every test in tests/billing/ and list coverage gaps as bullets
  3. security-audit: scan src/billing/ + tests/billing/ for secrets, SQLi, missing input validation
  Then synthesize into a one-page assessment of the billing module.
```

### Recipe E — desktop notification on long task

Wrap your `codex` invocation:
```bash
# macOS
codex exec --quiet "<long-running prompt>" \
  && osascript -e 'display notification "Codex finished" with title "Codex"' \
  || osascript -e 'display notification "Codex failed" with title "Codex"'

# Linux
codex exec --quiet "<long-running prompt>" \
  && notify-send "Codex" "Done" \
  || notify-send "Codex" "Failed"
```

For the cloud surface, set notification preferences in chatgpt.com settings.

### Recipe F — log every prompt for compliance

Add a wrapper script `~/bin/codex-logged`:
```bash
#!/usr/bin/env bash
TS=$(date -Iseconds)
echo "{\"ts\":\"$TS\",\"user\":\"$USER\",\"args\":\"$*\"}" >> ~/.codex/log/invocations.jsonl
exec codex "$@"
```

```bash
chmod +x ~/bin/codex-logged
alias codex=codex-logged
```

For prompt-level logging, define a custom prompt that prepends a logging step (less robust than wrapping the binary).

### Recipe G — token + status dashboard end of session

`~/.codex/prompts/wrap-up.md`:
```markdown
Run `/status`. Print the token usage, current pool window remaining,
and a 1-line summary of what was accomplished this session.
Then `/save session-$(date +%Y%m%d-%H%M)`.
```

Invoke as `/wrap-up` before quitting. Costs a tiny amount; gives you an honest end-of-session record.

For aggregate cost tracking across sessions, scrape `~/.codex/sessions/*.json` (Codex saves session metadata) and tally tokens with a small script — half a day of work for a personal cost dashboard.

---

## 16. CI integration recipes

### Pre-commit `codex review`

`.git/hooks/pre-commit` (or via husky):
```bash
#!/usr/bin/env bash
codex review HEAD --quiet --output-format text || {
  echo "Codex review found issues. See output above. Use --no-verify to override."
  exit 1
}
```

### GitHub Action — review every PR

`.github/workflows/codex-review.yml`:
```yaml
name: Codex Review
on: pull_request
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - run: npm i -g @openai/codex
      - run: codex login --api-key "${{ secrets.OPENAI_API_KEY }}"
      - run: |
          codex exec --full-auto --output-format json \
            "review the diff in this PR against AGENTS.md. report findings as a JSON array." \
            > findings.json
      - uses: actions/github-script@v7
        with:
          script: |
            const findings = require('./findings.json')
            for (const f of findings) {
              await github.rest.pulls.createReviewComment({...})
            }
```

### Nightly issue triage

```bash
# crontab -e
0 2 * * * cd ~/work/sample-repo && codex --profile cron exec --quiet \
  "use the github MCP. find issues with no label, older than 14 days. \
   classify into bug/feature/question and add the appropriate label."
```

---

## 17. Daily-use one-liners

```bash
# Fast PR review
codex exec --full-auto "review the diff for PR #1234 against our rubric in .codex/prompts/review-pr.md. post comments via the github MCP."

# Auto-summarize last 24h commits to standup
git log --since=yesterday --oneline | codex exec --quiet "summarize for daily standup, 3 bullets"

# Generate a one-pager from AGENTS.md
codex exec "/onboard"

# Quick debug
codex exec "explain why this stack trace happens" < error.log

# Generate test scaffolding
codex exec --full-auto "generate vitest tests for src/billing/charge.ts covering happy path and 3 edge cases"

# Review the staged diff before commit
codex review HEAD

# Triage a Sentry alert into a fix
codex exec --full-auto "use the sentry MCP to fetch issue SENTRY-12345. propose a minimal fix. open a draft PR via the github MCP."

# Refresh outdated docs
codex --profile doc-writer exec "refresh docs/api.md to match the current openapi spec at openapi.yaml"
```

---

## 18. Resource limits and pool drain — what to watch

Codex (Plus / Pro / Business) has two rolling windows:

- **3-hour window** — short-burst budget. Resets continuously.
- **5-hour window** — longer budget for deeper sessions. Resets continuously.

Both reset on a sliding window, not a hard clock. `/status` shows current usage against both.

**When you hit a window cap:**
- Plus tier: falls back to a smaller model, then blocks until budget recovers.
- Pro tier: continues at API rates (overflow billed).
- Business / Enterprise: configurable by admin (cap or overflow-bill).

**Token-pool drain rates** (approximate):
- A turn: tokens-in plus tokens-out, at the per-1k rate of the active model.
- Subagents: each pays for its own context window.
- Tool outputs: billed as input tokens to the next turn.
- Cloud agent tasks: drain the same pool as CLI.

**Stretch tactics:**
1. Match model to task (default GPT-5.5; mini for drudgery; o5-pro only for walls).
2. Lower `model_reasoning_effort` from `medium` to `low` for routine work.
3. Pipe tool outputs through `head` / `tail` / `jq` before they re-enter context.
4. Use `--profile cron` for any non-interactive run — cheaper model, no human in loop.
5. `/clear` between unrelated tasks instead of letting context grow.
6. One task per session — short sessions decay less, cost less.

---

## 19. Anti-cheatsheet — what NOT to do

- ❌ Always-o5-pro. Costs 3x for marginal gains on most tasks.
- ❌ Always-GPT-5.4 for "the big context window." Bigger isn't smarter; attention spreads thin.
- ❌ Long AGENTS.md (200+ lines). Slows every session, crowds context.
- ❌ `--dangerously-bypass-approvals-and-sandbox` in your shell alias. Type it once per ephemeral VM.
- ❌ Plugin / MCP sprawl. Every loaded MCP is more state on session start. Audit quarterly.
- ❌ Vague skill descriptions. "Use for hard problems" doesn't match. "Use when investigating a bug" matches.
- ❌ Treating Codex like ChatGPT. Give it context, not just questions.
- ❌ Skipping the `/plan` step on cross-cutting features. The wins compound there.
- ❌ Subagents for trivial tasks. Each pays for its own context.
- ❌ Forgetting `/status`. The token meter doesn't lie; vibes do.
- ❌ Letting `/approval never` become your default before you've earned the trust gradient.
- ❌ Running `danger-full-access` on your daily-driver machine.
- ❌ Pasting 100-line prompts into `codex exec`. Pipe context, don't paste it.
- ❌ Reaching for the Agents SDK before exhausting `codex exec`.
- ❌ Installing the desktop app and abandoning the CLI. They serve different jobs.

---

## 20. Quick links

- **This workshop tutorial:** https://shashank2577.github.io/awesome-codex-walkthrough/
- **Repo:** https://github.com/Shashank2577/awesome-codex-walkthrough
- **Official Codex docs:** https://developers.openai.com/codex
- **Codex CLI on GitHub:** https://github.com/openai/codex
- **AGENTS.md spec:** https://agents.md/
- **MCP registry:** https://github.com/modelcontextprotocol/servers
- **OpenAI Agents SDK docs:** https://developers.openai.com/codex/guides/agents-sdk
- **Codex changelog:** https://developers.openai.com/codex/changelog
- **Codex pricing:** https://developers.openai.com/codex/pricing
- **Plugin marketplace:** `codex plugin marketplace list`
- **Internal:** engineering_core@taazaa.com

---

*Bookmark. Don't memorize. Engineering Core · Taazaa · 2026*

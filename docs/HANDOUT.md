# OpenAI Codex · Attendee Handout (Deep Edition)

> Self-paced reference. Read once after the workshop. Bookmark for the first month.

---

## 1. What Codex is — and isn't

**Is:** an *agentic* coding stack from OpenAI. A teammate that reads your repo, edits files, runs commands, opens pull requests, and talks to external systems through MCP — across seven surfaces (CLI, IDE, JetBrains, cloud, desktop, mobile, GitHub bot).

**Is not:** the 2021 GPT-3 Codex (deprecated March 2023). Not autocomplete (that's Copilot). Not chat-in-IDE (that's Cursor). Not a chatbot (that's ChatGPT).

**The category difference is the agent loop.** Codex can call tools. Tools run on your machine (or in an ephemeral cloud VM, or in a remote SSH devbox). Side effects happen. You stay in control via two dials: the **sandbox** (what's possible) and the **approval mode** (when Codex pauses to ask).

**Three moves to remember:** Read → Plan → Act.

**One mental model:** a teammate who can touch your keyboard, with two dials that let you tune from "asks every step" to "fully autonomous in a VM." Everything else in this handout is about giving that teammate better context, better tools, and better guardrails.

---

## 2. Install and first run

```bash
# Install
npm i -g @openai/codex

# Verify
codex --version

# Sign in — opens browser to chatgpt.com or accepts an OPENAI_API_KEY
codex login

# First run
cd ~/your-repo
codex
```

You'll be prompted for either ChatGPT Plus / Pro / Business / Enterprise / Edu account login (browser flow) or an `OPENAI_API_KEY`. For the workshop start with Plus; switch to Pro tier or API once you're consistently exhausting the 3-hour and 5-hour rolling windows.

**Required:** Node 20+. macOS, Linux, or Windows (WSL recommended for the best CLI experience).

**Test it:**

```
> what does this repo do? read AGENTS.md if it exists, otherwise summarize from the top-level files.
```

If you got a coherent answer, you're set up.

**Alternative no-install path:** chatgpt.com/codex works in the browser. Each task spins up an ephemeral cloud VM. Good for trying Codex without installing anything; weak for tight feedback loops since each task is a fresh VM.

---

## 3. The 7 surfaces — pick the door for the job

| Surface | When to reach for it |
| ------- | -------------------- |
| **Codex CLI** | Daily driver. Deep work. CI / cron / shell scripts via `codex exec`. |
| **Codex IDE extension** | VS Code / Cursor / Windsurf. Inline edits with Cmd+K, agent panel with Cmd+Shift+I. |
| **Codex JetBrains plugin** | IntelliJ / PyCharm / WebStorm / Rider / GoLand (2025.3+). Full feature parity with VS Code extension. |
| **ChatGPT Codex (cloud)** | chatgpt.com/codex — async tasks, ephemeral VMs, returns a draft PR. From phone or anywhere not at your laptop. |
| **Codex desktop app v2** | Computer-use, in-app browser, 90+ plugins, multi-agent (5 concurrent), PR review, remote SSH devboxes. |
| **ChatGPT mobile** | Kick off cloud tasks from your phone. Review and merge in browser. |
| **GitHub bot (`@openai-codex[bot]`)** | Tag on issues / PR comments. Async draft-PR workflow. |

**Same brain, same models, same AGENTS.md, same MCPs across all seven.** Pick the right surface for the moment, not for the week. Most engineers settle on **CLI plus IDE extension plus cloud-handoff** for the heavy stuff.

---

## 4. The 6 slash commands you'll actually use

Out of ~15 slash commands inside `codex`, six earn their slot in your muscle memory.

| Command | When to reach for it | Example |
| ------- | -------------------- | ------- |
| `/model` | Task changes character | `/model o5-pro` before a hard architecture decision |
| `/status` | "What mode am I in?" | Run anytime; shows model + sandbox + approval + tokens |
| `/approval` | Trust gradient changes | `/approval untrusted` for a risky branch |
| `/sandbox` | What Codex can do changes | `/sandbox read-only` for the review phase |
| `/clear` | Starting a new task | Between unrelated tasks in same session |
| `/mcp` | "What tools does Codex have right now?" | Lists MCP servers + tools available |

Beyond the six: `/plan` (force plan mode), `/review` (review the staged diff), `/save <name>` and `/load <name>` (persist conversations), `/resume` (latest saved), `/copy` (last response to clipboard), `/fast` (smaller-model toggle), `/personality` (tone), `/experimental` (toggle Skills, Apps, Smart Approvals), `/help`.

---

## 5. The 8 models — one decision rule

> **GPT-5.5 by default. GPT-5 mini for drudgery. o5-pro when you hit a wall. GPT-5.4 only when you need million-token context.**

| Model | Use it for | Multiplier vs default |
| ----- | ---------- | --------------------- |
| **GPT-5.5** | Daily driver, hard problems, agent mode | 1× (default) |
| **GPT-5.4** | 1M-context, multi-app workflows, whole-repo reads | ~1× (slower, expensive) |
| **GPT-5.3-Codex** | Multi-file refactors, code-first tasks | 1× |
| **GPT-5.2-Codex** | SOTA SWE-Bench Pro tasks, complex engineering | 1× |
| **GPT-5 mini** | Cheap subagents, plans, summaries, classification | 0.25× |
| **o5-pro** | Architecture, hardest bugs, deep reasoning | 3× |
| **o4-mini** | Fast reasoning on messy code | 0.33× |
| **Claude Opus / Sonnet (BYOK)** | Multi-provider routing via Agents SDK | via API |

**Why not always GPT-5.4 for the 1M context?** Bigger context isn't smarter — attention spreads thin. For most tasks, GPT-5.5 with focused context outperforms GPT-5.4 with sprawling context. See section 8 (token discipline).

**Reasoning effort** is a separate dial — `low` / `medium` / `high`. Set in `~/.codex/config.toml` or per-session.

---

## 6. The agent loop — the API of Codex

```
01 Read     ← scan repo via ripgrep + filetree, AGENTS.md, MCP @docs
02 Plan     ← write a plan in context (surfaced for approval in /plan mode)
03 Edit     ← multi-file edits inside sandbox; diffs stage for review
04 Run      ← bash, tests, MCP tools, git — gated by sandbox + approval
05 Observe  ← read tool outputs, including failures
06 Iterate  ← fix, re-run, re-read; stop when goal met or you hit Esc
```

Two crosscutting policies overlay every step:

- **Sandbox** (read-only / workspace-write / trusted / danger-full-access) — what's even possible.
- **Approval policy** (untrusted / on-failure / on-request / never) — when Codex pauses to ask.

**Every behavior you'll ever change in Codex is one of these six steps plus the two policies.** Memorize it. The next sections all map back to it.

---

## 7. The two dials — sandbox & approval

### Sandbox modes (what Codex can do)

| Mode | Effect | Use for |
| ---- | ------ | ------- |
| `read-only` | Read any file. Cannot write. | Reviews, explanations, audits |
| `workspace-write` | Write inside repo. No network. | Most editing tasks (default) |
| `trusted` | Write inside repo + network access | Tasks that install dependencies |
| `danger-full-access` | Full host. Anywhere. Any net. | Ephemeral VMs only |

Enforced at OS level: macOS Seatbelt, Linux landlock+seccomp, optional container.

### Approval modes (when Codex asks)

| Mode | Effect | Use for |
| ---- | ------ | ------- |
| `untrusted` | Asks before every edit / command | Unfamiliar repos, first hour |
| `on-failure` | Asks only when a command fails | Tasks with clear success criteria |
| `on-request` | Asks on risky / network / out-of-sandbox | Default for `--full-auto`. Most work. |
| `never` | Never asks | CI / cron / overnight VMs |

**Common combinations:**

| Profile | Sandbox | Approval | Use for |
| ------- | ------- | -------- | ------- |
| `default` | workspace-write | on-request | Everyday |
| `paranoid` | workspace-write | untrusted | Unfamiliar code |
| `reviewer` | read-only | untrusted | Code review subagent |
| `cron` | workspace-write | never | Nightly automation in VM |
| `vm` | danger-full-access | never | Ephemeral VM only |

Set these in `~/.codex/config.toml` under `[profiles.<name>]` or pass per-session via `--sandbox` and `--ask-for-approval`.

---

## 8. Setup ritual for a new repo (do this once, ~30 minutes)

### Step 1 — `~/.codex/AGENTS.md` (global)

Keep it under 30 lines. Cover:
- Your shell preferences and toolchain (`use bun, not npm` / `use ripgrep, not grep`).
- Communication style (concise, minimal preamble).
- Your test framework defaults.
- Don'ts that apply everywhere.

### Step 2 — `<repo>/AGENTS.md` (repo-level)

Keep it under 50 lines. Cover:
- What this repo is, who uses it, why it exists.
- How to run / test / deploy. Concrete commands, not prose.
- 3-5 conventions worth enforcing (logging, error handling, naming).
- Paths to deeper docs (don't paste them inline).
- Don'ts (`migrations/`, `src/generated/`, etc.).

### Step 3 — `~/.codex/config.toml` (global config + profiles)

```toml
model = "gpt-5.5"
sandbox_mode = "workspace-write"
approval_policy = "on-request"

[profiles.reviewer]
model = "o5-pro"
sandbox_mode = "read-only"
approval_policy = "untrusted"

[profiles.cron]
sandbox_mode = "workspace-write"
approval_policy = "never"

[mcp_servers.github]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-github"]
env = { GITHUB_PERSONAL_ACCESS_TOKEN = "$GITHUB_TOKEN" }
```

### Step 4 — One custom prompt in `<repo>/.codex/prompts/`

Pick a task you do at least twice a week. Write a 20-30 line markdown file. Examples that pay off:

- `/onboard` — explain this repo to a new engineer
- `/review-pr` — apply your team's PR review rubric
- `/runbook` — generate an incident runbook for a service

### Step 5 — One MCP that matches your work

Pick one of `github`, `postgres`, `playwright`, `linear`, `sentry`, `notion`. Don't install all six. Live with one for a week.

### Step 6 — Commit `<repo>/.codex/` and `<repo>/AGENTS.md` to the repo

```bash
git add .codex/ AGENTS.md
git commit -m "codex: shared agent setup for the team"
```

New engineers `git pull` and immediately have your team's profiles, prompts, and MCP config.

---

## 9. Context discipline (the rules that save you from yourself)

Bigger context windows are a *trap* unless you understand why bigger isn't smarter.

| Window utilization | What to do |
| ------------------ | ---------- |
| < 50% | Crisp. Keep going. |
| 50-70% | Tighten prompts. End the session at next clean boundary. |
| > 70% | `/clear` and start fresh, or `/save` then `/clear`. |

**Three habits that compound:**

1. **One task per session.** Long sessions are not productivity — they're decay. Five 30-min sessions beat one 2.5-hour ramble on every axis: cost, quality, focus.

2. **Read before pasting.** Codex auto-reads files via @file references. `read src/billing/charge.ts and add a unit test for the refund-after-charge race` works better than pasting the file.

3. **Save and load.** `/save research-billing` then `/clear` then `/load research-billing` weeks later. Codex re-summarizes the saved transcript into context — fresh attention, prior knowledge.

---

## 10. Token discipline (the only rules that matter)

Codex switched to per-token billing on April 2, 2026. A turn costs tokens-in plus tokens-out. Subagents drain your pool faster — each pays for its own context. Tool outputs (test logs, file reads) are billed too.

1. **Match model to task.** GPT-5.5 default → GPT-5 mini for drudgery → o5-pro when you hit a wall → GPT-5.4 only for 1M context. Always-o5-pro is the #1 reason teams overspend.

2. **Watch `/status`.** End every session with it for one week. The token meter doesn't lie; vibes do.

3. **One task per session.** Long sessions decay; tokens compound.

4. **Subagents pay for their own context.** Three subagents = three windows. Worth it for parallel research, expensive for trivial tasks.

5. **Tool outputs are billed.** A 5MB log fed back into context is 5MB of input tokens. Pipe through `head` / `tail` / `jq` first.

6. **Audit MCPs and plugins quarterly.** Each loaded MCP is more state on session start. Sprawl is real.

7. **Tune reasoning effort.** `model_reasoning_effort` in config.toml. `low` for routine, `medium` default, `high` for hard problems. Don't pay for thinking you don't need.

8. **Use `--profile cron` for non-interactive runs.** Smaller-model + never-approval combo for triage scripts. 1/5 the cost of `--full-auto`.

**Approximate cost reality:**

```
GPT-5.5 default:   ~$3 / $12 per 1M tokens (in / out)
GPT-5 mini:        ~$0.30 / $1.20 per 1M
o5-pro:            ~$10 / $50 per 1M
GPT-5.4 (1M ctx):  ~$5 / $20 per 1M

A 1-hour deep session with reasoning ≈ ~$1-2 on GPT-5.5
A 40-hour week of heavy use ≈ $40-80 Plus pool covers most of this
```

Plus and Pro tiers include a monthly token allowance; overflow bills at API rates unless an admin cap is set.

---

## 11. Subagents — when to dispatch

A subagent is an isolated Codex with its own context, profile, and MCPs. Returns a summary.

**Dispatch when:**
- Task requires reading > 30 files.
- You need parallel research (3 directions, 1 synthesis).
- Work is independent (won't need feedback mid-flight).
- You want a constrained agent (read-only reviewer, write-restricted doc-writer).

**Sample subagent profiles** to define in `~/.codex/config.toml`:

```toml
[agents.researcher]
model = "gpt-5.4"
sandbox = "read-only"
approval = "never"
mcp_servers = ["web", "github"]

[agents.implementer]
model = "gpt-5.5"
sandbox = "workspace-write"
approval = "on-request"

[agents.reviewer]
model = "o5-pro"
sandbox = "read-only"
approval = "never"

[agents.security-audit]
model = "o5-pro"
sandbox = "read-only"
tools = ["rg", "trufflehog"]

[agents.doc-writer]
model = "gpt-5.5"
sandbox = "workspace-write"
writable_roots = ["docs/", "README.md"]
```

**The dispatch pattern:**

```
> dispatch three subagents in parallel:
  1. researcher: summarize the data model in src/billing/ in 200 words
  2. researcher: list coverage gaps in tests/billing/ as bullets
  3. reviewer: review the current staged diff against AGENTS.md
  Synthesize into a one-page assessment.
```

**Don't dispatch when:**
- Task is 5 files deep — overhead exceeds savings.
- You need to react to interim findings — keep it in the main session.
- Tokens are tight at end of pool window — each subagent has its own context cost.

---

## 12. MCPs — when each one matters

| MCP | Why | Install |
| --- | --- | ------- |
| `github` | Issues, PRs, reviews, code search | `[mcp_servers.github]` with `npx -y @modelcontextprotocol/server-github` |
| `postgres` | Safe read-only queries against dev DB | `npx -y @modelcontextprotocol/server-postgres "$DATABASE_URL"` |
| `playwright` | Browser automation, E2E debugging | `npx -y @playwright/mcp` |
| `linear` | List, create, comment, move issues | `npx -y @linear/mcp-server` |
| `sentry` | Query errors, assign, resolve | `npx -y @sentry/mcp-server` |
| `notion` | Read/write pages, query DBs | Notion's official server |
| `figma` | Fetch frames as JSON | Figma's official server |
| `atlassian` | Jira + Confluence bundle | Atlassian's official server |

**Security:** MCPs run as you, with your credentials. Treat them like SSH keys. Audit before installing. Pin versions in production. The Codex sandbox does not protect you from a malicious MCP.

**Writing your own:** the MCP spec is small (JSON-RPC over stdio). A working server for your internal API is a half-day prototype. Worth it for any system queried 10+ times a week.

```javascript
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';

const server = new Server({ name: 'my-internal-api', version: '1.0.0' });
server.setRequestHandler('tools/list', async () => ({
  tools: [{
    name: 'fetch_user',
    description: 'Fetch a user from our internal API by ID',
    inputSchema: { type: 'object', properties: { id: { type: 'string' } }, required: ['id'] }
  }]
}));
server.setRequestHandler('tools/call', async (req) => {
  if (req.params.name === 'fetch_user') {
    const user = await fetch(`https://api.internal/users/${req.params.arguments.id}`).then(r => r.json());
    return { content: [{ type: 'text', text: JSON.stringify(user) }] };
  }
});
await server.connect(new StdioServerTransport());
```

---

## 13. Custom prompts vs Skills vs Plugins (the right mental model)

| | Custom Prompt | Skill | Plugin |
| -- | ------------- | ----- | ------ |
| Trigger | You invoke it by name (`/onboard`) | Auto-invokes when situation matches | Bundles all of the above |
| File | `.codex/prompts/foo.md` | `~/.codex/skills/bar/SKILL.md` | `codex plugin install <name>` |
| Use for | Repeatable tasks you run | Habits you want Codex to pick up | Sharing community workflows |

**Custom prompt example:**
`.codex/prompts/onboard.md`:
```markdown
You are onboarding a new engineer.
Read AGENTS.md, list every external service this repo talks to,
then summarize the dev loop in under 200 words.
```
Invoke: `/onboard`

**Skill example:**
`~/.codex/skills/debugging/SKILL.md`:
```markdown
---
name: debugging
description: Use when investigating a bug — root cause first, fix second
---
1. Reproduce deterministically.
2. Hypothesis BEFORE changing code.
3. Failing test that captures the bug.
4. Fix until test passes.
5. Regression guard.
```
Auto-invokes when the prompt mentions a bug.

**Plugin example:** `github`, `linear`, `playwright` from the marketplace. Pick one this week. Don't install five at once.

---

## 14. AGENTS.md template (under 50 lines)

```markdown
# <repo-name>

This repo is the <one-line summary>.

## Dev loop

```bash
make install    # bun install
make test       # vitest run
make dev        # local dev (port 8787)
make typecheck  # tsc --noEmit
```

## Conventions

- TypeScript strict; no `any` without a justifying comment.
- Errors: throw `AppError` (see `src/errors.ts`). Don't swallow.
- Logging: `logger.info({ event, ...fields })` — never `console.log`.
- DB: every query through `src/db/`. No inline SQL in handlers.
- HTTP: handlers in `src/handlers/`. Responses via `respond.ok` / `respond.err`.

## Where to look

- Architecture: `docs/architecture.md`
- API spec: `docs/api.md` (OpenAPI; source of truth)
- ADRs: `docs/adr/`

## Don't

- Modify `src/generated/*` by hand. Regenerate via `make codegen`.
- Touch `migrations/` outside of a migration PR.
- Commit anything in `.env*`. They are gitignored for a reason.
- Add new dependencies without a justification in the PR description.
```

That's a good AGENTS.md. Concrete commands, concrete rules, concrete pointers.

---

## 15. The first month (in order)

**Week 1 — install and write AGENTS.md.**
Install Codex. Drop a 30-line AGENTS.md into one repo. Use `codex` for at least one real task per day. Run `/status` at the end of every session.

**Week 2 — first custom prompt.**
Write one `.codex/prompts/<name>.md` for a task you do twice a week. Commit it to the repo so the team gets it.

**Week 3 — first MCP.**
Install one MCP server. Use it on three real tasks. Decide if it earns its keep. (Suggestion: start with `github`.)

**Week 4 — first subagent profile.**
Define a `reviewer` or `researcher` profile in `~/.codex/config.toml`. Dispatch it on at least one real task. See if the parallel-then-synthesize pattern fits.

**After month 1:** Skills, plugins, the Agents SDK, computer-use in the desktop app. Spec-driven workflows for cross-cutting features.

---

## 16. Spec-driven workflow (senior pattern)

```
Requirements  →  Design  →  Task breakdown  →  Implement  →  Verify
   (what/why)   (architect)   (testable units)   (one at a time)  (tests/types/lint)
```

**Junior pattern:** "build me a feature."
**Senior pattern:** "here is the spec, propose a design, break it down, implement task 1."

Same tool. 3x cleaner diffs. 1/4 the rework.

**The mini-spec template:**

```
> /plan
> /model o5-pro

Requirements:
- WHAT: <one sentence>
- WHY: <user value, not implementation>
- ACCEPTANCE: <bullet criteria>

Design:
- Propose architecture in 200 words.
- Sequence diagram for the happy path.
- Type signatures for new functions.
- Wait for my approval before any edit.

Task breakdown:
- Split into 3-5 testable units.
- Each unit: scope + acceptance + dependencies.

Implement task 1.
```

Switch to GPT-5.5 once the design is approved (`/model gpt-5.5`) — implementation doesn't need o5-pro reasoning, and the cost difference compounds across the implementation passes.

---

## 17. Troubleshooting

| Symptom | Likely cause | Fix |
| ------- | ------------ | --- |
| "Codex hallucinated an API that doesn't exist" | Out-of-date training data | Add the relevant MCP (e.g., a Postgres MCP for schema-aware queries; a docs MCP for fresh library refs); paste current docs |
| "Codex got dumb mid-session" | Window past 70% | `/clear`, or `/save` then `/clear` |
| "Cost is 5x what I expected" | Always-o5-pro / always-GPT-5.4 | Set GPT-5.5 default; reach for o5-pro / 5.4 only when needed |
| "Sandbox blocked something I wanted" | Wrong sandbox mode | `/sandbox workspace-write` for editing; `--sandbox trusted` if you need network |
| "Approval prompt won't stop firing" | `untrusted` mode active | `/approval on-request` for everyday work |
| "Session is laggy" | Too many MCPs / plugins on boot | `codex plugin list`; remove what you don't use |
| "Codex won't read a file I want it to" | Path in `.codexignore` or `.gitignore` | Check both; use `--allow` if needed |
| "Cloud task timed out" | Plus-tier cloud time cap | Upgrade to Pro or run locally via CLI |
| "GitHub bot didn't respond" | App not installed on repo | Install `@openai-codex` GitHub App on the repo |
| "Subagent ran but never returned" | Profile uses `never` approval but hit a network call needing auth | Switch profile to `on-request` for that subagent |

---

## 18. Compliance and security cheatsheet

- **Code sent to OpenAI:** Yes, prompts and read files. `.codexignore` and `.gitignore` block files. Enterprise tier uses zero-data-retention endpoints.
- **Training:** Business and Enterprise tenants are not used for training by default. Plus / Pro / Edu individual users can opt out in account settings.
- **HIPAA:** BAA available on Enterprise.
- **SOC 2:** In place.
- **GDPR:** European data residency option on Enterprise.
- **Secret hygiene:** add `.env*` and `secrets/` to `.codexignore`. Subagent profiles can restrict `writable_roots` to specific paths.
- **Audit trail:** Enterprise tier streams every Codex event to your SIEM via webhook.
- **Destructive command protection:** `untrusted` approval mode, or a custom prompt that strips obvious foot-guns.
- **Sandbox enforcement:** OS-level (Seatbelt / landlock+seccomp / containers). Not honor system.

---

## 19. Resources

- **This workshop's tutorial:** https://shashank2577.github.io/awesome-codex-walkthrough/
- **Workshop GitHub repo:** https://github.com/Shashank2577/awesome-codex-walkthrough
- **Official Codex docs:** https://developers.openai.com/codex
- **Codex CLI on GitHub:** https://github.com/openai/codex
- **AGENTS.md spec:** https://agents.md/
- **MCP registry:** https://github.com/modelcontextprotocol/servers
- **OpenAI Agents SDK:** https://developers.openai.com/codex/guides/agents-sdk
- **Codex changelog:** https://developers.openai.com/codex/changelog
- **Internal:** engineering_core@taazaa.com

People worth following:

- Greg Brockman (@gdb) — OpenAI president, Codex announcements
- Sam Altman (@sama) — OpenAI CEO, product cadence
- Andrej Karpathy (@karpathy) — agents and tools
- Logan Kilpatrick (@OfficialLoganK) — DevRel, practical threads
- Simon Willison (simonwillison.net) — Codex CLI field notes
- Theo (@t3dotgg) — Codex + full-stack comparisons on YouTube
- Swyx (@swyx) — Latent Space podcast, dev-tools deep dives
- Olivier Godement (@ogodement) — Head of Product, OpenAI API

---

## 20. Quick-reference card (cut this page out)

```
INSTALL          npm i -g @openai/codex
LOGIN            codex login
RUN              cd repo && codex

THE 6:           /model · /status · /approval · /sandbox · /clear · /mcp

MODEL RULE:      GPT-5.5 default → GPT-5 mini drudgery →
                 o5-pro walls → GPT-5.4 only for 1M context

LOOP:            Read → Plan → Edit → Run → Observe → Iterate

DIALS:           Sandbox  : read-only / workspace-write / trusted / danger
                 Approval : untrusted / on-failure / on-request / never

KILLER PROFILES: reviewer  : o5-pro · read-only · untrusted
                 cron      : workspace-write · never
                 paranoid  : workspace-write · untrusted

AGENTS.md:       global ~/.codex/AGENTS.md   (under 30 lines)
                 repo   <repo>/AGENTS.md     (under 50 lines)
                 dir    <subdir>/AGENTS.override.md (sparingly)

CUSTOM PROMPT:   .codex/prompts/<name>.md  →  /<name> in REPL
SKILL FOLDER:    ~/.codex/skills/<name>/SKILL.md (auto-invokes)
SUBAGENT:        [agents.<name>] in ~/.codex/config.toml

WHEN DISPATCH:   > 30 file reads, parallel research, independent
WHEN MCP:        external system used 10+ times/week
WHEN SPEC:       feature changes touch 3+ files OR cross modules

FIRST MONTH:     AGENTS.md → custom prompt → MCP → subagent

BILLING:         per-token since Apr 2 2026; subagents pay own context
```

---

*Engineering Core · Taazaa · 2026*

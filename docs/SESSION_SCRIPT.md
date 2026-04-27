# OpenAI Codex · 2-Hour Workshop · Presenter Script (Deep Edition)

> **Audience:** working software engineers — most have used Copilot, ChatGPT, or Cursor but never an agentic CLI under their own keyboard.
> **Format:** project the live tutorial site, scroll tab-by-tab, demo in a real terminal alongside.
> **Total:** 120 minutes · 27 tabs + open + Q&A.

---

## How to use this script

Each tab below has the same structure:

- **Why this tab matters** — the one-line hook you can drop if running short.
- **What to say** — verbatim talking points, written in the voice of a senior engineer who's been using Codex in anger since the cloud preview shipped. Read these out loud at home once before the session; they're rhythmically tuned to about 100 words per minute.
- **Demo** — exact terminal commands, with expected output where it lands. Pre-run them once in your sample repo and screenshot the outputs in case live demo fails.
- **Audience moment** — a hands-up question or quick poll to keep them engaged. Skip these only if you're behind schedule.
- **Anticipated Q&A** — the two questions someone in the room will ask. Memorize the answers; don't read them.
- **Pitfall** — the trap juniors fall into for this concept. Naming it in the room saves them weeks.
- **Transition** — the one-sentence bridge to the next tab, designed to make the structure feel inevitable.

If you're more than 5 minutes behind by tab 12, drop the **audience moment** for tabs 13-27 to recover. If you're more than 10 minutes behind by tab 18, also collapse Plugins + Skills into a single 4-minute combined section.

---

## Pre-flight checklist (do 30 minutes before)

- [ ] Sample repo cloned locally with at least 50 files, real tests, real CI config. A toy repo will look like a toy.
- [ ] `~/.codex/AGENTS.md` exists, under 50 lines, and you've reviewed it on screen-zoom.
- [ ] `~/.codex/config.toml` has at least one named profile and one MCP wired up.
- [ ] One MCP installed and working (`github` recommended — most relatable for engineers).
- [ ] One custom prompt in `.codex/prompts/onboard.md` you can invoke live.
- [ ] One subagent profile rehearsed — researcher or reviewer pattern.
- [ ] `codex --version` ≥ current and you've already logged in (`codex login`) so the OAuth dialog doesn't pop up live.
- [ ] Browser zoom set so back-row can read the terminal — usually 150% on a 1080p projector.
- [ ] `/status` was run **at the start of today** so the token meter starts near zero and the per-session number is honest.
- [ ] Network: tutorial site bookmarked + cached. If conference Wi-Fi dies, the site still works.
- [ ] Have screenshots of every demo's expected output as fallback if a live demo hangs.
- [ ] One tab open at chatgpt.com/codex, signed in. You will demo the cloud surface.
- [ ] The Codex VS Code extension installed and signed in, in case someone asks for the IDE demo.

## Timing map

| # | Tab | Min | Cumulative |
| - | --- | --- | ---------- |
| 0 | Welcome + live install demo | 6 | 0:06 |
| 1 | What | 4 | 0:10 |
| 2 | History | 3 | 0:13 |
| 3 | Surfaces | 5 | 0:18 |
| 4 | Plans | 4 | 0:22 |
| 5 | Models | 5 | 0:27 |
| 6 | Agent loop | 5 | 0:32 |
| 7 | Approval modes | 4 | 0:36 |
| 8 | Sandboxes | 5 | 0:41 |
| 9 | CLI | 4 | 0:45 |
| 10 | Slash commands | 4 | 0:49 |
| 11 | codex exec | 4 | 0:53 |
| 12 | IDE extension | 3 | 0:56 |
| 13 | JetBrains | 2 | 0:58 |
| 14 | Cloud agent | 5 | 1:03 |
| 15 | Desktop app | 4 | 1:07 |
| 16 | AGENTS.md | 6 | 1:13 |
| 17 | Subagents | 5 | 1:18 |
| 18 | Custom prompts | 4 | 1:22 |
| 19 | MCP | 6 | 1:28 |
| 20 | Skills | 4 | 1:32 |
| 21 | Agents SDK | 3 | 1:35 |
| 22 | Plugins | 3 | 1:38 |
| 23 | GitHub integration | 4 | 1:42 |
| 24 | What's new | 3 | 1:45 |
| 25 | By role | 3 | 1:48 |
| 26 | Case study | 2 | 1:50 |
| 27 | Resources + close | 2 | 1:52 |
| Q | Q&A buffer | 8 | 2:00 |

> Total content target: ~110 min. Leaves 10 min for slippage + Q&A.

---

## 0 · Welcome + live install (6 min)

**Why this tab matters:** The first 6 minutes set the frame. If they leave thinking "this is autocomplete that opens a terminal," everything else lands wrong. Frame it as a *category change*: an agent under your keyboard, with an explicit sandbox and an explicit approval contract.

**What to say:**

> "Good morning. For the next two hours we're going to learn OpenAI Codex — but I want to start by telling you what we are NOT going to do. We are not going to learn another autocomplete. We're not going to compare to Copilot for the first 90 minutes. We're going to treat Codex as what it actually is: an agent. A teammate that reads your repo, edits your files, runs your tests, opens pull requests, and talks to your databases — all gated by a sandbox you choose and an approval policy you set.
>
> By the end of this session you will have it installed, you will have written an AGENTS.md, you will have one custom prompt, and you will know which knob to turn when it costs too much, when it's too cautious, or when it's too aggressive. That last one — knowing which knob to turn — is the difference between someone who *uses* Codex and someone who *runs* with it.
>
> Quick install while we talk."

**Demo:**
```bash
# In a fresh terminal, projected so the room can see
npm i -g @openai/codex
# (talk through what's happening while the install runs)

codex --version
# codex 0.x.y

cd ~/work/sample-repo
codex login
# (browser opens, sign in with ChatGPT)

codex
```

When `codex` boots, point at the screen:

> "Notice three things in the boot output. One — it just read AGENTS.md. Two — it printed the active model, the sandbox mode, and the approval policy. Three — it shows the writable roots — the directories Codex is allowed to touch. Each of those is a tab we're going to unpack."

**Audience moment:** "Hands up if you've installed Codex CLI before today. Keep them up if you've used it for more than an hour. Keep them up if you've ever written an AGENTS.md." (Usually 30% / 8% / 2%.) "Great — by the end you'll all be in the third bucket."

**Anticipated Q&A:**

- *"Do I need a ChatGPT subscription or an API key?"* — Either works. ChatGPT Plus, Pro, Business, Enterprise, and Edu plans bundle a Codex token allowance. API key works too if you'd rather pay per-token. We'll cover the plans tab in a few minutes.
- *"Is my code sent to OpenAI?"* — Prompts and the files Codex reads are sent to the model API. Enterprise plans use zero-data-retention endpoints; nothing is trained on. We'll cover this in the Plans and Case-study tabs.

**Pitfall:** Don't paste your API key on screen. If you forgot to log in earlier, pause and do it off-screen. `codex login` opens a browser; the OAuth callback is the right path for live demos.

**Transition:** "OK — installed, booted, reading our repo. Let's go to tab 1: what is this thing, really."

---

## 1 · What is Codex (4 min)

**Why this tab matters:** Anchors the mental model. Codex is OpenAI's answer to the "agentic coding" category. Three moves: Read, Plan, Act. Everything in the next two hours is one of these three.

**What to say:**

> "Codex is OpenAI's agentic coding stack. Not a feature in ChatGPT — a stack. It runs in seven places: a CLI, a VS Code extension, a JetBrains plugin, a cloud sandbox at chatgpt.com/codex, a desktop app, the ChatGPT mobile app, and a GitHub bot. Same agent, same models, same AGENTS.md, different surfaces.
>
> Three moves. **Read** — your whole repo, AGENTS.md, MCP-fetched docs and tools, the diff in your branch. **Plan** — the model writes a plan you can approve, explicitly or implicitly. **Act** — multi-file edits, shell commands, MCP tool calls — all executed inside a sandbox you chose at startup, gated by an approval policy you chose at startup.
>
> Three numbers to anchor on. **2 million** weekly active users as of March 2026 — Codex is no longer the small thing. **400K** context tokens on GPT-5.5, the new default — and a 1M-context experimental model called GPT-5.4. **400 million** is roughly the order of magnitude of context tokens that flow through Codex per second now, in production.
>
> The mental model I want you to hold for the next two hours: Codex is a teammate who can touch your keyboard, with two dials — *sandbox* and *approval* — that let you tune from 'asks every step' to 'fully autonomous in a VM.' Everything else on this site is about how to give that teammate better context, better tools, and better guardrails."

**Demo:** No new commands. Point at the running `codex` session. "It's already read AGENTS.md by the time we start typing. By the time we get to tab 6 you'll see exactly what 'agent loop' means."

**Audience moment:** "How many of you have an AGENTS.md or a CLAUDE.md in a repo you own today? Keep that hand up — we'll come back to it in 60 minutes." (Usually 0-3 hands.)

**Anticipated Q&A:**

- *"How is this different from ChatGPT in a browser?"* — Browser ChatGPT can't run your tests against your local repo. Codex CLI can. The agent loop with real tool execution against your filesystem is the category difference. The cloud surface is closer to ChatGPT, but it still spins up an ephemeral VM with your repo and runs commands inside it.
- *"Can I trust it to make changes?"* — Default approval policy is `on-request`: Codex asks before risky things and otherwise just goes. You can set it to `untrusted` (asks every time) or `never` (full autonomy in a sandbox). You graduate up the trust ladder as you watch it work.

**Pitfall:** New users try to "talk to" Codex like it's ChatGPT. Talk to it like a teammate who needs *context*, not entertainment. The best prompts read like Jira tickets, not like Twitter threads.

**Transition:** "Three moves and seven surfaces — but to know where Codex is *now* you need to know where it came from. Tab 2: a quick history."

---

## 2 · History (3 min)

**Why this tab matters:** Engineers anchor better when they know the timeline. Codex is not new — but the agentic Codex you're about to use is a 2025-2026 product, very different from the old GPT-3 Codex of 2021.

**What to say:**

> "Quick timeline. The original Codex was a 2021 GPT-3 fine-tune that powered Copilot's first version. OpenAI deprecated that endpoint in March 2023.
>
> The Codex you're about to use is a *different product*, launched in May 2025, that resurrected the brand for an agentic stack. It started as a cloud-only research preview at chatgpt.com/codex — pure browser, ephemeral VMs. The CLI shipped in September 2025. The IDE extension followed in late 2025. JetBrains in January 2026. The desktop app's big v2 update in April 2026. And the GitHub bot has been quietly shipping since late 2025.
>
> Why this matters for you in this room: the documentation is uneven. There are blog posts from 2021, 2024, 2025, and 2026 all talking about 'Codex' and meaning different things. When you Google, filter for 2025 or later. Anything older is the wrong product."

**Demo:** Scroll through the history tab on the live tutorial. Pause briefly on the May 2025 cloud preview entry and the April 2026 desktop v2 entry.

**Audience moment:** "Anyone in this room remember using the original 2021 Codex API? You're not crazy — it was a thing. It's just not *this* thing." (Get a laugh, move on.)

**Anticipated Q&A:**

- *"Is the GPT-3 Codex still available?"* — No. Deprecated March 2023. Don't be confused by old StackOverflow answers; they reference an endpoint that no longer responds.
- *"Why did OpenAI bring the brand back?"* — The category emerged. Cursor and Claude Code both shipped in 2024-2025. The agentic-coding category was clearly real, OpenAI shipped a new flagship for it, and the old "Codex" name was the obvious fit.

**Pitfall:** Mixing up "Codex" with "Code Interpreter" or "Advanced Data Analysis" inside ChatGPT. Different feature, different product surface. Codex is the dev tool; Code Interpreter is the data-analysis sandbox in chat.

**Transition:** "OK, modern stack, seven surfaces. Let's walk all seven. Tab 3."

---

## 3 · Surfaces (5 min)

**Why this tab matters:** People assume "Codex = the CLI." It isn't. The CLI is one entry point; the cloud, IDE, JetBrains, desktop, mobile, and GitHub bot are all real and they all share your account, your AGENTS.md, your MCP servers, and your token pool. Picking the right door for the job is its own skill.

**What to say:**

> "One brain. Seven doors in. The agent itself doesn't change between surfaces — what changes is the affordance: how you give it inputs, how it shows you outputs, how it asks for permission.
>
> **Codex CLI** — the canonical door. Terminal-native. Best for deep work, headless automation, CI pipelines. If you remember one surface, remember this one.
>
> **Codex IDE extension** — VS Code, Cursor, Windsurf, anything VS Code-compatible. Inline diffs, an Agent panel, a Full-Access toggle. Use this when you want Codex to live next to your editor cursor.
>
> **Codex for JetBrains** — IntelliJ, PyCharm, WebStorm, Rider, GoLand. Plugin since 2025.3. Sign in with ChatGPT, API key, or JetBrains AI subscription.
>
> **ChatGPT Codex (cloud)** — chatgpt.com/codex. Each task spins up an ephemeral cloud sandbox preloaded with your repo. You review diffs, then merge a draft PR. Zero install. Great for non-code teammates who need to file a small fix.
>
> **Codex desktop app** — macOS and Windows. The April 2026 v2 update added computer-use, an in-app browser, 90+ plugins, multi-agent (up to 5 concurrent tasks), PR review, and remote SSH devboxes. This is the surface to watch in 2026.
>
> **ChatGPT mobile** — kick off a Codex task from your phone. Review the diff. Approve the merge. Useful for overnight tasks you want to check at breakfast.
>
> **GitHub integration** — `@openai-codex[bot]` on issues and PR comments. It opens draft PRs and addresses review comments. The async surface — you don't even open Codex; it comes to your inbox.
>
> Pick the door for the job. Most engineers settle on **CLI plus IDE plus cloud-handoff for the heavy stuff.** That's the right starting point."

**Demo:** Click through the seven surfaces on the live tutorial. Then bring up VS Code with the Codex extension panel. Type the same prompt in CLI and IDE: `> what test files cover the billing service?` Show that the answer is identical. "Same brain. Different room."

**Audience moment:** "Show of hands — who works in VS Code? IntelliJ? Vim/neovim? Cursor? Different IDE?" — gauge the room so you know which door to emphasize. "Anyone work primarily in their terminal — tmux + neovim + everything-CLI? Show of hands. You'll love the CLI surface."

**Anticipated Q&A:**

- *"Can I use it in (my obscure editor)?"* — If your editor has a terminal, yes. Run `codex` in a split. The IDE-specific extensions add diff UI and inline edits, but the CLI works everywhere.
- *"Can I run a task in the cloud and pick it up locally?"* — Yes. Cloud-handoff is a specific feature. Start a task at chatgpt.com/codex; when it finishes, click "Open in CLI" and your local terminal continues from the cloud transcript.

**Pitfall:** Don't install all seven surfaces on day one. Pick CLI plus your daily editor. The cognitive overhead of learning all surfaces at once is real, and the CLI alone covers 80% of the territory.

**Transition:** "Same brain. But which plan are you actually paying for? Tab 4 — pricing reality."

---

## 4 · Plans (4 min)

**Why this tab matters:** Codex pricing changed materially on April 2, 2026 — token-based billing replaced per-message billing. Engineers can't reason about cost without understanding their plan's monthly token pool and the 3-hour and 5-hour rolling windows.

**What to say:**

> "Codex has seven plan tiers. The big rules first.
>
> **Free** — limited cloud usage, GPT-5 mini tier. Use for evaluation, not real work.
>
> **Go ($5/mo)** — students and hobbyists. Base usage. Don't choose this for daily work.
>
> **Plus ($20/mo)** — the default for individual developers. Codex in CLI, IDE, and cloud. GPT-5.5 access. Two rolling windows: a 3-hour budget and a 5-hour budget that reset on a sliding window. GitHub integration. This is what you pick first.
>
> **Pro $100/mo** — heavy users. 5× Plus Codex usage. Priority queueing. Longer task timeouts. Beta gating for new features.
>
> **Pro $200/mo** — many agents in flight. 20× Plus usage. 25× through May 31, 2026 promo. Parallel cloud tasks. Direct support.
>
> **Business ($25/user/mo)** — startups and mid-market. Admin console, SSO, audit log, no model training. Shared workspaces.
>
> **Enterprise** — custom contracts. Dedicated infra option. Custom retention. Private connectors. SAML, SCIM, DLP.
>
> The thing that matters most for your wallet: **billing is per-token, not per-message, since April 2 2026.** A turn costs tokens-in plus tokens-out. Subagents drain your pool faster because each one pays for its own context window. Tool outputs (test logs, file reads) are billed too. We'll cover token discipline in detail later."

**Demo:** Pull up the live tutorial's pricing table. Walk down it. Optionally: open chatgpt.com → Settings → Subscriptions to show your live plan.

**Audience moment:** "How many of you are on a paid ChatGPT plan today? How many on Plus? Pro? Business? Enterprise?" — gauge the room.

**Anticipated Q&A:**

- *"I'm a contractor across three clients — do I need three subscriptions?"* — One Plus subscription works across machines. For client work that requires SSO and BAA, you'll be on the client's Business or Enterprise tenant.
- *"Can I use the Codex API directly without ChatGPT?"* — Yes. `codex login` accepts an OPENAI_API_KEY. You'll be billed per-token, no monthly pool. Most teams start on Plus and graduate to Enterprise + API hybrid.

**Pitfall:** Engineers see the $200/mo Pro tier and think "if I'm working hard I need that." Wrong. Most engineers fit comfortably in Plus. Watch the `/status` token graph for two weeks before upgrading.

**Transition:** "Plans are about how much. Models are about what — and what for. Tab 5."

---

## 5 · Models (5 min)

**Why this tab matters:** Model choice is the biggest lever on cost, latency, and capability. A junior using GPT-5.4 for everything will burn 5x what a senior using GPT-5.5 + GPT-5 mini correctly will. This is the one tab where habit changes save real money.

**What to say:**

> "Eight model rows on screen. Six matter. Three you'll use weekly.
>
> **GPT-5.5** — the default. New as of April 2026. Strong tool use, computer-use, long-horizon agent work. Reach for it for daily driving, hard problems, agent mode.
>
> **GPT-5.4** — experimental 1M-context flagship. Long-horizon workflows that span dozens of files or multiple apps. Use sparingly — it's expensive and slower.
>
> **GPT-5.3-Codex** — code-tuned. Lower hallucination on diffs. Use for multi-file refactors and code-first workflows where you don't need broader reasoning.
>
> **GPT-5.2-Codex** — released April 2026 alongside 5.5. SOTA on SWE-Bench Pro and Terminal-Bench 2.0. For complex, real-world software engineering tasks.
>
> **GPT-5 mini** — cheap reasoning. Great for fast classification, routing, summaries, and cheap subagents. Roughly a quarter the cost of GPT-5.5.
>
> **o5-pro** — reasoning-first. Long chain-of-thought for hard bugs and architecture. About 3x GPT-5.5 cost. Reach for it when you've stared at a problem for an hour and you need depth.
>
> **o4-mini** — classic fast reasoning. Still excellent. About a third the cost of 5.5.
>
> **Claude Opus 4.7 / Sonnet 4.6** — third-party Anthropic models, available via your own API key (BYOK) inside the Agents SDK. Useful when you want to mix providers in a single agent flow.
>
> The decision rule: **GPT-5.5 by default. GPT-5 mini for drudgery. o5-pro when you hit a wall. GPT-5.4 only when you need million-token context.** That's the whole rule. Internalize it and you'll spend half what your colleagues spend.
>
> Reasoning effort is a separate dial: low / medium / high. Set it once in `~/.codex/config.toml` or per-session with `--effort high`. High costs more tokens but reasons longer."

**Demo:**
```bash
$ /model
> select a model
  [1] gpt-5-mini      · cheap, fast
  [2] gpt-5.5         · default (current)
  [3] gpt-5.4         · 1M context, experimental
  [4] gpt-5.3-codex   · code-tuned
  [5] o5-pro          · reasoning
$ 5
⟶ switched to o5-pro

$ /status
model: o5-pro
sandbox: workspace-write
approval: on-request
tokens used (3h window): 12,400 / 80,000
```

While it shows, narrate: "Notice three things — the model name, the sandbox mode, the approval policy. Those three plus the token meter are what `/status` prints. Run `/status` whenever you want to know what mode you're in."

**Audience moment:** "What's the most expensive AI tool run you've ever had? In dollars? Anyone above $50?" — usually a few hands. "By the end of this session you'll have the math to predict that number before you start a task."

**Anticipated Q&A:**

- *"Can I mix models in one session?"* — Yes. `/model` switches mid-session. Common pattern: plan in o5-pro, implement in GPT-5.5, clean up in GPT-5 mini.
- *"Why not always GPT-5.4 for the 1M context?"* — Cost compounds. 1M of context is also 1M of attention spread thin — for many tasks GPT-5.5 with focused context outperforms GPT-5.4 with sprawling context. Bigger context isn't smarter; we'll cover this in tab 16.

**Pitfall:** People discover o5-pro and use it for every task. Cost spirals fast. o5-pro is for the *hard* problem, not the typical problem. If you wouldn't escalate the same task to a staff engineer, don't escalate the model.

**Transition:** "Now we know the model. Let's open the engine. Every Codex behavior is one of six steps. Tab 6."

---

## 6 · Agent loop (5 min)

**Why this tab matters:** This is the API of Codex. Once you internalize the six steps — Read, Plan, Edit, Run, Observe, Iterate — every customization becomes obvious. You point at a step and say "I want to change behavior here."

**What to say:**

> "Memorize this loop. It will return on every tab from here on out.
>
> Step 1: **Read.** Codex scans the repo. It uses ripgrep, file-tree exploration, and `@docs` references for fast context gathering. It reads AGENTS.md, then maybe sub-directory AGENTS.override.md files, then the files relevant to your prompt. It's deliberate about what it loads — it isn't trying to ingest the whole repo.
>
> Step 2: **Plan.** Codex writes a short plan in context. In `/plan` mode this plan is surfaced for your approval before any edit happens. Outside plan mode, the plan is implicit — the model 'thinks' about what to do, but doesn't pause for your sign-off.
>
> Step 3: **Edit.** Codex applies multi-file edits inside the sandbox. Diffs stage for review by default — you see them, you approve, they land. In `--full-auto` mode, edits auto-apply unless they leave the sandbox or trigger an approval rule.
>
> Step 4: **Run.** Codex executes tools — bash commands, tests, MCP server calls, git operations — gated by your sandbox + approval policy. This is where actual side effects happen.
>
> Step 5: **Observe.** Codex reads command output, including failures. Pulls stack traces back into context. This is where it 'feels' the world responding.
>
> Step 6: **Iterate.** Codex fixes, re-runs, re-reads. Stops when the goal is met, the turn budget is exhausted, or you hit Esc.
>
> Two crosscutting policies make this loop useful: the **sandbox** (what side effects are even possible) and the **approval policy** (when Codex pauses to ask). Those are the next two tabs.
>
> The reason this matters: if you ever want Codex to behave differently, you don't write a plugin from scratch. You point at one of these six steps and slip in your AGENTS.md, your MCP server, your custom prompt, or your sandbox setting."

**Demo:** Run a real task in the live session and narrate each step:
```
> add a /healthz endpoint that returns {status, version, uptime} in src/handlers/healthz.ts. then run npm test.
```

As Codex works, narrate: "Step 1 — it's reading src/handlers/. Step 2 — it's writing a plan in context. Step 3 — there's the diff. Step 4 — it's running npm test. Step 5 — it's reading the test output. Step 6 — green. Done."

**Audience moment:** "Tell me which step you'd customize for: (a) requiring a JIRA ticket on every prompt, (b) running a linter after every edit, (c) Slack-pinging me when a long task finishes." (Answers: an UserPromptSubmit-style hook in AGENTS.md or a custom prompt template, a PostToolUse-style hook via your MCP/skills config, a notification skill or shell wrapper. We'll go deeper in skills + AGENTS.md tabs.)

**Anticipated Q&A:**

- *"Does Codex stream its thinking?"* — Yes for o-series models with high reasoning effort. The plan and tool calls are visible as they happen. For GPT-5.5 you see the plan before edits.
- *"What stops Codex from running an infinite loop?"* — Turn budget. There's a maximum number of model turns per task. You can tune it; the default is reasonable. You can also press Esc once to stop the current turn or Ctrl+C twice to exit.

**Pitfall:** Engineers expect step 1 (Read) to load everything. It doesn't. Codex deliberately reads on demand. If you want it to know about a file it didn't read, say so explicitly: `read src/billing/charge.ts before answering.`

**Transition:** "Six steps. Two policies overlay them. Tab 7 — approval modes."

---

## 7 · Approval modes (4 min)

**Why this tab matters:** This is one of two dials that determine how aggressive Codex is. The right approval mode changes by task. Knowing the four modes by name is the first move toward trusting the agent without losing control.

**What to say:**

> "Four approval modes. They control *when Codex pauses to ask you.*
>
> **untrusted** — Codex asks before every edit or command outside a trusted set. Maximum caution. Use this in unfamiliar repos for the first hour.
>
> **on-failure** — Codex proceeds autonomously until a command fails, then asks you what to do. Good for tasks where success is well-defined.
>
> **on-request** — the default for `--full-auto`. Codex asks only when it leaves the sandbox, touches the network, or runs a risky command. This is what you'll use 80% of the time.
>
> **never** — Codex never asks. Pairs with workspace-write or lower sandboxes. Use only when you're truly autonomous — a CI run, an overnight task in a VM.
>
> The dial works like this: untrusted is paranoia, on-failure is reactive, on-request is balanced, never is autonomous. Match to the task. A new repo? untrusted. A tight refactor with green tests? on-request. A nightly cron in a VM? never.
>
> You can switch modes mid-session with `/approval`. You can also set a default in `~/.codex/config.toml` so every session boots with your preferred mode. And you can specify a per-profile mode — your `review` profile might be on-request, your `cron` profile might be never."

**Demo:**
```bash
$ codex
> /status
model: gpt-5.5
sandbox: workspace-write
approval: on-request

> /approval untrusted
⟶ approval policy: untrusted (will ask before every edit + command)

> /approval on-request
⟶ approval policy: on-request (will ask on risky operations)
```

Then ask Codex to do something risky:
```
> delete the file src/__deprecated__.ts
```
Watch it pause and ask.

**Audience moment:** "What approval mode would you use for: rewriting a config file in a brand new repo (untrusted), a refactor in a familiar codebase (on-request), an overnight cron that triages issues (never)? Quick poll."

**Anticipated Q&A:**

- *"Can I have different approval modes for different tools?"* — Yes, indirectly: through your sandbox + writable_roots config. A read-only sandbox skips approval for reads but blocks writes outright.
- *"Does approval mode affect the model's planning?"* — No. The model writes the same plan. The difference is whether step 4 (Run) pauses to ask you.

**Pitfall:** Defaulting to `never` early on. The dial exists for a reason. Untrusted feels slow at first, but the friction of seeing every command is exactly what builds your intuition for when Codex is right and when it's about to do something dumb.

**Transition:** "Approval mode is *when* Codex asks. Sandbox is *what Codex can even do.* Tab 8."

---

## 8 · Sandboxes (5 min)

**Why this tab matters:** The sandbox is the security boundary. It's enforced by the OS — macOS Seatbelt, Linux landlock+seccomp, optional containers. If you only remember one thing about Codex security, remember the four sandbox modes.

**What to say:**

> "Four sandbox modes. They control *what Codex can do at all.*
>
> **read-only** — Codex may read any file but may not write. Ideal for explain / review tasks. The PR-review surface uses this by default.
>
> **workspace-write** — Codex may write anywhere inside the current repo. Network is disabled. Nothing outside the repo is reachable. This is the safe default for most edits.
>
> **trusted** — Codex may write and reach the network inside the workspace. Good for tasks that need to install dependencies or fetch packages.
>
> **danger-full-access** — Full host access. Writes outside the repo, arbitrary network, no guardrails. **Use only in ephemeral VMs.** Don't run this on your daily-driver machine.
>
> Three things to know about how the sandbox is enforced.
>
> One — on macOS, it's enforced by **Seatbelt** policies. Codex spawns child processes inside a Seatbelt profile. You can inspect the profile; it's plain XML.
>
> Two — on Linux, it's **landlock + seccomp**. Landlock for filesystem, seccomp for syscalls. Same idea: kernel-level enforcement, not honor system.
>
> Three — for the most paranoid cases, you can run Codex inside a **container** with a `--sandbox container` mode that adds a bridge layer. Sentry, security teams, and regulated environments live here.
>
> The dial: read-only for reviewers, workspace-write for editors, trusted when you need network, danger-full-access for VMs. Match to the task. The cloud surface and the desktop devboxes default to a higher-trust sandbox because they *are* ephemeral VMs."

**Demo:**
```bash
$ codex --sandbox read-only --ask-for-approval untrusted
> /status
sandbox: read-only
approval: untrusted

> rm src/dead_code.ts
⟶ BLOCKED: sandbox read-only does not allow writes.

$ /sandbox workspace-write
⟶ sandbox: workspace-write

> rm src/dead_code.ts
⟶ approve? (y/n)
```

Show that the sandbox is enforced *before* the approval prompt. Even if you said `never` for approval, a read-only sandbox would still block the write.

**Audience moment:** "Match the mode to the job. (a) Reviewing a PR. (b) Writing a feature in your sample repo. (c) Letting Codex run apt-get install. (d) An overnight cron in a VM." (Answers: read-only, workspace-write, trusted, danger-full-access.)

**Anticipated Q&A:**

- *"What if I want to allow writes to one path outside the repo?"* — `writable_roots` in config.toml. Add absolute paths. Codex can write there even in workspace-write mode.
- *"Can the sandbox be bypassed?"* — Not from inside the agent. The sandbox is OS-level. The escape hatch is `--dangerously-bypass-approvals-and-sandbox`, and that's a flag a human types at startup, not something the model can produce.

**Pitfall:** Engineers see `danger-full-access` and assume "I'll just use that on my laptop, I'm an adult." Don't. The sandbox catches things you didn't think of — a misread prompt, an MCP tool returning unexpected output that contains a shell injection, an overzealous test runner. The sandbox is your friend.

**Transition:** "Approval and sandbox are policies. The CLI is where you set them. Tab 9."

---

## 9 · Codex CLI (4 min)

**Why this tab matters:** The CLI is where everything else attaches. If you can boot the CLI in your sample repo, configure it, and run an interactive task, you can do everything else in this workshop.

**What to say:**

> "The CLI is `codex`. One binary, after `npm i -g @openai/codex`. Three modes of use.
>
> **Interactive** — `codex` in your repo. Opens a REPL. You type prompts; Codex reads, plans, edits, runs.
>
> **One-shot** — `codex exec '<prompt>'`. Runs the task non-interactively, prints final output, exits. Built for CI and shell pipelines. We'll go deep on this in tab 11.
>
> **Review** — `codex review <branch>`. Acts as a PR reviewer. Reads the diff, prints comments. Fast.
>
> The flags that matter on day one:
>
> - `--model gpt-5.5` — pick the model
> - `--sandbox workspace-write` — set the sandbox
> - `--ask-for-approval on-request` — set the approval mode
> - `--profile <name>` — boot with a named profile (review, cron, default, whatever you defined)
> - `--full-auto` — shortcut for sandbox=workspace-write + approval=on-request
> - `--dangerously-bypass-approvals-and-sandbox` — escape hatch for VMs
>
> Config lives in `~/.codex/config.toml` for global settings and `<repo>/.codex/config.toml` for repo overrides. Profiles let you stamp out named bundles of model + sandbox + approval + MCP servers. We'll see profiles again when we get to subagents."

**Demo:**
```bash
$ codex
> /status
model: gpt-5.5
sandbox: workspace-write
approval: on-request
writable roots: ~/work/sample-repo

$ codex --profile review --sandbox read-only
> /status
profile: review
model: o5-pro
sandbox: read-only
approval: untrusted

$ codex --version
codex 0.x.y
```

**Audience moment:** "What's the first flag you'd use? Show of hands for `--model gpt-5.4`, `--full-auto`, or `--profile review`." Most will say `--full-auto`. "OK — and what sandbox does that imply? (workspace-write.) Good — you already know more than you think."

**Anticipated Q&A:**

- *"Where does `codex` store its config?"* — `~/.codex/config.toml` for global, `<repo>/.codex/config.toml` for repo override, `<repo>/.codex/AGENTS.md` for instructions, `<repo>/.codex/prompts/` for custom prompts.
- *"Is there a way to see the effective config after layering?"* — `codex config` prints it. Useful when a profile + flags + repo override are all interacting.

**Pitfall:** Engineers add flags to muscle memory and forget they're set. `--dangerously-bypass-approvals-and-sandbox` should never live in your shell alias. Make it a typed-once thing.

**Transition:** "The CLI runs interactive. Inside the REPL you have slash commands. Tab 10."

---

## 10 · Slash commands (4 min)

**Why this tab matters:** The slash commands are the levers on a running session. There are roughly 15 of them. You only need to remember six.

**What to say:**

> "Six slash commands earn their slot in your muscle memory.
>
> **/model** — switch model. Reach for it when the task changes character. Plan in o5-pro, implement in GPT-5.5.
>
> **/status** — show model, approval policy, writable roots, token usage. Run it whenever you're confused about what mode you're in.
>
> **/approval** — switch approval mode mid-session. Useful when you start a task in untrusted, gain confidence, and want to escalate to on-request.
>
> **/sandbox** — switch sandbox mid-session. Same idea. Read-only for the review phase, workspace-write for the implement phase.
>
> **/clear** — wipe transcript, reset session, start fresh. Use it between unrelated tasks.
>
> **/mcp** — list connected MCP servers and their tools. The fastest way to see what your agent can reach.
>
> Beyond the six: **/plan** forces plan mode for the next task. **/review** asks Codex to review the current diff. **/save <name>** persists the conversation under a key. **/load <name>** resumes it. **/resume** is a shortcut for the most recent saved session. **/copy** copies the last response to your clipboard. **/fast** toggles a smaller-model fast-response mode for chatty back-and-forth. **/personality** switches conversational tone. **/experimental** toggles unreleased features. **/help** lists everything.
>
> The pattern: slash commands are state changes. Plain prompts are work."

**Demo — run six in one minute:**
```
$ codex
> /status
model: gpt-5.5 · sandbox: workspace-write · approval: on-request · 8,200 tokens used

> /model gpt-5.4
⟶ switched to gpt-5.4

> /sandbox read-only
⟶ sandbox: read-only

> /approval untrusted
⟶ approval policy: untrusted

> /mcp
github · 12 tools
postgres · 4 tools
playwright · 8 tools

> /clear
⟶ transcript cleared
```

**Audience moment:** "Out of those six, which would you reach for *least often*? My guess is /clear because people forget it's free to start over. Anyone disagree?"

**Anticipated Q&A:**

- *"What happens to my transcript on /clear?"* — Discarded. The session ID may survive (so /status keeps token counts cumulative for the current pool window), but the conversation is gone. /save before /clear if you want it back.
- *"Is there a /compact like Claude Code has?"* — Not as a first-class slash command in Codex. Codex auto-summarizes when the window fills. The way to keep context tight is shorter prompts and more `/clear` between tasks.

**Pitfall:** People learn one slash command (often /model) and forget the rest exist. Run `/help` once a week — you'll discover one you forgot.

**Transition:** "Interactive REPL is for humans. Scripts need non-interactive. Tab 11."

---

## 11 · codex exec (4 min)

**Why this tab matters:** `codex exec` is how Codex enters the rest of your toolchain — CI, cron, git hooks, Makefiles. It's a one-shot, non-interactive form that writes its final answer to stdout and exits. If you understand `codex exec`, you can put a Codex-shaped step in any pipeline.

**What to say:**

> "`codex exec` is one-shot Codex. You give it a prompt, it runs the agent loop, it prints the final answer, it exits with a status code. Like `curl` for agents.
>
> Three flag combos to know.
>
> **`codex exec '<prompt>'`** — vanilla. Default sandbox, default approval. Reads stdin if you pipe.
>
> **`codex exec --full-auto '<prompt>'`** — workspace-write + on-request approval. The sweet spot for autonomous CI.
>
> **`codex exec --dangerously-bypass-approvals-and-sandbox '<prompt>'`** — the escape hatch. Use only in ephemeral VMs. Never in CI on production hardware.
>
> The output format flags matter for scripting:
>
> - `--output-format text` — default. Prints the final response.
> - `--output-format json` — machine-readable. Includes tool calls, token counts, status.
> - `--quiet` — suppresses banners and progress chatter.
>
> Real uses you'll deploy this week: a daily-standup generator, a PR-summary commenter, an issue-triage bot, a 'fix this lint error' shell function, a release-notes generator that runs on tag push. Five working applications of one tool."

**Demo:**
```bash
# 1. Standup from yesterday's commits
git log --since=yesterday --oneline | codex exec --quiet "summarize these for daily standup, 3 bullets"

# 2. Quick code review in CI
codex exec --full-auto --output-format json \
  "review the staged diff for sql injection and missing input validation" \
  | jq '.findings'

# 3. Auto-fix a lint error
eslint src/ --format json | codex exec --full-auto \
  "read this lint output and fix the highest-severity issue. show the diff."

# 4. Generate release notes from git log
git log v1.2.0..v1.3.0 --oneline | codex exec --quiet \
  "summarize as release notes grouped by feat/fix/chore"
```

Walk through each in the live demo if time allows; otherwise do one and reference the rest.

**Audience moment:** "Name one shell pipeline you ran this week that ended with you copy-pasting output into ChatGPT. That's a `codex exec` waiting to happen. Take 30 seconds and shout one out." Take 2-3, sketch the `codex exec` line for one.

**Anticipated Q&A:**

- *"Does `codex exec` honor my AGENTS.md?"* — Yes. It runs in the cwd's repo. AGENTS.md, profile, MCPs all apply.
- *"Can I stream output instead of waiting for the final answer?"* — `--output-format json` streams events as JSON lines. Pipe to `jq -c` to handle them as they come.

**Pitfall:** People paste a 100-line prompt into `codex exec` and wonder why it's slow. `codex exec` charges per token like the REPL. Keep prompts tight. Pipe context, don't paste it.

**Transition:** "OK — terminal is covered. Some engineers want this next to their cursor. Tab 12: the IDE extension."

---

## 12 · IDE extension (3 min)

**Why this tab matters:** A lot of engineers won't leave their IDE. The Codex extension brings the agent panel and inline edits into VS Code, Cursor, Windsurf, and every VS Code-compatible fork. Same brain, different room.

**What to say:**

> "The extension is `openai.chatgpt` in the VS Code marketplace. Install once, it works in VS Code, Cursor, Windsurf, and any VS Code fork.
>
> Three modes the extension exposes.
>
> **Chat** — a sidebar conversation. Same as the CLI prompt, with file references like `@src/billing/charge.ts` for explicit context.
>
> **Agent** — the agent panel. You drop a task in, Codex plans, applies edits as inline diffs you accept or reject per hunk. Approval policy honored.
>
> **Agent Full Access** — toggle that switches the active sandbox to workspace-write or trusted. Use with intent.
>
> Two keyboard shortcuts you'll memorize. **Cmd+K** does an inline edit on the current selection — fastest path for a one-line refactor. **Cmd+Shift+I** opens the chat sidebar.
>
> The extension and the CLI share state — your AGENTS.md, your MCPs, your profiles. Switch between them seamlessly. Most engineers I know do plan + heavy refactors in CLI and quick selections in IDE."

**Demo:** Bring up VS Code. Highlight a 5-line function. Cmd+K. Type "add JSDoc and exhaustive type checks." Watch the inline diff. Accept it.

Then open the agent panel: "rewrite this file to use the new error type from src/errors.ts." Show the multi-hunk diff.

**Audience moment:** "Who's a VS Code person?" — show of hands. "Open VS Code right now, install `openai.chatgpt`, log in if you haven't. We'll use it in tab 14."

**Anticipated Q&A:**

- *"Does the IDE extension work alongside Copilot?"* — Yes. They occupy different keyboard shortcuts. Copilot for inline-completion, Codex for agent tasks. Many engineers run both.
- *"Can I run multiple agents in one VS Code window?"* — Yes — VS Code supports multiple agentic extensions concurrently as of February 2026. You can have Codex and Claude Code panels open at the same time.

**Pitfall:** People install the extension and forget about the CLI. The CLI is canonical. Use the extension for fast inline work, the CLI for deep work. Don't pick one and abandon the other.

**Transition:** "Same agent in JetBrains. Tab 13."

---

## 13 · JetBrains (2 min)

**Why this tab matters:** JetBrains users feel left out of a lot of agent tooling. Not here. The Codex JetBrains plugin shipped in January 2026 and works across the family.

**What to say:**

> "The Codex plugin is in the JetBrains marketplace. Works in IntelliJ IDEA, PyCharm, WebStorm, GoLand, Rider, and others — anything 2025.3 or newer.
>
> Three things to know.
>
> **Sign-in options**: ChatGPT account, OpenAI API key, or JetBrains AI subscription. Pick whatever your team is on.
>
> **Feature parity** with the VS Code extension: Chat, Agent, Agent Full Access. Same AGENTS.md. Same MCP. Same approval policy.
>
> **Plugin path**: Settings → Plugins → Marketplace → search 'Codex'. Install. Restart. Sign in. Done."

**Demo:** If you have IntelliJ open, show the plugin panel. Otherwise scroll through the JetBrains tab on the live tutorial.

**Audience moment:** "Anyone here in JetBrains by default?" — show of hands. Often a quarter of the room.

**Anticipated Q&A:**

- *"Does the plugin work with PyCharm Community?"* — Yes, all editions including Community. JetBrains 2025.3+.
- *"Can I have Codex and JetBrains AI Assistant active at the same time?"* — Yes. They can coexist. Most teams pick one as primary and ignore the other; running both adds noise.

**Pitfall:** None major.

**Transition:** "Now — the surface that gets the most attention in 2026: the cloud agent. Tab 14."

---

## 14 · Cloud agent — chatgpt.com/codex (5 min)

**Why this tab matters:** This is the most-marketed surface and the most misunderstood. It's not "ChatGPT but for code." It spins up an ephemeral cloud sandbox, clones your repo, runs the agent, and hands back a draft PR. Different mental model from the CLI.

**What to say:**

> "Open chatgpt.com/codex. Pick a repo. Start a task. Codex spins up an ephemeral cloud VM, clones the repo, runs the agent loop in that VM, and hands back a draft PR you review and merge.
>
> Three things make this surface different from the CLI.
>
> **Ephemeral sandbox** — the VM dies after the task. No state persists between tasks. This is by design — fresh, clean, secure.
>
> **Async by default** — you start the task, you walk away. Notifications when it's done. You review the diff in the browser, then merge.
>
> **Same AGENTS.md** — your `~/.codex/AGENTS.md` and the repo's `AGENTS.md` apply in the cloud sandbox. The agent has the same instructions it would have on your laptop.
>
> When to use cloud over CLI?
>
> - **Anywhere I'm not at my laptop.** Phone. Train. Conference.
> - **Long-running tasks I don't want eating my battery.** Migrations. Test-suite generation. Doc rewrites.
> - **Tasks for non-engineers.** A PM can file a small fix as a Codex cloud task.
> - **Cloud-handoff for hard tasks.** Start in CLI, push the branch, kick off a cloud task that picks up where you left off.
>
> When to stay local?
>
> - **Anything that needs your local secrets** — `.env` files, SSH keys, local databases.
> - **Tight feedback loops** — when you want to chat with Codex while it works.
> - **Anything you wouldn't trust to a draft PR.**"

**Demo:** Open chatgpt.com/codex live. Pick the workshop sample repo. Type a real task: `add a /healthz endpoint that returns {status, version}. include a unit test.` Hit go. Walk through the UI. Show the live VM logs as it works.

If time short: skip live demo, scroll the tab and narrate.

**Audience moment:** "Quick poll — would your team trust a Codex cloud draft PR more or less than a Codex local commit? Show of hands for 'more,' 'less,' 'same.'" Discuss for 30 seconds.

**Anticipated Q&A:**

- *"Does the cloud sandbox have my secrets?"* — No, not by default. You can configure secret references in your Codex cloud settings (similar to GitHub Actions secrets) so the VM can reach test databases or staging APIs without you uploading secrets per task.
- *"Can the cloud agent run tests against my staging environment?"* — Yes if you wire the secrets. But for most teams, cloud tasks should be self-contained — generate code that runs against fixtures, not external systems.

**Pitfall:** Treating the cloud as a magic 'ChatGPT for code.' It's an agent in an ephemeral VM. Same agent, same loop. The freshness of the VM means it has nothing of your local setup — pip caches, npm caches, your custom tools. Tasks that depend on those will fail.

**Transition:** "Cloud is async. Desktop is multi-agent. Tab 15."

---

## 15 · Codex desktop app (4 min)

**Why this tab matters:** The April 2026 v2 desktop app update is the most ambitious thing OpenAI has shipped on Codex this year. Computer-use, in-app browser, 90+ plugins, multi-agent up to 5 concurrent, PR review, remote SSH devboxes. Worth knowing what's in it even if you stay CLI-first.

**What to say:**

> "The Codex desktop app is on macOS and Windows. The April 2026 v2 update is what makes it interesting.
>
> Five new things in v2:
>
> **Computer-use** — the agent can drive your screen. Click buttons, fill forms, navigate UIs. Useful for tasks that span code and another app — a Figma frame, a Salesforce admin panel, a Tableau dashboard.
>
> **In-app browser** — Chromium embedded. Codex can navigate, screenshot, and act inside it. Great for E2E debugging.
>
> **90+ plugins** — bundled connectors. GitHub, Linear, Jira, Figma, Playwright, Postgres, Sentry, Datadog, Stripe, Notion, Slack, Drive, Atlassian, HubSpot, Salesforce, more. Install with one click.
>
> **Multi-agent** — up to 5 concurrent agents in one app session. You can start three subagents in parallel and the app shows them as separate tabs.
>
> **Remote SSH devboxes** — Codex spins up a remote VM you can attach to. Long-running tasks live there; your laptop is free.
>
> **PR review built in** — drop a PR URL, Codex reads the diff and posts comments.
>
> Who should install? Engineers who do *agent-driven multi-app workflows* — frontend devs working with Figma, ops folks who live in admin panels, anyone who wants the SSH-devbox model. CLI-first engineers can skip the desktop app entirely without missing core capability."

**Demo:** Open the desktop app. Show the plugins gallery. Show the multi-agent view (start two simple tasks in parallel; they each get a tab). If time allows, show computer-use clicking through a website.

**Audience moment:** "What's a workflow you'd want computer-use for? — taking a screenshot in Figma and asking Codex to translate it, navigating an admin panel, scraping a non-API web service?" Take one example, design it out loud.

**Anticipated Q&A:**

- *"Is computer-use safe?"* — It runs in a sandbox window with explicit permission. Codex can only see and click in the windows you've granted. Treat it like granting screen-recording permission — only do it for trusted apps.
- *"Can I script the desktop app?"* — Indirectly, via the Agents SDK. The desktop app is for humans; SDK is for automation.

**Pitfall:** Installing the desktop app and abandoning the CLI. The CLI is faster for code-only tasks. Desktop is for *cross-app* tasks. Pick the right surface.

**Transition:** "We've covered surfaces. Now the most important file in your repo: AGENTS.md. Tab 16."

---

## 16 · AGENTS.md (6 min — go deep)

**Why this tab matters:** AGENTS.md is the README for your agents. It's the single highest-leverage file in your repo for shaping Codex behavior. It's also the most underused. Engineers who write a 30-line AGENTS.md beat engineers who don't, every time.

**What to say:**

> "AGENTS.md is the team contract. Codex reads it before doing any work. It's analogous to Claude Code's CLAUDE.md — same idea, same format, same purpose.
>
> Three locations matter.
>
> **`~/.codex/AGENTS.md`** — global. Everything you want Codex to know about *you*, regardless of repo. Your shell preferences, your test framework defaults, your communication style. Keep it short — under 30 lines.
>
> **`<repo>/AGENTS.md`** — repo-level. Project facts and conventions. The dev loop. The naming conventions. The 'do not modify generated files' rules. The 'tests live in tests/, not __tests__/' rules. Keep it under 50 lines.
>
> **`<repo>/<subdir>/AGENTS.override.md`** — directory-scoped overrides. Use sparingly. Useful when a subdirectory has different rules — say, a generated SDK directory where you want Codex to never edit, or a legacy module with conventions different from the rest.
>
> The walk order: Codex reads `<subdir>/AGENTS.override.md` first, then `<repo>/AGENTS.override.md`, then `<repo>/AGENTS.md`, then `~/.codex/AGENTS.md`. More-specific overrides more-general. Same as CSS specificity.
>
> What to put in. The rules are simple.
>
> 1. **What this repo is.** One sentence. Who uses it, why.
> 2. **Dev loop.** Concrete commands. `make install`, `make test`, `make dev`. No prose.
> 3. **Conventions worth enforcing.** Three to five. Logging, error handling, naming, file organization.
> 4. **Pointers to deeper docs.** Don't paste them inline.
> 5. **Don'ts.** What Codex should never touch. `migrations/`, `src/generated/`, `vendor/`.
>
> Bad AGENTS.md: 200 lines of architecture diagrams in markdown. Good AGENTS.md: 40 lines of 'this is the dev loop, here's the test command, here are the gotchas.'
>
> If your AGENTS.md is missing, Codex falls back to `project_doc_fallback_filenames` in config — typically `CLAUDE.md`, `.cursorrules`, `.windsurfrules`. Useful when teams are multi-tool."

**Demo — write a real AGENTS.md live:**
```bash
cat > AGENTS.md <<'EOF'
# sample-billing-service

This is the billing microservice. It handles invoicing, charging, and refunds for our SaaS product.

## Dev loop

```bash
make install    # bun install
make test       # vitest run
make dev        # bun run dev (port 8787)
make typecheck  # tsc --noEmit
```

## Conventions

- TypeScript strict; no `any` without a comment.
- Errors: throw `BillingError` (see `src/errors.ts`). Don't swallow.
- Logging: `logger.info({ event, ...fields })`. No `console.log` in shipped code.
- Database: every query through `src/db/`. No inline SQL in handlers.
- HTTP: handlers in `src/handlers/`. Responses via `respond.ok` / `respond.err`.

## Where to look

- Architecture: `docs/architecture.md`
- API spec: `docs/api.md` (OpenAPI; source of truth)
- ADRs: `docs/adr/`

## Don't

- Modify `src/generated/*` by hand. Regenerate via `make codegen`.
- Touch `migrations/` outside of a migration PR.
- Commit anything in `.env*`. They are gitignored for a reason.
EOF
```

Then in `codex`:
```
> read AGENTS.md, then add a /healthz endpoint that returns {status, version}.
```

Watch Codex respect the conventions — it'll put the handler in `src/handlers/`, use `respond.ok`, throw `BillingError` on failure. Without AGENTS.md it would have made up its own conventions.

**Audience moment:** "Write the first three lines of an AGENTS.md for the repo you opened today. 30 seconds. Whisper it to your neighbor." Take one volunteer and read theirs.

**Anticipated Q&A:**

- *"How long should AGENTS.md be?"* — Under 50 lines for repo-level. Under 30 for global. Long AGENTS.md slows every session and crowds out actual task context. If you have more to say, link to deeper docs from AGENTS.md and let Codex follow links on demand.
- *"Does Codex auto-update AGENTS.md?"* — No, by design. AGENTS.md is human-authored. Codex *can* propose changes if you ask ("update AGENTS.md to reflect the new convention"), but it never edits it without you asking.

**Pitfall:** Writing AGENTS.md once and forgetting to update it as conventions evolve. AGENTS.md should be reviewed every quarter, like a security checklist. Stale AGENTS.md is worse than none — it actively misleads.

**Transition:** "AGENTS.md governs *one* agent. What if you want five agents working in parallel? Tab 17."

---

## 17 · Subagents (5 min)

**Why this tab matters:** Subagents are how you keep your main context clean while doing heavy parallel work. Codex GA'd subagent orchestration in December 2025; the pattern is research-then-synthesize. Once you internalize it, you'll dispatch them weekly.

**What to say:**

> "A subagent is an isolated Codex with its own context window, dispatched by your main session. It does heavy lifting and reports back a summary. Your main context never sees the noise.
>
> Codex subagents are more configurable than most. Each subagent has its own *profile* — its own model, sandbox, approval policy, MCPs, and instructions. You can build a fleet:
>
> - **researcher** — read-only, web-enabled, summarizes
> - **implementer** — workspace-write, on-request, does the work
> - **reviewer** — read-only, runs against a diff, writes a report
> - **debugger** — workspace-write, on-failure approval, reproduces and fixes
> - **security-audit** — read-only, runs trufflehog and rg, writes a report, never edits
> - **migrator** — workspace-write, on-request, writes forward + down migrations, dry-runs first
> - **doc-writer** — workspace-write, writable_roots restricted to docs/, refreshes documentation
>
> Three rules for when to dispatch.
>
> **Rule one — heavy reads.** If a task requires reading more than 30 files, dispatch. One main session reading 200 files is context overflow. Three subagents reading ~70 files each is three crisp summaries.
>
> **Rule two — parallel directions.** When you need to investigate three things at once and synthesize, dispatch three subagents. They run in parallel. You wait for the slowest one.
>
> **Rule three — independence.** Subagents work best when they don't need feedback mid-flight. If the work needs you to react to interim findings, do it in the main session.
>
> Where they're defined: `~/.codex/config.toml` under `[agents.<name>]` blocks, or per-repo in `<repo>/.codex/config.toml`. Each block sets the profile. We'll see one in the demo."

**Demo:**

Show the config block:
```toml
# ~/.codex/config.toml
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
```

Then in `codex`:
```
> dispatch three subagents in parallel:
  1. researcher: summarize the data model in src/billing/ in 200 words
  2. researcher: list coverage gaps in tests/billing/ as bullets
  3. reviewer: review the current staged diff against AGENTS.md
  Then synthesize into a one-page assessment.
```

Narrate as they run: "Three Codices reading files right now. None polluting my main context. When they finish, I'll get three bullet summaries plus a synthesis."

**Audience moment:** "Name a task on your team this week that fits the dispatch pattern." Take one example, design the dispatch out loud.

**Anticipated Q&A:**

- *"Do subagents share my MCPs?"* — Only the ones their profile lists in `mcp_servers`. By default, subagents don't inherit the main agent's full MCP set — that's a feature, not a bug. Your security-audit subagent shouldn't have write access to GitHub.
- *"Can subagents dispatch sub-subagents?"* — Yes, but resist. Two levels deep is a debugging nightmare and the token math gets ugly fast.

**Pitfall:** Junior pattern: dispatch a subagent for a task that's 5 files deep. The dispatch overhead exceeds the savings. Dispatch when the cost of context pollution is real, not for every task.

**Transition:** "Subagents are reusable agents. Custom prompts are reusable *prompts*. Tab 18."

---

## 18 · Custom prompts (4 min)

**Why this tab matters:** Custom prompts are Codex's slash-command equivalent. Drop a markdown file in `.codex/prompts/`, and it becomes `/<filename>`. The single highest-leverage thing a team lead can do this week.

**What to say:**

> "Drop a markdown file in `.codex/prompts/<name>.md` and it becomes a slash command `/<name>` inside `codex`.
>
> Project-local prompts live at `<repo>/.codex/prompts/`. Global prompts live at `~/.codex/prompts/`.
>
> What goes in the markdown? Just instructions in plain English. Frontmatter is optional. Variables — like `$ARGUMENTS` for what the user typed after the slash — are supported.
>
> The single highest-leverage thing a team lead can do this week: write three custom prompts and commit them to the repo. Suddenly every engineer on the team has the same `/onboard`, the same `/review-pr`, the same `/runbook`. That's not a feature — that's culture, encoded.
>
> Three prompts I write into every repo I work on:
>
> - `/onboard` — explain this repo to a new engineer
> - `/review-pr` — apply our PR review rubric
> - `/runbook` — generate an incident runbook for a service
>
> All under 30 lines. All committed to `.codex/prompts/`. New engineer joins → `git pull` → instantly has the team's prompts."

**Demo — write a custom prompt live:**
```bash
mkdir -p .codex/prompts

cat > .codex/prompts/onboard.md <<'EOF'
You are onboarding a new engineer to this repo.

1. Read AGENTS.md and confirm you understand the dev loop.
2. List every external service this repo talks to (databases, APIs, queues).
3. Identify the three files a new engineer should read first, in order.
4. Summarize the testing strategy in under 50 words.
5. Flag any onboarding pain points you spot in the code.

Keep total output under 400 words.
EOF
```

Then in `codex`:
```
> /onboard
```

Watch it produce a tailored onboarding doc. "We did not pre-write that doc. Codex assembled it from AGENTS.md, the actual code, and the conventions it found."

**Audience moment:** "Name one task you do at least twice a week that's the same shape every time. Shout it out." Take 2-3, write a custom prompt for one of them on the screen.

**Anticipated Q&A:**

- *"Can custom prompts take arguments?"* — Yes. Use `$ARGUMENTS` in the markdown. Invoke with `/myprompt some text`. The string after the slash gets injected.
- *"Can prompts call MCPs or chain to other prompts?"* — Indirectly. The prompt is just instructions; if it tells the agent to use the `github` MCP, the agent will. There's no first-class chaining syntax — you just write longer instructions.

**Pitfall:** People write 200-line prompts. Don't. If it's longer than 30 lines, it's an instruction set, not a prompt. Break it up. Or move it into AGENTS.md as a 'when asked X, do Y' rule.

**Transition:** "Prompts are instructions. MCP is how Codex actually reaches the world. Tab 19."

---

## 19 · MCP — Model Context Protocol (6 min — go deep)

**Why this tab matters:** MCP is how Codex talks to anything outside its sandbox. The most-leveraged tab after AGENTS.md. Every system in your stack — Linear, Jira, Notion, your internal API, your database, your monitoring — can become a tool Codex calls.

**What to say:**

> "MCP — Model Context Protocol — is an open standard for how language models talk to external systems. A server exposes tools. The agent calls those tools like any other tool. Same loop. Same sandbox. Same approval flow.
>
> Codex consumes MCP servers natively. You configure them in `~/.codex/config.toml` under `[mcp_servers.<name>]` blocks. Once registered, the agent sees the server's tools as first-class.
>
> Why this is huge: every system in your company that you've ever wanted Codex to know about — Linear tickets, Jira issues, Notion pages, your internal API, your test database, your error tracker, your monitoring stack — can become a tool for Codex. You don't fine-tune. You don't pre-train. You just plug in an MCP server.
>
> Eight MCPs every team should consider on day one.
>
> **GitHub** — issues, PRs, code search, actions, releases. OpenAI-recommended. The single most useful MCP.
>
> **Postgres** — safe read-only queries against a dev database. Schema inspection. Don't enable on prod.
>
> **Playwright** — browser automation. End-to-end test debugging. 'Click through the checkout flow and tell me where it breaks.'
>
> **Linear** — list, create, comment, move issues. Engineers who triage tickets daily.
>
> **Sentry** — query errors, assign, resolve. SREs and on-call.
>
> **Notion** — read/write pages. Spec authors.
>
> **Figma** — fetch frames as JSON. Design-to-code.
>
> **Atlassian** — Jira plus Confluence in one bundle. Enterprise standard.
>
> Pick one or two that match your work. Install. Live with them for a week. Don't install all eight at once."

**Demo — install one live:**
```bash
# Add to ~/.codex/config.toml
[mcp_servers.github]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-github"]
env = { GITHUB_PERSONAL_ACCESS_TOKEN = "$GITHUB_TOKEN" }
```

Then in codex:
```
> /mcp
github · 12 tools: list_issues, create_issue, list_prs, ...

> list my 5 most stale open PRs in this org

> add a comment to PR #1234 saying I'll review it tomorrow
```

> "That just hit GitHub's API on my behalf, with my OAuth token. The agent loop is the same — Codex saw `github_list_prs` as an available tool, called it, got results, formed an answer. We didn't write any glue."

**Audience moment:** "Name one tool in your stack — internal or external — that you wish Codex could see. Shout it out." Take 2-3, group them by 'has an MCP today' vs 'someone needs to write one.'

**Anticipated Q&A:**

- *"Are MCPs safe?"* — They run in your shell, with your credentials. Treat them like SSH keys. Audit before installing. Production setups should pin versions and review server source. The Codex sandbox does not protect you from a malicious MCP.
- *"Can I write an MCP server for our internal API?"* — Yes. The MCP spec is small — JSON-RPC over stdio. Half a day for a working prototype. Worth it for any system queried 10+ times a week.

**Pitfall:** MCP sprawl. A new user installs 10 MCPs, two are used, all loaded on every session boot. Codex spins up slower because each MCP gets a handshake. Audit and prune quarterly.

**Transition:** "MCPs give Codex *tools*. Skills give Codex *habits*. Tab 20."

---

## 20 · Skills (4 min)

**Why this tab matters:** Skills are reusable agent capabilities — composable behaviors that Codex auto-invokes when the situation matches. Codex Skills landed as an experimental feature in early 2026 and are catching on. The difference between a recipe Codex follows when asked vs. a habit Codex picks up automatically.

**What to say:**

> "A skill is a folder with metadata that describes when to invoke it and instructions for the agent on how to do the work. It's similar to a custom prompt, but with two key differences.
>
> One — skills auto-invoke when their description matches a situation. You don't have to call them by name. Codex sees a bug-investigation prompt, sees the `debugging` skill's description matches, picks it up automatically.
>
> Two — skills can carry assets. Code samples, templates, scripts. The skill's folder is part of the context Codex pulls in.
>
> Skills currently live behind `/experimental` — you toggle them on per session, or set the experimental.skills flag in `~/.codex/config.toml`.
>
> The skill folder layout:
>
> ```
> ~/.codex/skills/debugging/
> ├── SKILL.md            ← name + description + instructions
> ├── templates/          ← optional: code templates the skill writes
> └── scripts/            ← optional: helper scripts
> ```
>
> The most useful skills are workflow skills: debugging (root-cause-first), tdd (test-first), brainstorming (open-ended-to-structured), code-review (apply rubric).
>
> Skills shape how Codex *thinks about* a task — not just what it does."

**Demo — write a skill live:**
```bash
mkdir -p ~/.codex/skills/debugging
cat > ~/.codex/skills/debugging/SKILL.md <<'EOF'
---
name: debugging
description: Use when investigating a bug — root cause first, fix second
---

When the user reports a bug, follow this protocol:

1. Reproduce the bug deterministically. If you can't reproduce, ask for a minimal repro before changing any code.
2. Form a hypothesis BEFORE changing code. Articulate it explicitly.
3. Add a failing test that captures the bug. Run it; confirm red.
4. Fix until the test passes.
5. Add at least one regression guard.
6. Summarize the root cause in 2 sentences for the commit message.

Resist:
- The urge to "try a fix and see."
- Skipping reproduction because the bug "looks obvious."
- Adding the fix without a regression test.
EOF
```

Toggle skills on:
```
$ codex
> /experimental skills on
⟶ skills enabled

> there's a bug in our checkout flow — orders sometimes get charged twice
```

Watch Codex pick up the debugging skill — see it ask for repro steps before suggesting code.

**Audience moment:** "Tell me one bug your team has fixed twice. The shape of the recurrence problem is exactly what a regression-guard skill catches."

**Anticipated Q&A:**

- *"How does Codex decide which skill to invoke?"* — Matches the description against the user prompt. Be specific in descriptions.
- *"Can multiple skills compose?"* — Yes. Multiple skills can invoke per turn if their descriptions match.

**Pitfall:** Vague descriptions like "use for hard problems." Be specific. "Use when investigating a bug" is matchable. "Use when needed" is not.

**Transition:** "Skills shape one agent's habits. The Agents SDK shapes whole pipelines. Tab 21."

---

## 21 · Agents SDK (3 min)

**Why this tab matters:** When `codex` itself isn't the right shape — you want a long-running automation, a multi-model pipeline, a custom UI — the Agents SDK lets you compose agents from primitives. Codex CLI is one client of the SDK; you can build others.

**What to say:**

> "The OpenAI Agents SDK is a Python and JS library that lets you build agents from primitives — model, instructions, tools, handoffs. It's how OpenAI itself built Codex CLI.
>
> Why this matters for you. The SDK is the escape hatch when:
>
> - You want a *non-CLI* agent. A web app, a Slack bot, a webhook.
> - You want *bring-your-own-model*. The SDK lets you mix GPT-5.5 with Claude Sonnet or local Llama via OpenRouter.
> - You want *programmatic handoffs*. Agent A finishes, hands off to Agent B with structured state.
> - You want *custom tools beyond MCP*. Tools that live in your codebase, not as a separate process.
>
> Install:
>
> ```bash
> pip install openai-agents
> # or
> npm i @openai/agents
> ```
>
> The minimum viable agent is six lines:
>
> ```python
> from openai_agents import Agent, Runner
>
> agent = Agent(
>   name='triager',
>   instructions='Read the issue. Tag urgency: P0/P1/P2/P3. Return JSON.',
>   model='gpt-5.5',
> )
>
> result = Runner.run_sync(agent, "Production is on fire — login broken for 80% of users.")
> print(result.final_output)
> ```
>
> Six lines. Real agent. Plug it into a webhook and you have an issue triager.
>
> When *not* to reach for the SDK: most tasks. Codex CLI covers 80% of needs. The SDK is for the 20% that needs to live as code, not as a terminal session."

**Demo:** If time, run the six-line example live. Otherwise, scroll through the SDK tab.

**Audience moment:** Skip if running short.

**Anticipated Q&A:**

- *"Is the SDK production-ready?"* — Yes, but it's young. Pin versions. Watch the changelog. Don't put it on the critical path of customer-facing flows without retries and observability.
- *"Can I use Codex models from a non-OpenAI agent runtime (LangChain, etc.)?"* — Yes via the OpenAI API endpoints. The Agents SDK is a convenience; the underlying API is open.

**Pitfall:** Reaching for the SDK before exhausting CLI. Most "I need an agent" tasks become "I need a `codex exec` in a cron." Try CLI first.

**Transition:** "SDK is the deepest layer. Plugins are the broadest. Tab 22."

---

## 22 · Plugins (3 min)

**Why this tab matters:** Plugins bundle MCPs, skills, agents, and assets into one installable package. They're the npm of Codex. The plugin marketplace shipped in January 2026 and now has 90+ entries.

**What to say:**

> "A Codex plugin is a bundle: one or more MCP servers, optional skills, optional subagent profiles, optional custom prompts. You install with one command and the bundle wires itself in.
>
> Plugins are how communities ship workflows. The plugin you install today might add 5 MCP tools, 2 skills, 1 subagent profile, 3 custom prompts. Powerful — but also a footprint. Every plugin is more state Codex has to load on session start.
>
> Browse the marketplace:
>
> ```bash
> codex plugin marketplace add openai/marketplace
> codex plugin search <keyword>
> codex plugin install <name>
> codex plugin info <name>
> ```
>
> Worth knowing on day one: GitHub, Linear, Jira, Figma, Playwright, Postgres, Sentry, Datadog, Stripe, Notion, Slack, Drive, Atlassian, HubSpot, Salesforce — all have first-party or vendor-maintained plugins.
>
> The rule I follow: pick *one* plugin to try this week. Live with it. If it earns its keep, keep it. If it doesn't, uninstall. Don't install five at once."

**Demo:**
```bash
$ codex plugin marketplace add github:openai/codex-marketplace
$ codex plugin search github
$ codex plugin install github
⟶ installed: github (5 MCP tools, 1 skill, 2 prompts)
$ codex plugin info github
```

**Audience moment:** Skip.

**Anticipated Q&A:**

- *"Are plugins safe?"* — They run with your permissions and your credentials. Read the manifest before you install. Pin versions in production. Don't install plugins from random GitHub repos without reviewing.
- *"Can I write my own plugin?"* — Yes. A plugin is mostly a folder with a manifest plus the bundled MCP servers / skills / prompts. Half a day for a prototype. Worth it for any internal workflow you'd onboard a new engineer to.

**Pitfall:** Plugin sprawl. A new user installs 10 plugins, each adds an MCP, suddenly session start is 8 seconds. Audit quarterly.

**Transition:** "One plugin worth its own tab: GitHub. Tab 23."

---

## 23 · GitHub integration (4 min)

**Why this tab matters:** GitHub is where most engineering teams live. The Codex GitHub integration — `@openai-codex[bot]` on issues and PRs, plus the `codex review` CLI command — is the most-shipped feature for team workflows.

**What to say:**

> "Three GitHub touchpoints to know.
>
> **The bot — `@openai-codex[bot]`** — install the GitHub App, then mention `@openai-codex` on an issue or PR comment. Codex spins up a cloud session, opens a draft PR (or commits to the existing branch), links back to the cloud transcript.
>
> Use cases: 'fix this typo,' 'add a test for this case,' 'address review comment 3.' Async, low-cost, no laptop needed.
>
> **`codex review <branch>`** — local CLI command that acts as a reviewer. Reads the diff against `main`, applies your AGENTS.md conventions, prints comments. Pipe to `gh pr comment` to post them.
>
> **The MCP — `github` server** — the rich one. Lets Codex programmatically read issues, search code, create PRs, comment, request reviews, query actions, manage releases. Best in interactive sessions.
>
> A pattern I use weekly: kick off a small fix as `@openai-codex` from my phone on the train. By the time I'm at my desk, there's a draft PR. I `gh pr checkout`, run `codex review`, address comments, merge.
>
> A pattern teams use: nightly `codex exec --full-auto` cron jobs that triage stale issues and tag them for review. The token cost is trivial; the time saved is real."

**Demo:**
```bash
# 1. Local PR review
git checkout feature/billing-v2
codex review main
# prints structured comments

# 2. Cloud bot trigger (simulated)
gh issue comment 1234 -b "@openai-codex add a unit test that exercises the refund-after-charge race"
# Codex picks it up, opens a draft PR

# 3. MCP-driven PR loop
codex
> use the github MCP. find my 5 oldest open PRs. for each, summarize the diff in one line.
```

**Audience moment:** "Who has the GitHub App installed on their org? — show of hands. Anyone already using the bot? — usually a small fraction."

**Anticipated Q&A:**

- *"What permissions does the bot need?"* — Repo read/write on the repos you opt in. It cannot push to protected branches without going through PR review.
- *"Does the bot consume my Codex token pool?"* — Yes. Bot tasks are cloud sessions on your account.

**Pitfall:** Engineers expect the bot to handle complex tasks. It's best at small, well-scoped fixes — typos, single-test additions, comment addressing. For complex work, drop into CLI.

**Transition:** "We've covered every primitive. Let's see the cadence — what shipped recently. Tab 24."

---

## 24 · What's new (3 min)

**Why this tab matters:** Codex ships fast. Reading the timeline anchors people in the now. The features they decided weren't ready three months ago are probably good now.

**What to say:**

> "Scroll the timeline. The big April 2026 hits:
>
> - **GPT-5.5 default + 400K context** — new frontier model, bigger window, better tool use.
> - **GPT-5.2-Codex** — SOTA on SWE-Bench Pro and Terminal-Bench 2.0. Dedicated coding model.
> - **ChatGPT Images 2** — higher-quality image gen, available in Codex for mockups and diagrams.
> - **Desktop app v2** — computer-use, in-app browser, 90+ plugins, multi-agent (5 concurrent), PR review, remote SSH devboxes.
> - **Token-based billing** — pricing aligned to API token usage instead of per-message. Affects Plus, Pro, Business, Enterprise plans.
> - **ChatGPT Pro $100 tier** — slots between Plus and Pro $200, 5× Plus Codex usage (10× through May 31 promo).
>
> Earlier in 2026:
>
> - **GPT-5.4** experimental 1M-context model in March.
> - **Multi-agent coexistence** in VS Code in February — Codex, Claude Code, Copilot all running concurrently.
> - **JetBrains plugin** in January.
> - **Plugin marketplace** in January.
>
> Late 2025:
>
> - **Subagent orchestration GA** in December.
> - **AGENTS.override.md** for directory-scoped overrides in November.
> - **Agents SDK** with Codex as a model in October.
>
> Pick one this week. Try it. Don't try all of them."

**Demo:** Quick scroll of the timeline.

**Audience moment:** "Which one is most relevant to your role? Skim the timeline; flag one to try this week."

**Anticipated Q&A:**

- *"What's the next big drop?"* — OpenAI doesn't pre-announce. Watch developers.openai.com/codex/changelog and Greg Brockman's X account.

**Pitfall:** Trying every shiny new feature and never developing intuition for any of them. Pick one. Live with it for a week.

**Transition:** "By role — what each persona gets out of Codex. Tab 25."

---

## 25 · By role (3 min)

**Why this tab matters:** Concretely shows what each role gets. Helps people see themselves in the workflow.

**What to say:**

> "Eight roles on screen. Same tool, different patterns.
>
> **Frontend engineer** — Codex IDE in VS Code or Cursor, `@file` references in prompts, AGENTS.md for style, Figma plugin for design-to-code, a visual-review subagent. Power move: turn a Figma frame into an accessible component plus tests in a single prompt.
>
> **Backend engineer** — Codex CLI for long refactors, Postgres MCP for safe queries, `codex exec` in CI, GitHub plugin for PR loops. Power move: issue → PR → merged in one terminal session.
>
> **DevOps / SRE** — CLI with workspace-write, Datadog MCP for triage, `codex review` on risky PRs, computer-use for console workflows. Power move: failing run → explained, patched, redeployed in one thread.
>
> **Security engineer** — security-audit subagent, read-only sandbox by default, danger-full-access only in VMs, Codex as a reviewer on every PR. Power move: threat-model PRs at merge time, not in a weekly meeting.
>
> **Data / ML** — GPT-5.4 for large notebooks, a notebook subagent, Hugging Face / Drive plugin, computer-use for Jupyter UIs. Power move: parquet snapshot → dashboard in one afternoon.
>
> **Engineering manager** — `codex review` on each PR, AGENTS.md governance, cloud agent mobile review, weekly /review runs. Power move: cross-squad PR quality without a Friday review meeting.
>
> **Product manager** — Codex cloud on a repo, Notion / Linear plugins, plan mode for RFCs, a competitive-scan subagent. Power move: PRDs that compile against the actual code.
>
> **Platform / infra** — private MCP endpoints, enterprise custom connectors, `codex exec` scripts in CI, AGENTS.override.md per service. Power move: internal-tooling agents consistent across 30 repos."

**Demo:** Show one item from each role. The frontend → Figma one is fun if you have a Figma URL handy.

**Audience moment:** "Which role are you?" — show of hands.

**Anticipated Q&A:**

- *"My team is engineering and SRE — same person."* — Pick the patterns from each list that match the work, not the title.

**Pitfall:** Adopting all 8 patterns at once. Pick three.

**Transition:** "One real story makes this stick. Tab 26."

---

## 26 · Case study (2 min)

**Why this tab matters:** Concrete > abstract. A pointed governance story makes the principles operational.

**What to say:**

> "Three rollout moves I've seen work in 2026 teams.
>
> One — **shared `~/.codex/AGENTS.md` distributed via dotfiles or a `chezmoi`-managed repo.** Every engineer on the team starts every Codex session with the same global rules. Half a day of work the first time. Saves a week of inconsistent behavior in the first quarter.
>
> Two — **`<repo>/AGENTS.md` per service.** Committed. Reviewed in the same PR that adds the service. Treated like the README — a living doc.
>
> Three — **a `code-reviewer` subagent profile committed to `<repo>/.codex/config.toml`.** Every engineer runs `codex --profile reviewer` against their PR before opening it. Catches half the things human reviewers would catch, in the first 30 seconds.
>
> Three small wins, in that order, in your first month. That's the rollout playbook."

**Demo:** None — narrative tab.

**Audience moment:** "Which of those three would your team push back on?" Quick discussion.

**Anticipated Q&A:** None expected.

**Pitfall:** None.

**Transition:** "Resources to keep going. Tab 27."

---

## 27 · Resources + close (2 min)

**Why this tab matters:** Bookmark links. They walk out with a path forward.

**What to say:**

> "On the resources tab: official Codex docs at developers.openai.com/codex, this site (which you can come back to), the GitHub repo (which is where this site is hosted), the AGENTS.md spec at agents.md, the OpenAI Agents SDK docs, and a curated list of community creators worth following — Greg Brockman, Sam Altman, Andrej Karpathy, Logan Kilpatrick, Simon Willison, Theo, Swyx, Olivier Godement.
>
> Final line — and this is the only thing I want you to remember from this session:
>
> *You now have a teammate who can touch your keyboard. The work between today and being productive is — 30 lines in AGENTS.md, one custom prompt, one MCP installed, one subagent profile defined. Do that this week.*
>
> Thank you. Questions?"

**Demo:** None.

**Audience moment:** None.

**Anticipated Q&A:** All of Q&A below.

---

## Q&A (8-10 min)

Pre-prepared answers for the 10 most likely questions:

**1. "Is my code sent to OpenAI?"**
Prompts and the files Codex reads are sent to the model API. Enterprise plans use zero-data-retention endpoints; nothing is trained on. Add `.env*` to a `.codexignore` to block files. Business and Enterprise tenants can opt out of training entirely.

**2. "How does it compare to Claude Code, Copilot, and Cursor?"**
Different categories. Copilot is autocomplete. Cursor is autocomplete + chat in IDE. Codex and Claude Code are *agents* that run commands and own the loop. Codex is OpenAI's; Claude Code is Anthropic's. Many teams run multiple — Codex CLI for autonomous work, Cursor or Copilot for inline completion. They coexist; VS Code as of February 2026 supports running both Codex and Claude Code as concurrent agentic extensions.

**3. "Can it run offline?"**
No. The model lives in OpenAI's cloud. The Agents SDK lets you swap in local models (Llama via OpenRouter, etc.) but the Codex CLI itself targets OpenAI APIs.

**4. "Does it edit my git history?"**
Only when you let it. Every `git` call goes through the same approval flow as any other tool. Default is propose, you approve. The `--full-auto` shortcut implies on-request approval, which still asks before destructive operations like `git push --force`.

**5. "How do I roll this out across a team?"**
Three steps. (1) Shared `~/.codex/AGENTS.md` via dotfiles. (2) `<repo>/AGENTS.md` committed for every service. (3) Shared `code-reviewer` subagent profile in `.codex/config.toml`. See tab 26.

**6. "What about secrets — API keys, .env files?"**
Add `.env*`, `secrets/`, and similar to `.codexignore` (or `.gitignore`, which Codex also respects). For shell commands, the sandbox blocks reads outside writable_roots. For prompts, you can use a custom prompt that strips secrets before forwarding.

**7. "Can I use it in a regulated environment (HIPAA / SOC 2 / GDPR)?"**
OpenAI offers BAA for HIPAA on Enterprise. SOC 2 in place. GDPR-compliant data residency available. Enterprise tier uses zero-data-retention endpoints by default. Confirm with your compliance team and OpenAI sales.

**8. "What's the learning curve?"**
Hour 1 — install and confused. Hour 5 — productive. Hour 20 — write your first AGENTS.md. Hour 50 — you'll have three custom prompts, two MCPs, and a reviewer subagent. Most engineers I've onboarded productively use Codex by week 2.

**9. "How does it handle very large repos?"**
It reads on demand via filesystem and ripgrep tools — never loads the whole repo. AGENTS.md should point at the entry-point files. For monorepos, AGENTS.override.md per package keeps each subtree's conventions clean.

**10. "What if it makes a destructive change?"**
The sandbox blocks writes outside writable_roots. The approval policy pauses before risky operations (`rm`, `git push --force`, `DROP TABLE`-style commands). Git is your friend — `git reset --hard HEAD@{1}` rewinds. The combination of these three has caught every "oh no" moment I've seen.

---

## Post-session

Send to attendees:

- Live tutorial URL (https://shashank2577.github.io/awesome-codex-walkthrough/)
- HANDOUT.md
- COMMANDS_CHEATSHEET.md
- A 1-week follow-up email with: "Did you write AGENTS.md? Did you write a custom prompt? Did you install one MCP?"

The follow-up is what converts attendance into adoption. Without it, retention drops 70%.

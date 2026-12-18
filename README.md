# 10000x Engineer

[![version](https://img.shields.io/badge/dynamic/json?style=flat-square&label=version&query=%24.version&url=https%3A%2F%2Fraw.githubusercontent.com%2FJsnnmsc%2F10000x-engineer%2Fmain%2F.claude-plugin%2Fplugin.json)](./.claude-plugin/plugin.json)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Jsnnmsc/10000x-engineer/main/.github/traffic/clones-dark.svg">
  <img alt="Total installs of this plugin over time" src="https://raw.githubusercontent.com/Jsnnmsc/10000x-engineer/main/.github/traffic/clones-light.svg">
</picture>

A collection of portable [Agent Skills](https://agentskills.io) for sizing up a software change before making it — focused, no-fluff, and in your language. It includes a [Claude Code](https://claude.ai/code) plugin adapter and works with Codex or other tools that discover skills from `.agents/skills/`.

## Installation

Two ways in, two philosophies. The **plugin** installs the whole set as a managed bundle that updates when I ship, so you subscribe rather than fork. **[skills.sh](https://github.com/vercel-labs/skills)** copies editable skill files into your machine or your project, so you can hack on them and make them your own. Pick one: installing both leaves you with every skill twice.

### 1. Get the skills

**Claude Code**

Run these commands inside Claude Code:

```
/plugin marketplace add Jsnnmsc/10000x-engineer
/plugin install 10000x-engineer@10000x-engineer
/reload-plugins
```

Skills are `/10000x-engineer:<skill>`, for example `/10000x-engineer:inside-out`. Subagents are `@10000x-engineer:<agent>`, for example `@10000x-engineer:scout`.

**Codex**

```bash
codex plugin marketplace add Jsnnmsc/10000x-engineer
codex plugin add 10000x-engineer@10000x-engineer
```

Codex reads the same `.claude-plugin/marketplace.json` as a legacy-compatible marketplace and loads `skills/` from the plugin root, so no Codex-specific manifest exists. Codex lists these namespaced by plugin — `10000x-engineer:inside-out`, `10000x-engineer:tldr`, and so on; run `/skills` or type `$` to pick one. After the repo updates, run `codex plugin marketplace upgrade` to refresh the snapshot.

**Any Agent Skills tool, or a global install**

```bash
npx skills@latest add Jsnnmsc/10000x-engineer
```

The installer detects which agents you have, lets you pick the skills you want, and writes them where each tool looks. Add `-g` to install into your user directory rather than the current project, or `--copy` to get real files instead of symlinks. `npx skills update` pulls my latest changes.

Codex, opencode, and Pi all read `~/.agents/skills/`. Skills installed this way are not namespaced, so Codex sees `$inside-out` rather than `$10000x-engineer:inside-out`. Claude Code does not read `~/.agents/skills/` — use the plugin install above instead.

### 2. You're ready to go.

Nothing to configure per repo — these skills read your code and answer.

> Only the skills are portable. The subagents in `agents/` use Claude Code's agent frontmatter (`model`, `tools`, `maxTurns`), which has no cross-tool equivalent.

## Skills

| Skill | Invoke | Use when |
|---|---|---|
| **one-line** | `/10000x-engineer:one-line JWT` | You want one sentence, straight, and nothing else |
| **tldr** | `/10000x-engineer:tldr JWT` | You need the point in 10 seconds — or a short brief on a problem |
| **inside-out** | `/10000x-engineer:inside-out` + paste requirement (`scope` / `map` to stop early) | You need to scope a change and work it in order — core first, edge next, outside last |
| **3w** | `/10000x-engineer:3w` + describe the tweak | You want where/what/why for a possible adjustment |
| **impact** | `/10000x-engineer:impact` + describe the change | You want to know what breaks or gets touched downstream |
| **tradeoff** | `/10000x-engineer:tradeoff X vs Y` | You're picking between two options and want the real cost of each |
| **decision** | `/10000x-engineer:decision` + describe the task | You want the open decision points before diving in |
| **catchup** | `/10000x-engineer:catchup` | You're returning to a task/repo and want to know what changed and what's next |
| **clear-view** | `/10000x-engineer:clear-view` | You've lost the thread mid-investigation and need the situation plus the decision |
| **vis** | `/10000x-engineer:vis` + the subject | You want to see it instead of read it — flow, tree, layers, timeline, table, bars, state machine |
| **first-principle** | `/10000x-engineer:first-principle` + the problem | You want the actual problem found — what's provably true, what's just inherited practice, and what any fix has to satisfy |

Five of these fire on their own when you phrase a request their way — **vis** ("draw it", "畫出來"), **catchup** ("catch me up", "where were we"), **clear-view** ("so where are we"), **tradeoff** ("X vs Y"), and **first-principle** ("本質是什麼", "why are we doing it this way"). The slash form still works for all of them. The other six stay slash-only on purpose — `tldr`, `one-line` and `inside-out` most of all, since they match phrases you use in ordinary conversation and you don't want a clipped format arriving uninvited.

## Examples

**`one-line`** — one sentence, then it stops:
```
/10000x-engineer:one-line JWT

**A signed token the client carries so the server can verify who they are without storing a session.**
```

**`tldr`** — the point plus the two facts that matter:
```
/10000x-engineer:tldr JWT

**JWT**
A signed token the client carries so the server can verify who they are without storing a session.

- Use it when: stateless auth across services
- Skip it when: you need instant server-side revocation
- **Bottom line:** use it, keep expiry at 15min
```

**`inside-out`** — ordered scope, then worked from the core outward:
```
/10000x-engineer:inside-out map 使用者可以用 email 連結重設密碼

**In scope** — in order
1. 核心：request reset → 寄出簽章連結，使用者能設新密碼
2. 連結 1 小時過期、單次使用
3. 新密碼生效後舊 session 全部撤銷

**Edge of scope**
- 舊密碼當新密碼要不要擋

**Out of scope** — not doing; walk it last only as an impact check
- SMS reset、admin 觸發重設、密碼強度政策

**Unknowns**
- 用現有 SES 還是新寄信服務

**Complexity:** S — 標準 auth flow，一個新欄位
```

Drop the mode word and it waits for you to confirm the map, then walks it one layer at a time — at most one sentence plus the 3-line cursor:
```
Now:    [L1.1] — gate: 使用者收到信、能成功設新密碼
Move:   request reset → 寄簽章連結
Parked: [L2] 舊密碼重複 · [L3] SMS / admin / 密碼政策
```

**`3w`** — where/what/why for a possible adjustment:
```
**Where**
`auth/session.ts`, token refresh middleware

**What**
Shorten access token expiry from 24h to 15min, add silent refresh

**Why**
Stolen tokens currently stay valid for a full day — shrinking the window limits exposure

**Bottom line:** do it, but ship silent refresh in the same deploy or every user gets logged out hourly
```

**`impact`** — what a change actually touches:
```
**Directly affected**
- `users` table — column type change (int → bigint)

**Downstream affected**
- Any service joining on `users.id` — must handle wider type
- Analytics pipeline reading raw `users` table dumps

**Who notices**
- On-call, during migration window — brief write lock
- Data team — schema change breaks existing dashboards until updated

**Bottom line:** tell the data team before you start, not after — their nightly load is the one thing that breaks silently
```

**`tradeoff`** — A vs B, no hedging:
```
**Postgres**
Gain: joins, transactions, and one query language for everything
Cost: scaling past one big box means sharding work you own forever

**DynamoDB**
Gain: horizontal scale with near-zero ops
Cost: every access pattern must be designed up front into the keys

**Pick:** Postgres — your data is relational and you're nowhere near the scale that justifies DynamoDB's design tax
```

**`decision`** — the open choices before you start:
```
**1. Where does the retry logic live?**
client vs middleware vs queue consumer → default: middleware, the one place all callers pass through

**2. How many retries, and spaced how?**
fixed count vs exponential backoff → default: exponential backoff capped at 3, failures are likely transient

**Bottom line:** decide #1 first — it determines whether #2 is even yours to make
```

**`catchup`** — resume a task without digging through git yourself:
```
**Since last time**
- `47d4b6c` Rework skill set: remove error/risk/why, add 3w, decision, impact, tradeoff
- Uncommitted: `skills/catchup/SKILL.md` (new, untracked)

**Current state**
Mid-change — new skill written, not yet committed or added to README

**Next step:** review the new SKILL.md, then commit
```

**`clear-view`** — the situation told plainly, then the decision:
```
The eval numbers we've been trusting were measuring the wrong thing. Those accuracy
reports look like 4972 cases, but only 34 of them ever reached the real classifier —
everything else short-circuited on a cache hit. So the "accuracy drop" isn't the model
getting worse, it's the cache hit rate going up and squeezing the scored sample down to
almost nothing. The regression we chased for two days doesn't exist, and the model itself
was never touched. What the real accuracy is with the cache off, we don't know yet.

**Rerun with the cache disabled before touching the model — full 4972, or a 500-case
sample first?**
```

**`vis`** — structure drawn in the terminal, nothing else:
```
/10000x-engineer:vis request 進到 API 之後發生什麼

**Request 進到 API 之後**

┌──────────┐
│  client  │
└────┬─────┘
     │ HTTPS
     ▼
┌──────────┐
│   edge   │
└────┬─────┘
     │
     ▼
┌──────────┐    ┌──────────┐
│   auth   │───▶│ session  │
└────┬─────┘    │ (redis)  │
     │ token ok └──────────┘
     ▼
┌──────────┐    ┌──────────┐
│ handler  │───▶│ postgres │
└──────────┘    └──────────┘
```

**`first-principle`** — the actual problem, derived instead of argued with:
```
/10000x-engineer:first-principle CI takes 40 minutes and everyone's waiting, so should we
add runners and parallelize?

**Wanted:** a broken commit is known before the developer forgets what they changed.

**Ground truths**
- main takes 12 commits an hour, each touching 3 files on average (git log, 30 days)
- everything must be green before merge — one required check, no exceptions (CI config)
- 3800 of 4972 tests share one DB fixture (grep setup call sites) — parallel ceiling ≈ 4x

**Convention in the current approach**
- Every commit runs the full suite — from: a rule set three years ago at 200 tests · remove it and: nothing breaks, the required check still runs
- Treating CI as a compute problem — from: the "not enough machines" instinct · remove it and: most of those 40 minutes are waiting, not computing

**The actual problem:** it isn't that CI is slow, it's that "did I break it" takes 40 minutes to arrive — and at 12 commits an hour, they've moved on long before it does.

**Any solution must:** ① push → breakage signal ≤5 minutes; ② run only the affected tests (the 3800 shared-fixture tests can't parallelize fast enough); ③ green before merge stays the final gate, it just doesn't have to be paid on every push.
```

## Agents

Cheaper-model subagents for delegating mechanical work out of an orchestrator's context — invoke via `@10000x-engineer:scout` / `@10000x-engineer:executor` / `@10000x-engineer:grunt` / `@10000x-engineer:reviewer`, or let Claude pick them up automatically.

| Agent | Model | Use when |
|---|---|---|
| **scout** | haiku | You need to know where something is before deciding what to do about it — finds files, symbols, call sites, patterns (read-only) |
| **executor** | sonnet | A step is already decided (what/where/how) and just needs implementing + verifying — writes/edits code to spec, runs build/tests |
| **grunt** | haiku | Pure mechanical legwork with one obviously-correct outcome — running commands, grepping/reading, mass find-replace, renaming |
| **reviewer** | sonnet | You want a cheap sanity pass on a diff — the few things that actually bite, explained in seconds, fix-or-ignore left to you |

They stop and report back rather than guessing when a step turns out to need a judgment call.

**`reviewer`** — findings you can act on without re-reading the diff:
```
**[api/orders.ts:88] Refund amount is read before the currency conversion runs.**
- Breaks when: any non-USD order refunds — customer gets the raw foreign-currency number
- Fix: move the `convert()` call above line 88
- Call: must fix — wrong money leaves the system

**[api/orders.ts:140] Retry loop has no cap.**
- Breaks when: the payment provider 500s persistently — the request hangs until timeout
- Fix: cap at 3 attempts
- Call: your call — provider rarely stays down

Start with the currency one; the retry can ride along later.
```

## License

[MIT](./LICENSE)

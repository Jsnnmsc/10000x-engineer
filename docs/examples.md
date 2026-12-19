# Examples

**English** · [繁體中文](examples.zh-TW.md)

Response examples for each skill. See the [README](../README.md) for installation and the skill list.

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
/10000x-engineer:inside-out map users can reset their password via an email link

**In scope** — in order
1. core: request reset → send a signed link, user can set a new password
2. link expires after 1 hour, single use
3. new password takes effect, all existing sessions revoked

**Edge of scope**
- whether the old password is allowed as the new one

**Out of scope** — not doing; walk it last only as an impact check
- SMS reset, admin-triggered resets, password strength policy

**Unknowns**
- existing SES setup or a new email service

**Complexity:** S — standard auth flow, one new column
```

Drop the mode word and it waits for you to confirm the map, then walks it one layer at a time — at most one sentence plus the 3-line cursor:
```
Now:    [L1.1] — gate: user receives the email and can set a new password
Move:   request reset → send the signed link
Parked: [L2] old password as new · [L3] SMS / admin / password policy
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
/10000x-engineer:vis what happens after a request hits the API

**What happens after a request hits the API**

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

**`level`** — a concept lowered onto real cases, each with a landing point and a verdict:
```
/10000x-engineer:level lower Coupons only discount the pre-tax item amount; shipping is not included

**Apply:** Coupons only discount the pre-tax item amount → pricing/discount.js

| Real case | Condition the concept yields | Lands at | Match |
|---|---|---|---|
| Fixed-amount coupon | `discount = min(coupon.amount, items.taxable)` | `discount.js:41` | ⚠ currently deducted from total incl. shipping |
| Percentage coupon | `discount = items.taxable * coupon.rate` | `discount.js:52` | ⚠ base is total today |
| Discount cap | `min(cap, items.taxable)` | `discount.js:58` | ✅ cap itself unchanged |
| Free-shipping coupon | — | `shipping.js:19` | ❌ it discounts shipping; the concept doesn't say whether it counts as a coupon |

**Verdict:** does not hold — 3/4 cases land, one missing: whether free-shipping coupons fall under this concept.
```

And the other direction — a pile of branches converged back into one concept:
```
/10000x-engineer:level higher Here are shipping/fee.js's 12 branches: vip && total > 1000 → 0; total > 2000 → 0; TW under 5kg → 60; TW over 5kg → 60 + 10/kg; overseas → 200.

**Concept:** Shipping = base fee + overweight fee; only a large order or a member can waive the base
**Invariant:** The base fee is always charged, overweight adds per kg, and only a large order or a member can zero the base
**Boundary:** Overseas is a flat 200 regardless of weight — that branch is a separate rule, not a special case of this model
**Source:** shipping/fee.js:12-31 · 12 conditions → 1 concept
```

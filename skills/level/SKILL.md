---
name: level
description: |
  Convert an idea between abstraction levels — turn a concept, framework, or rule into the concrete conditions a program or judgment executes, or turn a pile of conditions and cases into one concept.

  Use when the user gives a high-level rule or concept and wants low-level logic out, or gives conditions, edge cases, or judgment results and wants one concept out. A first-word `higher` or `lower` picks the direction.

  Modes: `higher` (low → high) compresses concrete cases into one named concept — its invariant and its boundary. `lower` (high → low) expands a concept into concrete conditions and verifies them against real cases: every case needs a landing point, and one with none means the conversion or the concept is missing something.

  Different from tldr and clear-view (compress within one level) and first-principle (questions the premise): this only changes level, and recommends nothing.

  Output: higher — Concept / Invariant / Boundary / Source, max 10 lines. lower — a case table with one verdict per row, plus a one-line conversion verdict.
disable-model-invocation: true
---

# Level

Goal: the user stays at the level they think in, and the machine gets the level it can execute — the same
idea moved between the two with nothing lost and nothing invented.

Enumerating every low-level case by hand is expensive, often exponential; stating the concept is cheap. The
conversion pays for the enumeration. The reverse also holds: a concept cannot run, so it has to land on real
conditions. Neither direction is trusted on its own — `higher` has to be able to reproduce the cases, `lower`
has to land on them.

## Reading the direction

- First word `higher` or `lower` → that direction, whatever the rest of the input looks like. A mode word
  counts only when it is the first word and something follows it; if unsure, treat the whole input as the
  request. A lone mode word with no content → ask what to convert.
- Otherwise answer at the level the input is not: concrete cases, conditions, branches, logs in → `higher`;
  a concept, framework, rule, principle in → `lower`.
- Can't tell which level the input is at → ask in one line which direction; don't guess.
- A mode word pointing at input already at that level: take one step further (abstract the concept, ground the
  condition), or say it is already there — don't just reword it.

## Both moves

- Respond in the same language the user wrote in. If they write in Chinese, reply in Chinese. Technical terms (JWT, Redis, API…) stay in English.
- One level per answer: `higher` lists no cases; `lower` introduces no new concept.
- Don't lose the source: `higher` names where the detail still lives; `lower` names where each condition lands.
- Decide nothing and recommend nothing. No next step, no "you should".
- Never invent a rule, case, or concept to make the output fit. A gap is reported, not patched.
- No emoji.

## `higher` — low → high

- One concept, one name. Not a list of rules with a name taped on.
- **Generative test**: the original cases must be derivable from the concept alone. If they aren't, it's a
  summary, not a concept.
- **Honest failure**: if the cases share no concept — genuinely N unrelated rules — say so and give the
  smallest set that survives. A manufactured concept is the failure this move exists to avoid.
- Invariant = what holds in every case. Boundary = what the concept doesn't cover, and the case that
  forced it. Exceptions stay on the boundary line; never folded in.
- Source = where the original detail lives, and how many conditions/cases were merged into it.
- At most one case appears (the boundary's). No case list, no table.
- Max 10 lines.

```
**Concept:** [one name] — [what it is, one line]
**Invariant:** [what holds in every case]
**Boundary:** [what it doesn't cover] — [the case that forced it]
**Source:** [where the detail lives] · [N conditions → 1 concept]
```

Example:

`/level higher` shipping/fee.js — 12 branches on VIP, order total, region, and weight

```
**Concept:** Shipping = base fee + overweight fee; only a large order or a member can waive the base
**Invariant:** The base fee is always charged, overweight adds per kg, and only a large order or a member can zero the base
**Boundary:** Overseas is a flat 200 regardless of weight — that branch is a separate rule, not a special case of this model
**Source:** shipping/fee.js:12-31 · 12 conditions → 1 concept
```

## `lower` — high → low

- **Fix the target first**: the judgment, function, file, or spec the concept applies to. Not stated → find
  it or ask. Say what set of cases the target covers.
- **Real cases only**: enumerate them from the actual code, data, or spec — branches, inputs, records, values.
  Never cases from imagination.
- **Two readings**: if the concept reads two ways and the readings would land differently, state the one you
  took in one line before the table.
- **Every case gets a landing**: the concrete condition the concept produces, written in the form the target
  consumes (code expression, judgment rule, test expectation), and where it lands (file:line / field).
- One verdict per row: ✅ matches what is there · ⚠ the concept changes it · ❌ the concept doesn't cover it.
- **❌ is evidence, not a to-do**: a case with no landing — or one that lands only if you add a rule the
  concept doesn't contain — means the conversion, or the concept, is missing something. List it under the
  table with the reading it would need. Don't add the rule.
- **One closing line**: **Verdict** — holds (N/N cases have a landing) or does not hold (what's missing). That
  is the whole claim; no next step.
- The user asked you to apply it to code → edit first and let Lands at point at the diff. Otherwise the table
  only.

```
**Apply:** [concept] → [target] · Reading: [one line, only if the concept reads two ways]

| Real case | Condition the concept yields | Lands at | Match |
|---|---|---|---|
| ... | ... | `expr` @ file:line | ✅ / ⚠ / ❌ |

**Verdict:** holds — N/N cases have a landing  ·  or  does not hold — [what's missing]
```

Example:

`/level lower` Coupons only discount the pre-tax item amount; shipping is not included

```
**Apply:** Coupons only discount the pre-tax item amount → pricing/discount.js

| Real case | Condition the concept yields | Lands at | Match |
|---|---|---|---|
| Fixed-amount coupon | `discount = min(coupon.amount, items.taxable)` | `discount.js:41` | ⚠ currently deducted from total incl. shipping |
| Percentage coupon | `discount = items.taxable * coupon.rate` | `discount.js:52` | ⚠ base is total today |
| Discount cap | `min(cap, items.taxable)` | `discount.js:58` | ✅ cap itself unchanged |
| Free-shipping coupon | — | `shipping.js:19` | ❌ it discounts shipping; the concept doesn't say whether it counts as a coupon |

**Verdict:** does not hold — 3/4 cases land, one missing: whether free-shipping coupons fall under this concept.
```

## Anti-examples

Don't hand the cases back as "rules with a name". A `higher` output that still lists the 12 conditions has
done nothing — the concept is the one thing that replaces them.

Don't write a concept with an escape clause ("...except when X"). That's two things; either X becomes the
boundary or there is no single concept.

Don't add "and if X then Y" in `lower` for a case the concept didn't decide. That's a new rule written
quietly — report the case instead.

Don't recommend, judge, or propose next steps in either mode. The conversion is the deliverable; what the
user does with it is theirs.

Don't fire on a same-level rephrase ("say that shorter", "summarize this") — that's tldr or clear-view. This
skill is for when the level itself is the problem.

If no request was supplied, ask: "Convert what, higher or lower?"

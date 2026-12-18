---
name: inside-out
description: |
  Turn a vague requirement into a scope, order it into layers, then work it from the inside out — core first, edge next, outside last.

  Trigger when the user pastes a requirement, feature request, or ticket description, or says "inside-out", "一層一層", "先處理核心", "break this down".

  Modes: `/inside-out scope <request>` returns the scope only. `/inside-out map <request>` returns the ordered layer map. `/inside-out <request>` returns the map, waits for the user to confirm the direction, then walks it layer by layer.

  Output: scope, ordered map, or a walk turn — at most one sentence plus a 3-line cursor (Now / Move / Parked). Max 18 lines for a scope or map.
disable-model-invocation: true
---

# Inside-Out

Goal: settle the scope once, turn it into an ordered map from the middle out, then work one layer at a time — without mixing layers.

## Rules

- Respond in the same language the user wrote in. If they write in Chinese, reply in Chinese. Technical terms (JWT, Redis, API…) stay in English.
- Read the first word of the request:
  - `scope` → output the scope only, then stop.
  - `map` → work out the scope, then output the ordered map only, then stop.
  - anything else → output the map and stop. When the user confirms the direction, start walking with the cursor for L1.1.
- A mode word only counts when it is the first word and a requirement follows it; if unsure, treat the whole input as the request. A lone mode word with no requirement → ask for the requirement.
- Continuing from the last output: after the scope, `map` prints the map and `開始走` prints the map then the L1.1 cursor; after the map, confirmation or `開始走` prints the L1.1 cursor; mid-walk, `map` reprints the map and `開始走` gives the next cursor. Don't make the user re-run the command.
- Restating the same request without a mode word does not confirm the map — point back to the map you already printed and ask what to change.
- Never start walking without the user's go-ahead.
- Max 18 lines for a scope or map. Hard limit. Blank lines between sections don't count.
- No emoji.

## Stage 1 — Scope

- In scope = what must be built for this to be "done".
- Edge of scope = touches the task but not decided, or dependent but not core.
- Out of scope = what people might assume is included but isn't.
- Unknowns = questions that must be answered before work starts, not nice-to-know details. Settle them before the Move that needs them, or have the user accept a stated assumption.
- Drop Edge of scope, Out of scope, or Unknowns when empty.
- Complexity uses T-shirt sizing: XS (hours) / S (1-2 days) / M (1 week) / L (2-4 weeks) / XL (month+).
- If the input is too vague to scope, list the clarifying questions instead — in every mode.

```
**In scope**
- [What must be built]
- [What must be built]

**Edge of scope**
- [Touches the task, not decided]

**Out of scope**
- [What to explicitly exclude]

**Unknowns**
- [Question that blocks starting]

**Complexity:** [XS / S / M / L / XL] — [one-line reason]
```

## Stage 2 — Map

Order the In scope items, numbered in the order they will be solved:

- 1 is the core — the one thing whose absence makes everything else moot. Mark it `core:` / `核心：` at the start.
- Order by what unblocks what: an item comes after anything it depends on.
- Edge and Out of scope stay layers, not positions: Edge is walked after all In scope items, in listed order; Out of scope last, and only as an impact check.

```
**In scope** — in order
1. [core: the problem doesn't stand without it]
2. [...]

**Edge of scope**
- [...]

**Out of scope** — not doing; walk it last only as an impact check
- [...]

**Unknowns**
- [...]

**Complexity:** [XS / S / M / L / XL] — [one-line reason]
```

## Stage 3 — Walk

Layers: L1 = In scope (item by item), L2 = Edge of scope (listed order), L3 = Out of scope (listed order). Cursor labels: `L1.1`, `L1.2`…, `L2.1`…, `L3.1`….

Each walk turn takes the one step of the current item and reports the result in at most one sentence, then prints the cursor. No sentence is fine when nothing needs saying.

- Only the current layer is open. Anything noticed outside it goes to Parked, tagged with its layer.
- Parked starts with the map's Edge of scope and Out of scope items (tagged `[L2]` / `[L3]`) and accumulates what the walk notices. Write `none` if empty.
- The gate is how we know the current item is done, taken from the item's own wording when its cursor first prints. Advance to the next item only when the gate is met and the user agrees; if the user asks to move before the gate is met, say what is still missing and stay.
- Leaving a layer re-reads Parked: say what moves in, what stays out. Nothing disappears silently.
- Re-open: if anything — an outer-layer item or a new fact — shows the core is wrong, stop, say so, and put the cursor back on the core item. Items before it stay done; it and the ones after it wait.
- Side questions and requests to look at an outer layer are by-the-way: answer briefly in the sentence, park anything new, and keep the cursor on the current item. The AI stays on the main track and pulls back to the current item. Only an explicit request to re-order the map changes the order — then print the revised map and wait for confirmation.
- L3 is an impact check, not a gate: `Now: [L3.1] — check: [what to check]`.
- After the last L3 check, or when the user says stop, say done in one sentence and stop printing the cursor.

```
Now:    [L1.1] — gate: [how we know this is done]
Move:   [the one step this turn]
Parked: [L2] [...] · [L3] [...]
```

## Example

`/inside-out map 使用者可以用 email 連結重設密碼`

```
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

`/inside-out 使用者可以用 email 連結重設密碼` outputs the same map and stops. After the user confirms, it starts with:

```
Now:    [L1.1] — gate: 使用者收到信、能成功設新密碼
Move:   request reset → 寄簽章連結
Parked: [L2] 舊密碼重複 · [L3] SMS / admin / 密碼政策
```

A side question mid-walk — user asks "SMS reset 要做的話多麻煩？":

```
大概 M——要接電信商跟簡訊模板，做了要另開 scope；L1.1 繼續。

Now:    [L1.1] — gate: 使用者收到信、能成功設新密碼
Move:   request reset → 寄簽章連結
Parked: [L2] 舊密碼重複 · [L3] SMS reset（要另開 scope）、admin / 密碼政策
```

## Anti-examples

Don't put implementation steps in "In scope" — "add a `reset_token` column" is how, not what. Scope is stated as user-visible outcomes.

Don't fill "Out of scope" with things nobody would have assumed. "Not building a blockchain" is noise; "no SMS reset" earns its line because someone will ask.

Don't hedge the complexity with a range ("S–M"). Pick one and say what would move it.

Don't touch Edge or Out of scope while an In scope item is open — park it instead.

Don't chase a side question out to the outer layers. Answer in one sentence and keep the cursor on the current item.

Don't walk past an unmet gate because the user says "下一步" — say what is still missing.

Don't reprint the map every turn.

If no request was supplied, ask: "Paste the requirement or describe the task."

# 10000x Engineer

[English](README.md) · **繁體中文**

[![version](https://img.shields.io/badge/dynamic/json?style=flat-square&label=version&query=%24.version&url=https%3A%2F%2Fraw.githubusercontent.com%2FJsnnmsc%2F10000x-engineer%2Fmain%2F.claude-plugin%2Fplugin.json)](./.claude-plugin/plugin.json)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Jsnnmsc/10000x-engineer/main/.github/traffic/clones-dark.svg">
  <img alt="這個 plugin 的總安裝數變化" src="https://raw.githubusercontent.com/Jsnnmsc/10000x-engineer/main/.github/traffic/clones-light.svg">
</picture>

一組可攜的 [Agent Skills](https://agentskills.io)，用來在動手改程式之前先把一個變更的大小與範圍估清楚——聚焦、不廢話、用你的語言回答。內含一個 [Claude Code](https://claude.ai/code) 的 plugin adapter，也能用在 Codex 或其他會從 `.agents/skills/` 讀取 skill 的工具。

## 目錄

- [安裝](#安裝)
- [技能](#技能)
- [範例](#範例)
- [Agents](#agents)
- [授權](#授權)

## 安裝

兩種安裝方式，代表兩種哲學。**plugin** 把整組 skill 當成受管理的套件安裝，我發版時它就會更新，所以你算是訂閱而不是 fork。**[skills.sh](https://github.com/vercel-labs/skills)** 則把可編輯的 skill 檔複製到你的機器或專案裡，讓你自己改、變成你的。二選一：兩個都裝會讓每個 skill 出現兩份。

### 1. 取得 skill

**Claude Code**

在 Claude Code 裡執行：

```
/plugin marketplace add Jsnnmsc/10000x-engineer
/plugin install 10000x-engineer@10000x-engineer
/reload-plugins
```

skill 的呼叫是 `/10000x-engineer:<skill>`，例如 `/10000x-engineer:inside-out`。子代理是 `@10000x-engineer:<agent>`，例如 `@10000x-engineer:scout`。

**Codex**

```bash
codex plugin marketplace add Jsnnmsc/10000x-engineer
codex plugin add 10000x-engineer@10000x-engineer
```

Codex 會把同一個 `.claude-plugin/marketplace.json` 當成舊版相容的 marketplace 來讀，並從 plugin 根目錄載入 `skills/`，所以不需要 Codex 專屬的 manifest。Codex 列出的名稱會帶 plugin namespace——`10000x-engineer:inside-out`、`10000x-engineer:tldr` 等等；打 `/skills` 或輸入 `$` 就能挑。repo 更新後執行 `codex plugin marketplace upgrade` 來更新快照。

**任何支援 Agent Skills 的工具，或全域安裝**

```bash
npx skills@latest add Jsnnmsc/10000x-engineer
```

安裝器會偵測你有哪些 agent、讓你挑要的 skill，再寫到各工具讀取的位置。加 `-g` 會裝到使用者目錄而不是目前的專案；加 `--copy` 會拿到實際檔案而不是 symlink。`npx skills update` 會拉我最新的變更。

Codex、opencode 和 Pi 都會讀 `~/.agents/skills/`。這樣裝的 skill 不帶 namespace，所以 Codex 看到的是 `$inside-out` 而不是 `$10000x-engineer:inside-out`。Claude Code 不讀 `~/.agents/skills/`——請用上面的 plugin 安裝。

### 2. 準備好了。

每個 repo 都不用另外設定——這些 skill 直接讀你的程式碼然後回答。

> 只有 skill 是可攜的。`agents/` 裡的子代理用了 Claude Code 的 agent frontmatter（`model`、`tools`、`maxTurns`），其他工具沒有對應格式。

## 技能

| 技能 | 呼叫 | 什麼時候用 |
|---|---|---|
| **one-line** | `/10000x-engineer:one-line JWT` | 你只要一句話，直截了當，其他都不要 |
| **tldr** | `/10000x-engineer:tldr JWT` | 你要在 10 秒內抓到重點——或是一段問題的簡短說明 |
| **inside-out** | `/10000x-engineer:inside-out` + 貼上需求（加 `scope` / `map` 可提早停） | 你要先定好變更的範圍，再照順序走——先核心、再邊緣、最後圈外 |
| **3w** | `/10000x-engineer:3w` + 描述你想調整的地方 | 你想知道一個調整的 where / what / why |
| **impact** | `/10000x-engineer:impact` + 描述變更 | 你想知道什麼會被弄壞、下游會碰到哪些東西 |
| **tradeoff** | `/10000x-engineer:tradeoff X vs Y` | 你在兩個選項之間選，想知道各自的真實成本 |
| **decision** | `/10000x-engineer:decision` + 描述任務 | 你想在開始前先看到還沒定的決策點 |
| **catchup** | `/10000x-engineer:catchup` | 你回到一個任務或 repo，想知道改變了什麼、下一步是什麼 |
| **clear-view** | `/10000x-engineer:clear-view` | 你調查到一半失去脈絡，需要現況加一個決策 |
| **vis** | `/10000x-engineer:vis` + 主題 | 你想看圖而不是讀字——流程、樹、層級、時間軸、表格、長條圖、狀態機 |
| **first-principle** | `/10000x-engineer:first-principle` + 問題 | 你想找出真正的問題——哪些可證實、哪些只是沿用慣例、任何解法必須滿足什麼 |
| **level** | `/10000x-engineer:level` + 概念或一堆 case（用 `higher` / `lower` 指定方向） | 你用概念在想，需要它變成具體條件——或你手上是一堆 case，想要背後那一個概念 |

其中五個會在你用特定說法時自己觸發——**vis**（"draw it"、"畫出來"）、**catchup**（"catch me up"、"where were we"）、**clear-view**（"so where are we"）、**tradeoff**（"X vs Y"）、**first-principle**（"本質是什麼"、"why are we doing it this way"）。它們的 slash 形式一樣都能用。另外七個刻意只保留 slash 形式——尤其是 `tldr`、`one-line`、`inside-out` 和 `level`，因為這些說法會出現在日常對話裡，你不會想要一個被精簡成條列式的格式不請自來。

## 範例

以下是兩個代表性的輸出——所有 skill 的完整範例都在 [`docs/examples.zh-TW.md`](./docs/examples.zh-TW.md)。

**`inside-out`** — 排好序的 scope，從核心往外走：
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

把模式字拿掉，它會先停下來等你確認這份 map，再一層一層往下走——一次最多一句話，加上 3 行游標：
```
Now:    [L1.1] — gate: 使用者收到信、能成功設新密碼
Move:   request reset → 寄簽章連結
Parked: [L2] 舊密碼重複 · [L3] SMS / admin / 密碼政策
```

**`first-principle`** — 推導出真正的問題，而不是跟它爭：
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

用來把機械性工作從 orchestrator 的 context 分派出去的便宜子代理——用 `@10000x-engineer:scout` / `@10000x-engineer:executor` / `@10000x-engineer:grunt` / `@10000x-engineer:reviewer` 呼叫，或讓 Claude 自動挑選。

| Agent | Model | 什麼時候用 |
|---|---|---|
| **scout** | haiku | 你在決定怎麼做之前，需要先知道東西在哪——找檔案、符號、呼叫點、既有模式（唯讀） |
| **executor** | sonnet | 一步已經決定好了（what/where/how），只剩實作加驗證——照規格寫/改程式碼、跑 build 與測試 |
| **grunt** | haiku | 答案明顯的純機械苦工——跑指令、grep/讀檔、大量搜尋取代、改名 |
| **reviewer** | sonnet | 你想要一輪便宜的 diff sanity check——只講真的會咬人的那幾點，幾秒內看完，修不修由你決定 |

如果某一步其實需要判斷，它們會停下來回報，不會自己猜。

**`reviewer`** — 不用重看 diff 就能動手的發現：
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

## 授權

[MIT](./LICENSE)

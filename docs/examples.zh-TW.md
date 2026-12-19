# 範例

[English](examples.md) · **繁體中文**

各 skill 的回應範例。安裝方式與 skill 列表請看 [README](../README.zh-TW.md)。

**`one-line`** — 一句話，講完就停：
```
/10000x-engineer:one-line JWT

**一個由 client 帶著的簽章 token，讓 server 不用存 session 就能驗證使用者身分。**
```

**`tldr`** — 重點加上兩個真正重要的事實：
```
/10000x-engineer:tldr JWT

**JWT**
一個由 client 帶著的簽章 token，讓 server 不用存 session 就能驗證使用者身分。

- 適合：跨服務的無狀態認證
- 不適合：你需要立即撤銷 server 端的 session
- **Bottom line:** 就用，expiry 設 15 分鐘
```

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

**`3w`** — 一個可能調整的 where / what / why：
```
**Where**
`auth/session.ts`、token refresh middleware

**What**
access token 有效期從 24h 縮短到 15min，加上 silent refresh

**Why**
被偷的 token 現在整整一天都有效——縮小時間窗可以限制暴露範圍

**Bottom line:** 做，但 silent refresh 要同一個 deploy 上線，不然每個使用者每小時都會被登出
```

**`impact`** — 一個改動實際會碰到什麼：
```
**Directly affected**
- `users` 表 — 欄位型別變更（int → bigint）

**Downstream affected**
- 所有 join `users.id` 的服務 — 必須處理更寬的型別
- 讀 raw `users` 表 dump 的 analytics pipeline

**Who notices**
- 遷移期間的 on-call — 簡短 write lock
- 資料團隊 — schema 變更會弄壞現有 dashboard，直到更新為止

**Bottom line:** 開始前先跟資料團隊說，不是之後——他們每晚的載入是唯一會無聲壞掉的東西
```

**`tradeoff`** — A vs B，不打迷糊仗：
```
**Postgres**
Gain: join、transaction，還有一套查詢語言搞定所有事
Cost: 要擴到單機之外，sharding 的活是你自己永遠要扛的

**DynamoDB**
Gain: 水平擴展、幾乎零維運
Cost: 每個 access pattern 都必須事先設計進 key 裡

**Pick:** Postgres — 你的資料是關聯式的，而且離需要 DynamoDB 設計稅的規模還很遠
```

**`decision`** — 開始前還沒定的選擇：
```
**1. retry 邏輯要放哪？**
client vs middleware vs queue consumer → default: middleware，所有 caller 都會經過的唯一地方

**2. 重試幾次、間隔怎麼算？**
固定次數 vs exponential backoff → default: exponential backoff 上限 3 次，失敗多半是暫時的

**Bottom line:** 先定 #1——它決定 #2 還是不是你該決定的事
```

**`catchup`** — 不用自己翻 git 就能接回一個任務：
```
**Since last time**
- `47d4b6c` 重做 skill 組：拿掉 error/risk/why，加上 3w、decision、impact、tradeoff
- 未 commit：`skills/catchup/SKILL.md`（新增、untracked）

**Current state**
改到一半——新 skill 寫好了，還沒 commit 也還沒加進 README

**Next step:** review 新的 SKILL.md，然後 commit
```

**`clear-view`** — 把現況講白，然後一個決策：
```
我們一直在看的 eval 數字量錯了東西。這三週的準確率報告看起來是跑了 4972 筆案例，但實際上只有 34 筆真的進到 classifier，其他都在 cache 那層就直接回傳了。所以「準確率下降」不是模型變差，是 cache 命中率變高、真正被評分的樣本被壓到只剩一點點——我們追了兩天的 regression 其實不存在，模型本身從頭到尾沒被動過。至於關掉 cache 之後真實準確率是多少，現在還不知道。

**先把 cache 關掉重跑一次才有意義——你要跑完整 4972 筆，還是先抽 500 筆確認？**
```

**`vis`** — 用終端機把結構畫出來，其他都不要：
```
/10000x-engineer:vis 一個 request 打到 API 之後發生什麼

**一個 request 打到 API 之後發生什麼**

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

**`first-principle`** — 推導出真正的問題，而不是跟它爭：
```
/10000x-engineer:first-principle CI 每次要跑 40 分鐘，工程師都在等，是不是該加 runner 平行化

**要的是：**壞掉的 commit 在開發者還記得自己改了什麼之前就被知道。

**底層事實**
- 過去 30 天 main 每小時進 12 個 commit，平均碰 3 個檔案（git log）
- 合併前必須全綠，沒有例外（CI required check 只有這一個）
- 4972 個 test 裡 3800 個共用同一個 DB fixture（grep setup 呼叫點）→ 平行度上限約 4 倍

**現行做法裡的慣例**
- 每次 commit 跑完整套 — 來自三年前 200 個 test 時的規則 · 拿掉會怎樣：不會壞，required check 還在
- 把 CI 當算力問題 — 來自「機器不夠」這個直覺 · 拿掉會怎樣：40 分鐘裡絕大多數是等待，不是運算

**實際的問題點：**不是 CI 太慢，是「你壞了沒」的答案 40 分鐘後才到——而在 12 commit/小時的節奏下，他早就換任務了。

**任何解法必須：**① 從 push 到壞掉訊號 ≤5 分鐘；② 只跑受影響的 test（3800 個共用 fixture 的 test 平行不到夠快）；③ 全綠仍然是最終關卡，只是不必每次 push 都付這個成本。
```

**`level`** — 把概念落到真實 case，每個 case 都有落點和判定：
```
/10000x-engineer:level lower 所有折價券只折抵未稅商品金額，運費不算在內

**套用：** 折價券只折抵未稅商品金額 → pricing/discount.js

| 真實 case | 概念展開的條件 | 落在哪 | 對不對得上 |
|---|---|---|---|
| 固定金額券 | `discount = min(coupon.amount, items.taxable)` | `discount.js:41` | ⚠ 現在從含運費的 total 扣 |
| 百分比券 | `discount = items.taxable * coupon.rate` | `discount.js:52` | ⚠ 基底現在是 total |
| 折抵上限 | `min(cap, items.taxable)` | `discount.js:58` | ✅ 上限本身不用動 |
| 免運券 | — | `shipping.js:19` | ❌ 免運券折的是運費，概念沒說它算不算折價券 |

**轉換結果：** 不成立 — 3/4 有落點，缺一條：免運券是否受這個概念管。
```

另一個方向——一堆分支收斂回一個概念：
```
/10000x-engineer:level higher 這裡是 shipping/fee.js 的 12 條分支：vip && total > 1000 → 0；total > 2000 → 0；TW 5kg 以下 → 60；TW 5kg 以上 → 60 + 10/kg；海外 → 200。

**概念：** 運費 = 底價 + 超重費，只有大單和會員能免底價
**不變量：** 底價必收，超重按重量加，只有大單或會員能把底價歸零
**邊界：** 海外一律 200、不看重量 — 海外那條 if 是另一套規則，不是這個模型的特例
**來源：** shipping/fee.js:12-31 · 12 條條件收斂成 1 個概念
```

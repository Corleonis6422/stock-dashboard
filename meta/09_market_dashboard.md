# 09 市場儀表板：能不能加碼、宏觀、費半、大戶、Put/Call、崩跌指數

> 資料日 data_as_of **2026-12-22**（美股交易日）· 產生 2026-12-24 01:38:52 台北 · 資料狀態 官方日線 · schema `soxl-quant-brief/2` · 來源 `feed/latest.json`
>
> 六個最常被問的問題，每個一格：讀數、燈號、一句話、細節、數字來源欄位。全部由 `data/latest.json` 既有欄位推導；燈號規則在 `soxl_quant/dashboard.py`。

## 一行版

加碼：🔴 不能加碼｜宏觀：🔴 偏空，有旗標｜費半：🟡 年線下方反彈 +0%/20日｜大戶：⚪ 資料不足｜P/C：🟢 SOXL None，個股第 29 百分位｜崩跌：🟢 3/100 低

## 六個儀表

### 🔴 SOXL 能不能加碼？：不能加碼

- 讀數：不能加碼
- 一句話：評級偏空：加碼就是攤平三倍槓桿，SOXL 單日可 ±15%。只能減碼或等買訊。
- 細節：反彈到 $39.12 / $40.30 先減碼；跌破 $30.02 全出
- 來源欄位：`trade_plan.side`、`trade_plan.tradeable`、`verdict.rating_5`、`trade_plan.holder.trail_breached`、`crash_risk.score`、`sentiment.vix.ratio_vix_3m`、`levels.sma20`

### 🔴 現在的宏觀消息：偏空，有旗標

- 讀數：偏空｜🏛️ EXCLUSIVE: China weighs broader rare earth export curbs in showdown over US chip bill, sources say（Reuters）
- 一句話：關稅或出口管制收緊：半導體供應鏈首當其衝（NVDA、AMAT、LRCX 的中國營收），SOXL 的跌幅通常是 SOXX 的 3 倍。
- 細節：10Y 5.020%（+0.0 bps）；油 $61.21（+3.08%）；VIX 17.35（+2.06%）；美元 29.68（-0.03%）
- 注意：時事是關鍵字規則分類（非 LLM）；宏觀數字為前一交易日收盤
- 來源欄位：`flash.label`、`flash.top[0]`、`flash.flags`、`macro.kpis[TNX_10Y|BRENT|VIX|DXY]`、`events.upcoming`

### 🟡 費半（SOXX）整體走向：年線下方反彈 +0%/20日

- 讀數：年線下方反彈｜$140.61（-4.68%）
- 一句話：費半在修正或反彈的半路：SOXL 的 3 倍槓桿會把這段震盪放大，只做有停損的單。
- 細節：5 日 +9.5%、20 日 +0.3%；距 20MA +2.6%、50MA -4.9%、200MA -13.8%；16 檔成分股站上 50MA 25.0%、200MA 31.2%；年線濾網：空手（出場線 $158.20）
- 來源欄位：`soxx_stats`、`breadth.above_sma50_pct`、`breadth.above_sma200_pct`、`trade_plan.regime.underlying`

### ⚪ 大戶怎麼走：資料不足

- 讀數：資料不足
- 一句話：CBOE 選擇權鏈沒有大單資料。
- 來源欄位：`options.whale`

### 🟢 Put/Call：SOXL None，個股第 29 百分位

- 讀數：SOXL 成交 None（n/a）｜全市場個股 0.57（1 年第 29 百分位）
- 一句話：中性區：期權市場沒有極端恐慌，也沒有自滿。P/C 越高代表買 Put 避險越多。
- 細節：SOXL 未平倉 P/C None；全市場總 P/C 0.89（中性 (0.75-0.9)）；個股 P/C 讀法 中性 (0.55-0.70)
- 來源欄位：`options.pc_vol_ratio`、`options.pc_oi_ratio`、`sentiment.market_put_call.equity_pc`、`sentiment.market_put_call.equity_pc_percentile`、`sentiment.market_put_call.total_pc`

### 🟢 崩跌指數：3/100 低

- 讀數：3 / 100（低）
- 一句話：分數低不代表安全：價已在年線下，這個分數量的是「壓力持續度」，不是新頂部前兆。
- 細節：沒有症狀成立；分數 ≥ 80 的歷史命中率 11.3%（基準 9.0%）；低風險 (症狀負荷低於歷史 60%)；價已在 200MA 之下，此分數代表『壓力持續度』而非新頂部前兆
- 來源欄位：`crash_risk.score`、`crash_risk.zone`、`crash_risk.active_signals`、`crash_risk.event_study`

## 因子等級（借 Seeking Alpha 的 A+ … F 寫法）

| 類別 | 權重 | 平均分（−2…+2） | 等級 |
|---|---|---|---|
| 期權籌碼 | 16 | -0.50 | **D** |
| 量能 | 14 | +0.29 | **C+** |
| 技術趨勢 | 26 | -1.00 | **D-** |
| 廣度 | 10 | +0.60 | **B+** |
| 宏觀 | 10 | -0.70 | **D-** |
| 情緒 | 15 | +0.20 | **C+** |
| 消息 | 6 | -1.00 | **D-** |

- 總評 **D**（綜合分 -0.35）。對照表：A+ ≥ +1.5、A ≥ +1.0、B+ ≥ +0.6、B ≥ +0.3、C+ ≥ +0.1、C ≥ −0.1、C− ≥ −0.3、D ≥ −0.6、D− ≥ −1.0、F < −1.0。
- 這不是 Seeking Alpha 的量化評級；只是用同樣的字母等級呈現本 repo 的 24 因子評分表，讓看慣 SA 的人一眼看懂。

## 四個聲音（借 Seeking Alpha 的 Ratings Summary 寫法）

| 聲音 | 讀數 | 方向 |
|---|---|---|
| 量化評級（24 因子） | 賣出 / 減碼（綜合 -0.35） | 🔴 空 |
| 訊號驗證（10 年回測） | 沒有驗證過的買點（不開新倉） | 🟡 中性 |
| 時事 / 宏觀（36 小時） | 偏空（淨影響 -0.57） | 🔴 空 |
| 費半趨勢（SOXX） | 年線下方反彈 | 🟡 中性 |

- **四個聲音：2 空 / 2 中性 / 0 多 → 沒有任何多方聲音：不加碼、不開新倉**

## 費半（SOXX）數字

| 項目 | 值 |
|---|---|
| 收盤（2026-12-22） | $140.61（-4.68%） |
| 5 日 / 20 日 | +9.51% / +0.28% |
| 20MA / 50MA / 200MA | $137.03（+2.60%） / $147.88（-4.90%） / $163.10（-13.80%） |
| 20 日高 / 低 | $148.78 / $127.98 |
| 距 52 週高 | -35.60% |
| 走向 | 年線下方反彈（站回 20 日線，年線仍在頭上） |

- SOXL 追蹤 SOXX 單日報酬的 3 倍：費半 −1% ≈ SOXL −3%；費半在年線上方整理時，SOXL 因為複利損耗，距自己的年線可能遠得多（今天就是）。

## Seeking Alpha 觀點（SOXL / SOXX / NVDA，近 72 小時）

| 方向 | 標的・類型・時間 | 標題 |
|---|---|---|
| 利空 | SOXL・新聞・12/24 02:45 | [Semiconductor valuations tumble below S&P 500 as Micron tops low P/E list](https://seekingalpha.com/symbol/SOXL/news?source=feed_symbol_SOXL) |
| 利空 | NVDA・新聞・12/24 02:06 | [Chip equipment stocks face biggest risk from tighter China export curbs](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 利空 | NVDA・新聞・12/24 01:31 | [Chip stocks under pressure as export curbs weigh on equipment makers](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | NVDA・分析・12/24 01:16 | [Nvidia: The Valuation Has Collapsed, But The Growth Story Remains Intact](https://seekingalpha.com/article/4979988-nvidia-the-valuation-has-collapsed-but-the-growth-story-remains-intact?source=feed_symbol_NVDA) |
| 中性 | NVDA・新聞・12/24 01:09 | [Nvidia chips in enemy drone report could increase regulatory scrutiny: analysts](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | SOXX・分析・12/24 00:39 | [Here's How Low The AI Trade Could Go](https://seekingalpha.com/article/4979980-heres-how-low-the-ai-trade-could-go?source=feed_symbol_SOXX) |
| 中性 | SOXX・分析・12/23 23:41 | [2 Chip Stocks To Ride AI's Storm](https://seekingalpha.com/article/4979965-2-chip-stocks-to-ride-ais-storm?source=feed_symbol_SOXX) |
| 中性 | SOXX・分析・12/23 22:48 | [The New AI Chip Bill Just Saved The Memory Bulls' Christmas](https://seekingalpha.com/article/4979953-the-new-ai-chip-bill-just-saved-the-memory-bulls-christmas?source=feed_symbol_SOXX) |

- 「新聞」= Seeking Alpha 新聞台；「分析」= 投稿作者的意見文章，方向只依標題關鍵字判斷。來源：Seeking Alpha 公開 RSS（個股 combined feed、Wall Street Breakfast、Market Outlook、Macro View）。

## 怎麼用

- 問「能不能加碼」：讀第一格。它由 `trade_plan.side` 先決定（有驗證過的買訊才是「可以加碼」），其次評級、吊燈停損、崩跌分數、VIX 期限結構。
- 問「宏觀怎麼樣」：第二格 + 08_today_news.md。
- 問「費半走向」：第三格 + 上面的 SOXX 數字；長期持有者看 `trade_plan.regime.underlying` 的年線濾網。
- 問「大戶 / Put-Call / 崩跌」：第四到六格。大戶方向是 CBOE 延遲鏈的大額權利金推估，不是 13F 或暗池資料。
- 六個儀表全部由既有欄位推導（欄位名在每個儀表的 fields）；燈號規則寫在 soxl_quant/dashboard.py；因子等級 = 24 因子評分表的 7 個類別平均分對應 A+（≥1.5）… F（＜−1.0），借用 Seeking Alpha 因子等級的呈現方式，不是 Seeking Alpha 的評級。

---
_本簡報由公開資料自動計算，僅供研究參考，不構成投資建議；SOXL 為三倍槓桿 ETF，單日波動可達 ±15%，請自行評估風險。_

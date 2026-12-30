# 09 市場儀表板：能不能加碼、宏觀、費半、大戶、Put/Call、崩跌指數

> 資料日 data_as_of **2026-12-29**（美股交易日）· 產生 2026-12-30 02:02:34 台北 · 資料狀態 收盤即時報價補齊 · schema `soxl-quant-brief/2` · 來源 `feed/latest.json`
>
> 六個最常被問的問題，每個一格：讀數、燈號、一句話、細節、數字來源欄位。全部由 `data/latest.json` 既有欄位推導；燈號規則在 `soxl_quant/dashboard.py`。

## 一行版

加碼：🔴 不能加碼｜宏觀：🔴 偏空，有旗標｜費半：🟡 年線下方反彈 +1%/20日｜大戶：⚪ 資料不足｜P/C：🟢 SOXL None，個股第 62 百分位｜崩跌：🟢 2/100 低

## 六個儀表

### 🔴 SOXL 能不能加碼？：不能加碼

- 讀數：不能加碼
- 一句話：評級偏空：加碼就是攤平三倍槓桿，SOXL 單日可 ±15%。只能減碼或等買訊。
- 細節：反彈到 $37.81 / $38.47 先減碼；跌破 $30.12 全出
- 來源欄位：`trade_plan.side`、`trade_plan.tradeable`、`verdict.rating_5`、`trade_plan.holder.trail_breached`、`crash_risk.score`、`sentiment.vix.ratio_vix_3m`、`levels.sma20`

### 🔴 現在的宏觀消息：偏空，有旗標

- 讀數：偏空｜🌍 Trump was briefed on Israeli intelligence asserting a Cuba drone threat: Reuters（CNBC）
- 一句話：地緣風險升溫：油價與 VIX 上升時資金先逃離高 Beta 的半導體，三倍槓桿的 SOXL 通常跌最多。
- 細節：10Y 5.040%（+0.0 bps）；油 $59.16（+0.60%）；VIX 15.43（+4.12%）；美元 29.78（+0.34%）
- 注意：時事是關鍵字規則分類（非 LLM）；宏觀數字為前一交易日收盤
- 來源欄位：`flash.label`、`flash.top[0]`、`flash.flags`、`macro.kpis[TNX_10Y|BRENT|VIX|DXY]`、`events.upcoming`

### 🟡 費半（SOXX）整體走向：年線下方反彈 +1%/20日

- 讀數：年線下方反彈｜$139.97（-1.85%）
- 一句話：費半在修正或反彈的半路：SOXL 的 3 倍槓桿會把這段震盪放大，只做有停損的單。
- 細節：5 日 -5.1%、20 日 +1.5%；距 20MA +0.7%、50MA -3.7%、200MA -14.5%；16 檔成分股站上 50MA 25.0%、200MA 31.2%；年線濾網：空手（出場線 n/a）
- 來源欄位：`soxx_stats`、`breadth.above_sma50_pct`、`breadth.above_sma200_pct`、`trade_plan.regime.underlying`

### ⚪ 大戶怎麼走：資料不足

- 讀數：資料不足
- 一句話：CBOE 選擇權鏈沒有大單資料。
- 來源欄位：`options.whale`

### 🟢 Put/Call：SOXL None，個股第 62 百分位

- 讀數：SOXL 成交 None（n/a）｜全市場個股 0.62（1 年第 62 百分位）
- 一句話：中性區：期權市場沒有極端恐慌，也沒有自滿。P/C 越高代表買 Put 避險越多。
- 細節：SOXL 未平倉 P/C None；全市場總 P/C 0.85（中性 (0.75-0.9)）；個股 P/C 讀法 中性 (0.55-0.70)
- 來源欄位：`options.pc_vol_ratio`、`options.pc_oi_ratio`、`sentiment.market_put_call.equity_pc`、`sentiment.market_put_call.equity_pc_percentile`、`sentiment.market_put_call.total_pc`

### 🟢 崩跌指數：2/100 低

- 讀數：2 / 100（低）
- 一句話：分數低不代表安全：價已在年線下，這個分數量的是「壓力持續度」，不是新頂部前兆。
- 細節：沒有症狀成立；分數 ≥ 80 的歷史命中率 11.3%（基準 9.0%）；低風險 (症狀負荷低於歷史 60%)；價已在 200MA 之下，此分數代表『壓力持續度』而非新頂部前兆
- 來源欄位：`crash_risk.score`、`crash_risk.zone`、`crash_risk.active_signals`、`crash_risk.event_study`

## 因子等級（借 Seeking Alpha 的 A+ … F 寫法）

| 類別 | 權重 | 平均分（−2…+2） | 等級 |
|---|---|---|---|
| 期權籌碼 | 16 | -0.50 | **D** |
| 量能 | 14 | +0.29 | **C+** |
| 技術趨勢 | 26 | -1.31 | **F** |
| 廣度 | 10 | +0.60 | **B+** |
| 宏觀 | 10 | -0.10 | **C** |
| 情緒 | 15 | +0.20 | **C+** |
| 消息 | 6 | -2.00 | **F** |

- 總評 **D**（綜合分 -0.43）。對照表：A+ ≥ +1.5、A ≥ +1.0、B+ ≥ +0.6、B ≥ +0.3、C+ ≥ +0.1、C ≥ −0.1、C− ≥ −0.3、D ≥ −0.6、D− ≥ −1.0、F < −1.0。
- 這不是 Seeking Alpha 的量化評級；只是用同樣的字母等級呈現本 repo 的 24 因子評分表，讓看慣 SA 的人一眼看懂。

## 四個聲音（借 Seeking Alpha 的 Ratings Summary 寫法）

| 聲音 | 讀數 | 方向 |
|---|---|---|
| 量化評級（24 因子） | 賣出 / 減碼（綜合 -0.43） | 🔴 空 |
| 訊號驗證（10 年回測） | 沒有驗證過的買點（不開新倉） | 🟡 中性 |
| 時事 / 宏觀（36 小時） | 偏空（淨影響 -0.73） | 🔴 空 |
| 費半趨勢（SOXX） | 年線下方反彈 | 🟡 中性 |

- **四個聲音：2 空 / 2 中性 / 0 多 → 沒有任何多方聲音：不加碼、不開新倉**

## 費半（SOXX）數字

| 項目 | 值 |
|---|---|
| 收盤（2026-12-29） | $139.97（-1.85%） |
| 5 日 / 20 日 | -5.12% / +1.49% |
| 20MA / 50MA / 200MA | $138.97（+0.70%） / $145.42（-3.70%） / $163.70（-14.50%） |
| 20 日高 / 低 | $148.78 / $128.40 |
| 距 52 週高 | -35.90% |
| 走向 | 年線下方反彈（站回 20 日線，年線仍在頭上） |

- SOXL 追蹤 SOXX 單日報酬的 3 倍：費半 −1% ≈ SOXL −3%；費半在年線上方整理時，SOXL 因為複利損耗，距自己的年線可能遠得多（今天就是）。

## Seeking Alpha 觀點（SOXL / SOXX / NVDA，近 72 小時）

| 方向 | 標的・類型・時間 | 標題 |
|---|---|---|
| 利多 | NVDA・分析・12/30 01:46 | [Nvidia: Why I'm Finally Leaning Bullish - With Reservations (Rating Upgrade)](https://seekingalpha.com/article/4980903-nvidia-why-im-finally-leaning-bullish-with-reservations-rating-upgrade?source=feed_symbol_NVDA) |
| 利多 | NVDA・分析・12/30 00:07 | [Nvidia: 4 Big Risks Looming Over 2027 (Rating Upgrade)](https://seekingalpha.com/article/4980878-nvidia-4-big-risks-looming-over-2027-rating-upgrade?source=feed_symbol_NVDA) |
| 中性 | SOXX・分析・12/29 23:24 | [Why I'm Adding To Chips After The Export Law](https://seekingalpha.com/article/4980854-why-im-adding-to-chips-after-the-export-law?source=feed_symbol_SOXX) |
| 中性 | SOXX・分析・12/29 23:22 | [I Wouldn't Be Sleeping On A Semiconductor Revival In 2027](https://seekingalpha.com/article/4980852-i-wouldnt-be-sleeping-on-a-semiconductor-revival-in-2027?source=feed_symbol_SOXX) |
| 中性 | SOXX・新聞・12/29 18:52 | [Taiwan pushes back at Trump over China claims, says 'America's AI ambitions need Taiwan'](https://seekingalpha.com/symbol/SOXX/news?source=feed_symbol_SOXX) |
| 利空 | NVDA・新聞・12/29 16:27 | [Michael Burry says AI bubble is busted, questions Nvidia's reliance on Jensen Huang](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | NVDA・新聞・12/29 07:11 | [Jensen Huang gifts Nvidia shares to foundation started by him and his wife](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 利空 | NVDA・分析・12/29 05:22 | [Nvidia: Governance Issues And Political Scrutiny Create A Turbulent '27 (Downgrade)](https://seekingalpha.com/article/4980676-nvidia-governance-issues-and-political-scrutiny-create-a-turbulent-27-downgrade?source=feed_symbol_NVDA) |

- 「新聞」= Seeking Alpha 新聞台；「分析」= 投稿作者的意見文章，方向只依標題關鍵字判斷。來源：Seeking Alpha 公開 RSS（個股 combined feed、Wall Street Breakfast、Market Outlook、Macro View）。

## 怎麼用

- 問「能不能加碼」：讀第一格。它由 `trade_plan.side` 先決定（有驗證過的買訊才是「可以加碼」），其次評級、吊燈停損、崩跌分數、VIX 期限結構。
- 問「宏觀怎麼樣」：第二格 + 08_today_news.md。
- 問「費半走向」：第三格 + 上面的 SOXX 數字；長期持有者看 `trade_plan.regime.underlying` 的年線濾網。
- 問「大戶 / Put-Call / 崩跌」：第四到六格。大戶方向是 CBOE 延遲鏈的大額權利金推估，不是 13F 或暗池資料。
- 六個儀表全部由既有欄位推導（欄位名在每個儀表的 fields）；燈號規則寫在 soxl_quant/dashboard.py；因子等級 = 24 因子評分表的 7 個類別平均分對應 A+（≥1.5）… F（＜−1.0），借用 Seeking Alpha 因子等級的呈現方式，不是 Seeking Alpha 的評級。

---
_本簡報由公開資料自動計算，僅供研究參考，不構成投資建議；SOXL 為三倍槓桿 ETF，單日波動可達 ±15%，請自行評估風險。_

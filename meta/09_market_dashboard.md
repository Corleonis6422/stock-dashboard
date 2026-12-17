# 09 市場儀表板：能不能加碼、宏觀、費半、大戶、Put/Call、崩跌指數

> 資料日 data_as_of **2026-12-15**（美股交易日）· 產生 2026-12-17 01:52:45 台北 · 資料狀態 官方日線 · schema `soxl-quant-brief/2` · 來源 `feed/latest.json`
>
> 六個最常被問的問題，每個一格：讀數、燈號、一句話、細節、數字來源欄位。全部由 `data/latest.json` 既有欄位推導；燈號規則在 `soxl_quant/dashboard.py`。

## 一行版

加碼：🔴 不能加碼｜宏觀：🔴 中性，有旗標｜費半：🔴 空頭 -9%/20日｜大戶：⚪ 資料不足｜P/C：🟢 SOXL None，個股第 73 百分位｜崩跌：🟢 28/100 低

## 六個儀表

### 🔴 SOXL 能不能加碼？：不能加碼

- 讀數：不能加碼
- 一句話：VIX/VIX3M 1.04 倒掛：歷史上這種狀態加碼的賠率最差，只能減碼或空手。
- 細節：跌破 $20.88 全出；反彈到 $30.38 / $32.10 先減
- 來源欄位：`trade_plan.side`、`trade_plan.tradeable`、`verdict.rating_5`、`trade_plan.holder.trail_breached`、`crash_risk.score`、`sentiment.vix.ratio_vix_3m`、`levels.sma20`

### 🔴 現在的宏觀消息：中性，有旗標

- 讀數：中性｜🌍 Canada spy chief says threats rising from Russia, Iran and China; does not list India（Reuters）
- 一句話：地緣風險升溫：油價與 VIX 上升時資金先逃離高 Beta 的半導體，三倍槓桿的 SOXL 通常跌最多。
- 細節：10Y 4.840%（-2.0 bps）；油 $54.41（-1.95%）；VIX 25.40（+3.21%）；美元 30.26（-0.13%）
- 注意：時事是關鍵字規則分類（非 LLM）；宏觀數字為前一交易日收盤
- 來源欄位：`flash.label`、`flash.top[0]`、`flash.flags`、`macro.kpis[TNX_10Y|BRENT|VIX|DXY]`、`events.upcoming`

### 🔴 費半（SOXX）整體走向：空頭 -9%/20日

- 讀數：空頭｜$128.40（-0.74%）
- 一句話：費半空頭：SOXL 的反彈多半是空頭回補，T1 / T2 當減碼點。
- 細節：5 日 -1.9%、20 日 -9.1%；距 20MA -5.0%、50MA -15.7%、200MA -20.9%；16 檔成分股站上 50MA 18.8%、200MA 18.8%；年線濾網：空手（出場線 $157.41）
- 來源欄位：`soxx_stats`、`breadth.above_sma50_pct`、`breadth.above_sma200_pct`、`trade_plan.regime.underlying`

### ⚪ 大戶怎麼走：資料不足

- 讀數：資料不足
- 一句話：CBOE 選擇權鏈沒有大單資料。
- 來源欄位：`options.whale`

### 🟢 Put/Call：SOXL None，個股第 73 百分位

- 讀數：SOXL 成交 None（n/a）｜全市場個股 0.66（1 年第 73 百分位）
- 一句話：中性區：期權市場沒有極端恐慌，也沒有自滿。P/C 越高代表買 Put 避險越多。
- 細節：SOXL 未平倉 P/C None；全市場總 P/C 1.04（偏避險 (0.9-1.1)）；個股 P/C 讀法 中性 (0.55-0.70)
- 來源欄位：`options.pc_vol_ratio`、`options.pc_oi_ratio`、`sentiment.market_put_call.equity_pc`、`sentiment.market_put_call.equity_pc_percentile`、`sentiment.market_put_call.total_pc`

### 🟢 崩跌指數：28/100 低

- 讀數：28 / 100（低）
- 一句話：分數低不代表安全：價已在年線下，這個分數量的是「壓力持續度」，不是新頂部前兆。
- 細節：成立中的症狀：VIX 期限結構走平/倒掛 (VIX/VIX3M 0.88→1.00)、15 日內出現 3~6 個放量下跌『派發日』、VVIX ＞95 (波動率的波動升溫)；分數 ≥ 80 的歷史命中率 11.8%（基準 9.0%）；低風險 (症狀負荷低於歷史 60%)；價已在 200MA 之下，此分數代表『壓力持續度』而非新頂部前兆
- 來源欄位：`crash_risk.score`、`crash_risk.zone`、`crash_risk.active_signals`、`crash_risk.event_study`

## 因子等級（借 Seeking Alpha 的 A+ … F 寫法）

| 類別 | 權重 | 平均分（−2…+2） | 等級 |
|---|---|---|---|
| 期權籌碼 | 16 | -0.50 | **D** |
| 量能 | 14 | -0.71 | **D-** |
| 技術趨勢 | 26 | -1.15 | **F** |
| 廣度 | 10 | -1.00 | **D-** |
| 宏觀 | 10 | -0.30 | **C-** |
| 情緒 | 15 | +0.47 | **B** |
| 消息 | 6 | +1.00 | **A** |

- 總評 **D**（綜合分 -0.49）。對照表：A+ ≥ +1.5、A ≥ +1.0、B+ ≥ +0.6、B ≥ +0.3、C+ ≥ +0.1、C ≥ −0.1、C− ≥ −0.3、D ≥ −0.6、D− ≥ −1.0、F < −1.0。
- 這不是 Seeking Alpha 的量化評級；只是用同樣的字母等級呈現本 repo 的 24 因子評分表，讓看慣 SA 的人一眼看懂。

## 四個聲音（借 Seeking Alpha 的 Ratings Summary 寫法）

| 聲音 | 讀數 | 方向 |
|---|---|---|
| 量化評級（24 因子） | 賣出 / 減碼（綜合 -0.49） | 🔴 空 |
| 訊號驗證（10 年回測） | 沒有驗證過的買點（不開新倉） | 🟡 中性 |
| 時事 / 宏觀（36 小時） | 中性（淨影響 -0.18） | 🟡 中性 |
| 費半趨勢（SOXX） | 空頭 | 🔴 空 |

- **四個聲音：2 空 / 2 中性 / 0 多 → 沒有任何多方聲音：不加碼、不開新倉**

## 費半（SOXX）數字

| 項目 | 值 |
|---|---|
| 收盤（2026-12-15） | $128.40（-0.74%） |
| 5 日 / 20 日 | -1.95% / -9.08% |
| 20MA / 50MA / 200MA | $135.15（-5.00%） / $152.36（-15.70%） / $162.27（-20.90%） |
| 20 日高 / 低 | $147.30 / $123.40 |
| 距 52 週高 | -41.20% |
| 走向 | 空頭（年線與短均線都在頭上） |

- SOXL 追蹤 SOXX 單日報酬的 3 倍：費半 −1% ≈ SOXL −3%；費半在年線上方整理時，SOXL 因為複利損耗，距自己的年線可能遠得多（今天就是）。

## Seeking Alpha 觀點（SOXL / SOXX / NVDA，近 72 小時）

| 方向 | 標的・類型・時間 | 標題 |
|---|---|---|
| 中性 | NVDA・分析・12/17 04:26 | [Nvidia: When You Can Own The Best, No Need To Look Elsewhere](https://seekingalpha.com/article/4978404-nvidia-when-you-can-own-the-best-no-need-to-look-elsewhere?source=feed_symbol_NVDA) |
| 中性 | NVDA・分析・12/17 02:42 | [Nvidia: Nearly $3 Trillion Eviscerated And Counting](https://seekingalpha.com/article/4978380-nvidia-nearly-3-trillion-eviscerated-and-counting?source=feed_symbol_NVDA) |
| 中性 | NVDA・分析・12/17 02:05 | [Nvidia: -50% In 50 Days, Now At Major Support - A Complete Look At The Technicals](https://seekingalpha.com/article/4978370-nvidia-minus-50-percent-in-50-days-now-at-major-support-a-complete-look-at-the-technicals?source=feed_symbol_NVDA) |
| 中性 | NVDA・分析・12/17 01:41 | [Nvidia: The CUDA Moat Leaks, The Price Assumes A Rupture](https://seekingalpha.com/article/4978363-nvidia-the-cuda-moat-leaks-the-price-assumes-a-rupture?source=feed_symbol_NVDA) |
| 中性 | NVDA・新聞・12/17 00:51 | [Lutnick's Senate testimony to reportedly focus on his AI oversight, Nvidia chip controls](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | NVDA・新聞・12/17 00:37 | [Goldman Sachs, Apollo mull $17B chip debt deal for Anthropic - report](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | NVDA・新聞・12/17 00:28 | [Lutnick insists Commerce Department 'shut down limitless' Nvidia chip sales in 2025](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | NVDA・新聞・12/16 23:29 | [Nvidia being investigated by NY AG over Huang affairs: report](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |

- 「新聞」= Seeking Alpha 新聞台；「分析」= 投稿作者的意見文章，方向只依標題關鍵字判斷。來源：Seeking Alpha 公開 RSS（個股 combined feed、Wall Street Breakfast、Market Outlook、Macro View）。

## 怎麼用

- 問「能不能加碼」：讀第一格。它由 `trade_plan.side` 先決定（有驗證過的買訊才是「可以加碼」），其次評級、吊燈停損、崩跌分數、VIX 期限結構。
- 問「宏觀怎麼樣」：第二格 + 08_today_news.md。
- 問「費半走向」：第三格 + 上面的 SOXX 數字；長期持有者看 `trade_plan.regime.underlying` 的年線濾網。
- 問「大戶 / Put-Call / 崩跌」：第四到六格。大戶方向是 CBOE 延遲鏈的大額權利金推估，不是 13F 或暗池資料。
- 六個儀表全部由既有欄位推導（欄位名在每個儀表的 fields）；燈號規則寫在 soxl_quant/dashboard.py；因子等級 = 24 因子評分表的 7 個類別平均分對應 A+（≥1.5）… F（＜−1.0），借用 Seeking Alpha 因子等級的呈現方式，不是 Seeking Alpha 的評級。

---
_本簡報由公開資料自動計算，僅供研究參考，不構成投資建議；SOXL 為三倍槓桿 ETF，單日波動可達 ±15%，請自行評估風險。_

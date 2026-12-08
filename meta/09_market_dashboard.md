# 09 市場儀表板：能不能加碼、宏觀、費半、大戶、Put/Call、崩跌指數

> 資料日 data_as_of **2026-12-07**（美股交易日）· 產生 2026-12-08 07:13:45 台北 · 資料狀態 官方日線 · schema `soxl-quant-brief/2` · 來源 `feed/latest.json`
>
> 六個最常被問的問題，每個一格：讀數、燈號、一句話、細節、數字來源欄位。全部由 `data/latest.json` 既有欄位推導；燈號規則在 `soxl_quant/dashboard.py`。

## 一行版

加碼：🔴 不能加碼｜宏觀：🔴 偏空，有旗標｜費半：🔴 空頭 -3%/20日｜大戶：⚪ 資料不足｜P/C：🟢 SOXL None，個股第 54 百分位｜崩跌：🟡 60/100 注意

## 六個儀表

### 🔴 SOXL 能不能加碼？：不能加碼

- 讀數：不能加碼
- 一句話：評級偏空、吊燈移動停損已觸發：加碼就是攤平三倍槓桿，SOXL 單日可 ±15%。只能減碼或等買訊。
- 細節：反彈到 $38.82 / $40.85 先減碼；跌破 $25.10 全出
- 來源欄位：`trade_plan.side`、`trade_plan.tradeable`、`verdict.rating_5`、`trade_plan.holder.trail_breached`、`crash_risk.score`、`sentiment.vix.ratio_vix_3m`、`levels.sma20`

### 🔴 現在的宏觀消息：偏空，有旗標

- 讀數：偏空｜📉 Wall Street drops as AI growth worries mount, Tesla tumbles（Reuters）
- 一句話：整體風險偏好惡化：SOXL 的 Beta 約是大盤的 3 到 4 倍，大盤跌 1% 它常跌 3% 以上。
- 細節：10Y 5.010%（+0.0 bps）；油 $58.60（-2.38%）；VIX 23.26（+7.34%）；美元 29.93（-0.27%）；12/9（三） FOMC 利率決議 12/8–9（含點陣圖 SEP）
- 注意：時事是關鍵字規則分類（非 LLM）；宏觀數字為前一交易日收盤
- 來源欄位：`flash.label`、`flash.top[0]`、`flash.flags`、`macro.kpis[TNX_10Y|BRENT|VIX|DXY]`、`events.upcoming`

### 🔴 費半（SOXX）整體走向：空頭 -3%/20日

- 讀數：空頭｜$131.86（-4.17%）
- 一句話：費半空頭：SOXL 的反彈多半是空頭回補，T1 / T2 當減碼點。
- 細節：5 日 -4.4%、20 日 -3.4%；距 20MA -6.2%、50MA -17.4%、200MA -18.6%；16 檔成分股站上 50MA 12.5%、200MA 12.5%；年線濾網：空手（出場線 $157.06）
- 來源欄位：`soxx_stats`、`breadth.above_sma50_pct`、`breadth.above_sma200_pct`、`trade_plan.regime.underlying`

### ⚪ 大戶怎麼走：資料不足

- 讀數：資料不足
- 一句話：CBOE 選擇權鏈沒有大單資料。
- 來源欄位：`options.whale`

### 🟢 Put/Call：SOXL None，個股第 54 百分位

- 讀數：SOXL 成交 None（n/a）｜全市場個股 0.6（1 年第 54 百分位）
- 一句話：中性區：期權市場沒有極端恐慌，也沒有自滿。P/C 越高代表買 Put 避險越多。
- 細節：SOXL 未平倉 P/C None；全市場總 P/C 0.92（偏避險 (0.9-1.1)）；個股 P/C 讀法 中性 (0.55-0.70)
- 來源欄位：`options.pc_vol_ratio`、`options.pc_oi_ratio`、`sentiment.market_put_call.equity_pc`、`sentiment.market_put_call.equity_pc_percentile`、`sentiment.market_put_call.total_pc`

### 🟡 崩跌指數：60/100 注意

- 讀數：60 / 100（注意）
- 一句話：分數進入注意區：盯 VIX 期限結構與派發日，不加碼。
- 細節：成立中的症狀：15 日內出現 3~6 個放量下跌『派發日』、VIX 期限結構走平/倒掛 (VIX/VIX3M 0.88→1.00)、VIX9D ＞ VIX (近期事件恐慌)；分數 ≥ 80 的歷史命中率 11.8%（基準 9.0%）；注意 (高於歷史 60~80%)；價已在 200MA 之下，此分數代表『壓力持續度』而非新頂部前兆
- 來源欄位：`crash_risk.score`、`crash_risk.zone`、`crash_risk.active_signals`、`crash_risk.event_study`

## 因子等級（借 Seeking Alpha 的 A+ … F 寫法）

| 類別 | 權重 | 平均分（−2…+2） | 等級 |
|---|---|---|---|
| 期權籌碼 | 16 | -0.50 | **D** |
| 量能 | 14 | -0.07 | **C** |
| 技術趨勢 | 26 | -1.00 | **D-** |
| 廣度 | 10 | -1.20 | **F** |
| 宏觀 | 10 | -0.40 | **D** |
| 情緒 | 15 | +0.00 | **C** |
| 消息 | 6 | -2.00 | **F** |

- 總評 **D-**（綜合分 -0.65）。對照表：A+ ≥ +1.5、A ≥ +1.0、B+ ≥ +0.6、B ≥ +0.3、C+ ≥ +0.1、C ≥ −0.1、C− ≥ −0.3、D ≥ −0.6、D− ≥ −1.0、F < −1.0。
- 這不是 Seeking Alpha 的量化評級；只是用同樣的字母等級呈現本 repo 的 24 因子評分表，讓看慣 SA 的人一眼看懂。

## 四個聲音（借 Seeking Alpha 的 Ratings Summary 寫法）

| 聲音 | 讀數 | 方向 |
|---|---|---|
| 量化評級（24 因子） | 賣出 / 減碼（綜合 -0.65） | 🔴 空 |
| 訊號驗證（10 年回測） | 沒有驗證過的買點（不開新倉） | 🟡 中性 |
| 時事 / 宏觀（36 小時） | 偏空（淨影響 -0.7） | 🔴 空 |
| 費半趨勢（SOXX） | 空頭 | 🔴 空 |

- **四個聲音：3 空 / 1 中性 / 0 多 → 一致偏空，不加碼**

## 費半（SOXX）數字

| 項目 | 值 |
|---|---|
| 收盤（2026-12-07） | $131.86（-4.17%） |
| 5 日 / 20 日 | -4.39% / -3.42% |
| 20MA / 50MA / 200MA | $140.53（-6.20%） / $159.63（-17.40%） / $161.92（-18.60%） |
| 20 日高 / 低 | $155.40 / $123.40 |
| 距 52 週高 | -39.60% |
| 走向 | 空頭（年線與短均線都在頭上） |

- SOXL 追蹤 SOXX 單日報酬的 3 倍：費半 −1% ≈ SOXL −3%；費半在年線上方整理時，SOXL 因為複利損耗，距自己的年線可能遠得多（今天就是）。

## Seeking Alpha 觀點（SOXL / SOXX / NVDA，近 72 小時）

| 方向 | 標的・類型・時間 | 標題 |
|---|---|---|
| 中性 | NVDA・新聞・12/08 13:06 | [Nvidia blocked certain Super Micro deals over end-user concerns, top lawyer testifies](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 利空 | NVDA・新聞・12/08 11:47 | [Nvidia board weighs further delay to quarterly filing - report](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | NVDA・新聞・12/08 05:30 | [Nvidia, Microsoft and OpenAI partner to enhance AI agents: report](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | NVDA・分析・12/08 05:20 | [Nvidia: Why Jensen's Return Should Worry You -- And Why I'm Still Buying](https://seekingalpha.com/article/4975562-nvidia-why-jensens-return-should-worry-you-and-why-im-still-buying?source=feed_symbol_NVDA) |
| 利多 | NVDA・分析・12/08 04:28 | [Nvidia: The Jensen Overhang Has Created A Disconnect In Valuation (Rating Upgrade)](https://seekingalpha.com/article/4975545-nvidia-the-jensen-overhang-has-created-a-disconnect-in-valuation-upgrade?source=feed_symbol_NVDA) |
| 中性 | SOXX・分析・12/08 04:22 | [The Chip Panic Is Overdone Heading Into 2027](https://seekingalpha.com/article/4975541-chip-panic-is-overdone-heading-into-2027?source=feed_symbol_SOXX) |
| 中性 | SOXX・分析・12/08 03:01 | [I'm Buying AI While Payrolls Fall By 6,000](https://seekingalpha.com/article/4975512-im-buying-ai-while-payrolls-fall-by-6000?source=feed_symbol_SOXX) |
| 中性 | NVDA・新聞・12/08 02:39 | [Nvidia made 'secret agreement' with Beijing back in 2020: report](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |

- 「新聞」= Seeking Alpha 新聞台；「分析」= 投稿作者的意見文章，方向只依標題關鍵字判斷。來源：Seeking Alpha 公開 RSS（個股 combined feed、Wall Street Breakfast、Market Outlook、Macro View）。

## 怎麼用

- 問「能不能加碼」：讀第一格。它由 `trade_plan.side` 先決定（有驗證過的買訊才是「可以加碼」），其次評級、吊燈停損、崩跌分數、VIX 期限結構。
- 問「宏觀怎麼樣」：第二格 + 08_today_news.md。
- 問「費半走向」：第三格 + 上面的 SOXX 數字；長期持有者看 `trade_plan.regime.underlying` 的年線濾網。
- 問「大戶 / Put-Call / 崩跌」：第四到六格。大戶方向是 CBOE 延遲鏈的大額權利金推估，不是 13F 或暗池資料。
- 六個儀表全部由既有欄位推導（欄位名在每個儀表的 fields）；燈號規則寫在 soxl_quant/dashboard.py；因子等級 = 24 因子評分表的 7 個類別平均分對應 A+（≥1.5）… F（＜−1.0），借用 Seeking Alpha 因子等級的呈現方式，不是 Seeking Alpha 的評級。

---
_本簡報由公開資料自動計算，僅供研究參考，不構成投資建議；SOXL 為三倍槓桿 ETF，單日波動可達 ±15%，請自行評估風險。_

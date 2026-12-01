# 09 市場儀表板：能不能加碼、宏觀、費半、大戶、Put/Call、崩跌指數

> 資料日 data_as_of **2026-11-30**（美股交易日）· 產生 2026-12-01 10:03:07 台北 · 資料狀態 官方日線 · schema `soxl-quant-brief/2` · 來源 `feed/latest.json`
>
> 六個最常被問的問題，每個一格：讀數、燈號、一句話、細節、數字來源欄位。全部由 `data/latest.json` 既有欄位推導；燈號規則在 `soxl_quant/dashboard.py`。

## 一行版

加碼：🔴 不能加碼｜宏觀：🔴 偏空，有旗標｜費半：🔴 空頭 -12%/20日｜大戶：⚪ 資料不足｜P/C：🟢 SOXL None，個股第 29 百分位｜崩跌：🟢 50/100 低

## 六個儀表

### 🔴 SOXL 能不能加碼？：不能加碼

- 讀數：不能加碼
- 一句話：評級偏空、吊燈移動停損已觸發：加碼就是攤平三倍槓桿，SOXL 單日可 ±15%。只能減碼或等買訊。
- 細節：反彈到 $41.97 / $46.84 先減碼；跌破 $28.85 全出
- 來源欄位：`trade_plan.side`、`trade_plan.tradeable`、`verdict.rating_5`、`trade_plan.holder.trail_breached`、`crash_risk.score`、`sentiment.vix.ratio_vix_3m`、`levels.sma20`

### 🔴 現在的宏觀消息：偏空，有旗標

- 讀數：偏空｜🌍 Russia fires drones at Ukraine as Zelenskyy warns of a possible ballistic missile attack（AP News）
- 一句話：地緣風險升溫：油價與 VIX 上升時資金先逃離高 Beta 的半導體，三倍槓桿的 SOXL 通常跌最多。
- 細節：10Y 4.930%（-1.0 bps）；油 $59.41（+0.81%）；VIX 21.96（-7.77%）；美元 29.83（+0.37%）
- 注意：時事是關鍵字規則分類（非 LLM）；宏觀數字為前一交易日收盤
- 來源欄位：`flash.label`、`flash.top[0]`、`flash.flags`、`macro.kpis[TNX_10Y|BRENT|VIX|DXY]`、`events.upcoming`

### 🔴 費半（SOXX）整體走向：空頭 -12%/20日

- 讀數：空頭｜$137.91（+2.86%）
- 一句話：費半空頭：SOXL 的反彈多半是空頭回補，T1 / T2 當減碼點。
- 細節：5 日 +11.8%、20 日 -12.2%；距 20MA -2.6%、50MA -16.2%、200MA -14.5%；16 檔成分股站上 50MA 12.5%、200MA 12.5%；年線濾網：空手（出場線 $156.54）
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

### 🟢 崩跌指數：50/100 低

- 讀數：50 / 100（低）
- 一句話：分數低不代表安全：價已在年線下，這個分數量的是「壓力持續度」，不是新頂部前兆。
- 細節：成立中的症狀：15 日內出現 3~6 個放量下跌『派發日』、VIX 期限結構走平/倒掛 (VIX/VIX3M 0.88→1.00)、布林通道寬度處 1 年高檔 (波動擴張)；分數 ≥ 80 的歷史命中率 11.8%（基準 9.0%）；低風險 (症狀負荷低於歷史 60%)；價已在 200MA 之下，此分數代表『壓力持續度』而非新頂部前兆
- 來源欄位：`crash_risk.score`、`crash_risk.zone`、`crash_risk.active_signals`、`crash_risk.event_study`

## 因子等級（借 Seeking Alpha 的 A+ … F 寫法）

| 類別 | 權重 | 平均分（−2…+2） | 等級 |
|---|---|---|---|
| 期權籌碼 | 16 | -0.50 | **D** |
| 量能 | 14 | -1.00 | **D-** |
| 技術趨勢 | 26 | -1.00 | **D-** |
| 廣度 | 10 | -1.00 | **D-** |
| 宏觀 | 10 | +0.70 | **B+** |
| 情緒 | 15 | +0.47 | **B** |
| 消息 | 6 | +1.00 | **A** |

- 總評 **D**（綜合分 -0.39）。對照表：A+ ≥ +1.5、A ≥ +1.0、B+ ≥ +0.6、B ≥ +0.3、C+ ≥ +0.1、C ≥ −0.1、C− ≥ −0.3、D ≥ −0.6、D− ≥ −1.0、F < −1.0。
- 這不是 Seeking Alpha 的量化評級；只是用同樣的字母等級呈現本 repo 的 24 因子評分表，讓看慣 SA 的人一眼看懂。

## 四個聲音（借 Seeking Alpha 的 Ratings Summary 寫法）

| 聲音 | 讀數 | 方向 |
|---|---|---|
| 量化評級（24 因子） | 賣出 / 減碼（綜合 -0.39） | 🔴 空 |
| 訊號驗證（10 年回測） | 沒有驗證過的買點（不開新倉） | 🟡 中性 |
| 時事 / 宏觀（36 小時） | 偏空（淨影響 -0.48） | 🔴 空 |
| 費半趨勢（SOXX） | 空頭 | 🔴 空 |

- **四個聲音：3 空 / 1 中性 / 0 多 → 一致偏空，不加碼**

## 費半（SOXX）數字

| 項目 | 值 |
|---|---|
| 收盤（2026-11-30） | $137.91（+2.86%） |
| 5 日 / 20 日 | +11.76% / -12.25% |
| 20MA / 50MA / 200MA | $141.63（-2.60%） / $164.49（-16.20%） / $161.38（-14.50%） |
| 20 日高 / 低 | $155.40 / $123.40 |
| 距 52 週高 | -36.80% |
| 走向 | 空頭（年線與短均線都在頭上） |

- SOXL 追蹤 SOXX 單日報酬的 3 倍：費半 −1% ≈ SOXL −3%；費半在年線上方整理時，SOXL 因為複利損耗，距自己的年線可能遠得多（今天就是）。

## Seeking Alpha 觀點（SOXL / SOXX / NVDA，近 72 小時）

| 方向 | 標的・類型・時間 | 標題 |
|---|---|---|
| 中性 | NVDA・新聞・12/01 17:57 | [Nvidia faces new test as unsold servers rise, rental rates slide: report](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 利空 | NVDA・新聞・12/01 15:15 | [Big Tech's November hangover: Nvidia, AI stocks among Wall Street's biggest losers](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | NVDA・分析・12/01 06:02 | [Nvidia: CEO Shake-Up Adds Risk, But Valuation And AI Opportunity Remain Compelling](https://seekingalpha.com/article/4973246-nvidia-ceo-shake-up-adds-risk-but-valuation-and-ai-opportunity-remain-compelling?source=feed_symbol_NVDA) |
| 中性 | NVDA・分析・12/01 03:35 | [Enron Vs. Nvidia. How Much Risk Is Already Priced In?](https://seekingalpha.com/article/4973217-enron-vs-nvidia-how-much-risk-already-priced-in?source=feed_symbol_NVDA) |
| 中性 | NVDA・新聞・12/01 03:00 | [Nvidia contemplating making sizable changes to board: report](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | SOXL・分析・12/01 02:55 | [How We'll Know Chip Stocks Bottomed In 2027](https://seekingalpha.com/article/4973187-how-well-know-chip-stocks-bottomed-in-2027?source=feed_symbol_SOXL) |
| 中性 | SOXL・分析・12/01 02:08 | [3 Stocks I'm Buying After Chip Stocks Tanked](https://seekingalpha.com/article/4973173-3-stocks-im-buying-after-chip-stocks-tanked?source=feed_symbol_SOXL) |
| 中性 | NVDA・新聞・12/01 01:37 | [Nvidia to deploy AI factories in Israel with 200,000 GPUs through 2030](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |

- 「新聞」= Seeking Alpha 新聞台；「分析」= 投稿作者的意見文章，方向只依標題關鍵字判斷。來源：Seeking Alpha 公開 RSS（個股 combined feed、Wall Street Breakfast、Market Outlook、Macro View）。

## 怎麼用

- 問「能不能加碼」：讀第一格。它由 `trade_plan.side` 先決定（有驗證過的買訊才是「可以加碼」），其次評級、吊燈停損、崩跌分數、VIX 期限結構。
- 問「宏觀怎麼樣」：第二格 + 08_today_news.md。
- 問「費半走向」：第三格 + 上面的 SOXX 數字；長期持有者看 `trade_plan.regime.underlying` 的年線濾網。
- 問「大戶 / Put-Call / 崩跌」：第四到六格。大戶方向是 CBOE 延遲鏈的大額權利金推估，不是 13F 或暗池資料。
- 六個儀表全部由既有欄位推導（欄位名在每個儀表的 fields）；燈號規則寫在 soxl_quant/dashboard.py；因子等級 = 24 因子評分表的 7 個類別平均分對應 A+（≥1.5）… F（＜−1.0），借用 Seeking Alpha 因子等級的呈現方式，不是 Seeking Alpha 的評級。

---
_本簡報由公開資料自動計算，僅供研究參考，不構成投資建議；SOXL 為三倍槓桿 ETF，單日波動可達 ±15%，請自行評估風險。_

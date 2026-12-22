# 09 市場儀表板：能不能加碼、宏觀、費半、大戶、Put/Call、崩跌指數

> 資料日 data_as_of **2026-12-21**（美股交易日）· 產生 2026-12-22 02:47:44 台北 · 資料狀態 官方日線 · schema `soxl-quant-brief/2` · 來源 `feed/latest.json`
>
> 六個最常被問的問題，每個一格：讀數、燈號、一句話、細節、數字來源欄位。全部由 `data/latest.json` 既有欄位推導；燈號規則在 `soxl_quant/dashboard.py`。

## 一行版

加碼：🟡 先不加碼｜宏觀：🔴 偏空，有旗標｜費半：🟡 年線下方反彈 +20%/20日｜大戶：⚪ 資料不足｜P/C：🟡 SOXL None，個股第 8 百分位（自滿）｜崩跌：🟢 29/100 低

## 六個儀表

### 🟡 SOXL 能不能加碼？：先不加碼

- 讀數：先不加碼
- 一句話：評級「觀望」：多空打平，沒有買訊。等收盤站回 20 日線 $37.77 或計畫的觸發條件成立再說。
- 細節：既有部位守 $35.41
- 來源欄位：`trade_plan.side`、`trade_plan.tradeable`、`verdict.rating_5`、`trade_plan.holder.trail_breached`、`crash_risk.score`、`sentiment.vix.ratio_vix_3m`、`levels.sma20`

### 🔴 現在的宏觀消息：偏空，有旗標

- 讀數：偏空｜🏛️ Trump announces 100% tariff on US anthracite coal imports on national security grounds（Reuters）
- 一句話：關稅或出口管制收緊：半導體供應鏈首當其衝（NVDA、AMAT、LRCX 的中國營收），SOXL 的跌幅通常是 SOXX 的 3 倍。
- 細節：10Y 5.020%（+4.0 bps）；油 $59.38（+0.47%）；VIX 17.00（-2.24%）；美元 29.69（-2.62%）
- 注意：時事是關鍵字規則分類（非 LLM）；宏觀數字為前一交易日收盤
- 來源欄位：`flash.label`、`flash.top[0]`、`flash.flags`、`macro.kpis[TNX_10Y|BRENT|VIX|DXY]`、`events.upcoming`

### 🟡 費半（SOXX）整體走向：年線下方反彈 +20%/20日

- 讀數：年線下方反彈｜$147.52（-0.82%）
- 一句話：費半在修正或反彈的半路：SOXL 的 3 倍槓桿會把這段震盪放大，只做有停損的單。
- 細節：5 日 +14.0%、20 日 +19.6%；距 20MA +7.7%、50MA -0.8%、200MA -9.5%；16 檔成分股站上 50MA 43.8%、200MA 31.2%；年線濾網：空手（出場線 $158.07）
- 來源欄位：`soxx_stats`、`breadth.above_sma50_pct`、`breadth.above_sma200_pct`、`trade_plan.regime.underlying`

### ⚪ 大戶怎麼走：資料不足

- 讀數：資料不足
- 一句話：CBOE 選擇權鏈沒有大單資料。
- 來源欄位：`options.whale`

### 🟡 Put/Call：SOXL None，個股第 8 百分位（自滿）

- 讀數：SOXL 成交 None（n/a）｜全市場個股 0.52（1 年第 8 百分位）
- 一句話：自滿區：期權市場偏樂觀，對 3 倍槓桿不是好事。P/C 越低代表買 Put 避險越少。
- 細節：SOXL 未平倉 P/C None；全市場總 P/C 0.74（偏樂觀 (＜0.75)）；個股 P/C 讀法 自滿/追多 (＜0.55)
- 來源欄位：`options.pc_vol_ratio`、`options.pc_oi_ratio`、`sentiment.market_put_call.equity_pc`、`sentiment.market_put_call.equity_pc_percentile`、`sentiment.market_put_call.total_pc`

### 🟢 崩跌指數：29/100 低

- 讀數：29 / 100（低）
- 一句話：分數低不代表安全：價已在年線下，這個分數量的是「壓力持續度」，不是新頂部前兆。
- 細節：成立中的症狀：拋物線噴出：20 日漲幅 ＞20%~60%、短線過熱：價格高於 20 日均線 ＞8%~20%；分數 ≥ 80 的歷史命中率 11.3%（基準 9.0%）；低風險 (症狀負荷低於歷史 60%)；價已在 200MA 之下，此分數代表『壓力持續度』而非新頂部前兆
- 來源欄位：`crash_risk.score`、`crash_risk.zone`、`crash_risk.active_signals`、`crash_risk.event_study`

## 因子等級（借 Seeking Alpha 的 A+ … F 寫法）

| 類別 | 權重 | 平均分（−2…+2） | 等級 |
|---|---|---|---|
| 期權籌碼 | 16 | -0.50 | **D** |
| 量能 | 14 | +0.93 | **B+** |
| 技術趨勢 | 26 | -1.00 | **D-** |
| 廣度 | 10 | +1.40 | **A** |
| 宏觀 | 10 | -0.40 | **D** |
| 情緒 | 15 | +0.20 | **C+** |
| 消息 | 6 | +1.00 | **A** |

- 總評 **C**（綜合分 -0.02）。對照表：A+ ≥ +1.5、A ≥ +1.0、B+ ≥ +0.6、B ≥ +0.3、C+ ≥ +0.1、C ≥ −0.1、C− ≥ −0.3、D ≥ −0.6、D− ≥ −1.0、F < −1.0。
- 這不是 Seeking Alpha 的量化評級；只是用同樣的字母等級呈現本 repo 的 24 因子評分表，讓看慣 SA 的人一眼看懂。

## 四個聲音（借 Seeking Alpha 的 Ratings Summary 寫法）

| 聲音 | 讀數 | 方向 |
|---|---|---|
| 量化評級（24 因子） | 中立 / 觀望（綜合 -0.02） | 🟡 中性 |
| 訊號驗證（10 年回測） | 沒有驗證過的買點（不開新倉） | 🟡 中性 |
| 時事 / 宏觀（36 小時） | 偏空（淨影響 -0.6） | 🔴 空 |
| 費半趨勢（SOXX） | 年線下方反彈 | 🟡 中性 |

- **四個聲音：1 空 / 3 中性 / 0 多 → 沒有任何多方聲音：不加碼、不開新倉**

## 費半（SOXX）數字

| 項目 | 值 |
|---|---|
| 收盤（2026-12-21） | $147.52（-0.82%） |
| 5 日 / 20 日 | +14.04% / +19.55% |
| 20MA / 50MA / 200MA | $137.01（+7.70%） / $148.70（-0.80%） / $162.95（-9.50%） |
| 20 日高 / 低 | $148.78 / $127.98 |
| 距 52 週高 | -32.40% |
| 走向 | 年線下方反彈（站回 20 日線，年線仍在頭上） |

- SOXL 追蹤 SOXX 單日報酬的 3 倍：費半 −1% ≈ SOXL −3%；費半在年線上方整理時，SOXL 因為複利損耗，距自己的年線可能遠得多（今天就是）。

## Seeking Alpha 觀點（SOXL / SOXX / NVDA，近 72 小時）

| 方向 | 標的・類型・時間 | 標題 |
|---|---|---|
| 中性 | NVDA・新聞・12/22 06:53 | [U.S. House approves legislation to restrict AI chip exports - CNBC](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 利空 | NVDA・分析・12/22 04:58 | [Nvidia: The Selloff Of A Lifetime, The Opportunity Of A Decade](https://seekingalpha.com/article/4979514-nvidia-the-selloff-of-a-lifetime-the-opportunity-of-a-decade?source=feed_symbol_NVDA) |
| 中性 | NVDA・新聞・12/22 02:53 | [Nvidia's Huang tells staff, 'I let you down', vows tighter controls: report](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | SOXX・分析・12/21 21:40 | [A Major Market Reversal Just Happened: My Big Bet For 2027](https://seekingalpha.com/article/4979409-a-major-market-reversal-just-happened-my-big-bet-for-2027?source=feed_symbol_SOXX) |
| 中性 | NVDA・新聞・12/21 21:32 | [AI giants recruit energy specialists as data centers strain power supply](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | NVDA・新聞・12/21 20:05 | [Nvidia activist investors file proposals targeting board accountability: report](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | NVDA・新聞・12/21 06:05 | [SA Asks: Who would be most impacted by Nvidia's new revenue-sharing model?](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | NVDA・新聞・12/21 00:59 | [Microsoft’s Nadella warns AI cyberattacks threaten to impose ‘permanent tax’ on global economy](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |

- 「新聞」= Seeking Alpha 新聞台；「分析」= 投稿作者的意見文章，方向只依標題關鍵字判斷。來源：Seeking Alpha 公開 RSS（個股 combined feed、Wall Street Breakfast、Market Outlook、Macro View）。

## 怎麼用

- 問「能不能加碼」：讀第一格。它由 `trade_plan.side` 先決定（有驗證過的買訊才是「可以加碼」），其次評級、吊燈停損、崩跌分數、VIX 期限結構。
- 問「宏觀怎麼樣」：第二格 + 08_today_news.md。
- 問「費半走向」：第三格 + 上面的 SOXX 數字；長期持有者看 `trade_plan.regime.underlying` 的年線濾網。
- 問「大戶 / Put-Call / 崩跌」：第四到六格。大戶方向是 CBOE 延遲鏈的大額權利金推估，不是 13F 或暗池資料。
- 六個儀表全部由既有欄位推導（欄位名在每個儀表的 fields）；燈號規則寫在 soxl_quant/dashboard.py；因子等級 = 24 因子評分表的 7 個類別平均分對應 A+（≥1.5）… F（＜−1.0），借用 Seeking Alpha 因子等級的呈現方式，不是 Seeking Alpha 的評級。

---
_本簡報由公開資料自動計算，僅供研究參考，不構成投資建議；SOXL 為三倍槓桿 ETF，單日波動可達 ±15%，請自行評估風險。_

# 09 市場儀表板：能不能加碼、宏觀、費半、大戶、Put/Call、崩跌指數

> 資料日 data_as_of **2026-12-28**（美股交易日）· 產生 2026-12-29 03:49:59 台北 · 資料狀態 官方日線 · schema `soxl-quant-brief/2` · 來源 `feed/latest.json`
>
> 六個最常被問的問題，每個一格：讀數、燈號、一句話、細節、數字來源欄位。全部由 `data/latest.json` 既有欄位推導；燈號規則在 `soxl_quant/dashboard.py`。

## 一行版

加碼：🟡 先不加碼｜宏觀：🔴 偏空，有旗標｜費半：🟡 年線下方反彈 +6%/20日｜大戶：⚪ 資料不足｜P/C：🟢 SOXL None，個股第 60 百分位｜崩跌：🟢 5/100 低

## 六個儀表

### 🟡 SOXL 能不能加碼？：先不加碼

- 讀數：先不加碼
- 一句話：評級「觀望」：多空打平，沒有買訊。等收盤站回 20 日線 $38.38 或計畫的觸發條件成立再說。
- 細節：既有部位守 $31.92
- 來源欄位：`trade_plan.side`、`trade_plan.tradeable`、`verdict.rating_5`、`trade_plan.holder.trail_breached`、`crash_risk.score`、`sentiment.vix.ratio_vix_3m`、`levels.sma20`

### 🔴 現在的宏觀消息：偏空，有旗標

- 讀數：偏空｜📉 Stocks fall to start holiday-shortened week as tech names face pressure（CNBC）
- 一句話：整體風險偏好惡化：SOXL 的 Beta 約是大盤的 3 到 4 倍，大盤跌 1% 它常跌 3% 以上。
- 細節：10Y 5.040%（+0.0 bps）；油 $59.16（+0.60%）；VIX 15.43（+4.12%）；美元 29.78（+0.34%）
- 注意：時事是關鍵字規則分類（非 LLM）；宏觀數字為前一交易日收盤
- 來源欄位：`flash.label`、`flash.top[0]`、`flash.flags`、`macro.kpis[TNX_10Y|BRENT|VIX|DXY]`、`events.upcoming`

### 🟡 費半（SOXX）整體走向：年線下方反彈 +6%/20日

- 讀數：年線下方反彈｜$142.61（+0.60%）
- 一句話：費半在修正或反彈的半路：SOXL 的 3 倍槓桿會把這段震盪放大，只做有停損的單。
- 細節：5 日 -4.1%、20 日 +6.4%；距 20MA +2.7%、50MA -2.3%、200MA -12.8%；16 檔成分股站上 50MA 37.5%、200MA 31.2%；年線濾網：空手（出場線 $158.64）
- 來源欄位：`soxx_stats`、`breadth.above_sma50_pct`、`breadth.above_sma200_pct`、`trade_plan.regime.underlying`

### ⚪ 大戶怎麼走：資料不足

- 讀數：資料不足
- 一句話：CBOE 選擇權鏈沒有大單資料。
- 來源欄位：`options.whale`

### 🟢 Put/Call：SOXL None，個股第 60 百分位

- 讀數：SOXL 成交 None（n/a）｜全市場個股 0.62（1 年第 60 百分位）
- 一句話：中性區：期權市場沒有極端恐慌，也沒有自滿。P/C 越高代表買 Put 避險越多。
- 細節：SOXL 未平倉 P/C None；全市場總 P/C 0.85（中性 (0.75-0.9)）；個股 P/C 讀法 中性 (0.55-0.70)
- 來源欄位：`options.pc_vol_ratio`、`options.pc_oi_ratio`、`sentiment.market_put_call.equity_pc`、`sentiment.market_put_call.equity_pc_percentile`、`sentiment.market_put_call.total_pc`

### 🟢 崩跌指數：5/100 低

- 讀數：5 / 100（低）
- 一句話：分數低不代表安全：價已在年線下，這個分數量的是「壓力持續度」，不是新頂部前兆。
- 細節：成立中的症狀：SKEW ＞140 (機構搶買尾部避險)；分數 ≥ 80 的歷史命中率 11.3%（基準 9.0%）；低風險 (症狀負荷低於歷史 60%)；價已在 200MA 之下，此分數代表『壓力持續度』而非新頂部前兆
- 來源欄位：`crash_risk.score`、`crash_risk.zone`、`crash_risk.active_signals`、`crash_risk.event_study`

## 因子等級（借 Seeking Alpha 的 A+ … F 寫法）

| 類別 | 權重 | 平均分（−2…+2） | 等級 |
|---|---|---|---|
| 期權籌碼 | 16 | -0.50 | **D** |
| 量能 | 14 | +0.57 | **B** |
| 技術趨勢 | 26 | -0.81 | **D-** |
| 廣度 | 10 | +1.00 | **A** |
| 宏觀 | 10 | -0.10 | **C** |
| 情緒 | 15 | +0.20 | **C+** |
| 消息 | 6 | -1.00 | **D-** |

- 總評 **C-**（綜合分 -0.15）。對照表：A+ ≥ +1.5、A ≥ +1.0、B+ ≥ +0.6、B ≥ +0.3、C+ ≥ +0.1、C ≥ −0.1、C− ≥ −0.3、D ≥ −0.6、D− ≥ −1.0、F < −1.0。
- 這不是 Seeking Alpha 的量化評級；只是用同樣的字母等級呈現本 repo 的 24 因子評分表，讓看慣 SA 的人一眼看懂。

## 四個聲音（借 Seeking Alpha 的 Ratings Summary 寫法）

| 聲音 | 讀數 | 方向 |
|---|---|---|
| 量化評級（24 因子） | 中立 / 觀望（綜合 -0.15） | 🟡 中性 |
| 訊號驗證（10 年回測） | 沒有驗證過的買點（不開新倉） | 🟡 中性 |
| 時事 / 宏觀（36 小時） | 偏空（淨影響 -0.73） | 🔴 空 |
| 費半趨勢（SOXX） | 年線下方反彈 | 🟡 中性 |

- **四個聲音：1 空 / 3 中性 / 0 多 → 沒有任何多方聲音：不加碼、不開新倉**

## 費半（SOXX）數字

| 項目 | 值 |
|---|---|
| 收盤（2026-12-28） | $142.61（+0.60%） |
| 5 日 / 20 日 | -4.12% / +6.37% |
| 20MA / 50MA / 200MA | $138.87（+2.70%） / $145.91（-2.30%） / $163.55（-12.80%） |
| 20 日高 / 低 | $148.78 / $128.40 |
| 距 52 週高 | -34.70% |
| 走向 | 年線下方反彈（站回 20 日線，年線仍在頭上） |

- SOXL 追蹤 SOXX 單日報酬的 3 倍：費半 −1% ≈ SOXL −3%；費半在年線上方整理時，SOXL 因為複利損耗，距自己的年線可能遠得多（今天就是）。

## Seeking Alpha 觀點（SOXL / SOXX / NVDA，近 72 小時）

| 方向 | 標的・類型・時間 | 標題 |
|---|---|---|
| 中性 | NVDA・新聞・12/29 07:11 | [Jensen Huang gifts Nvidia shares to foundation started by him and his wife](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 利空 | NVDA・分析・12/29 05:22 | [Nvidia: Governance Issues And Political Scrutiny Create A Turbulent '27 (Downgrade)](https://seekingalpha.com/article/4980676-nvidia-governance-issues-and-political-scrutiny-create-a-turbulent-27-downgrade?source=feed_symbol_NVDA) |
| 中性 | SOXX・分析・12/29 04:42 | [2027 Outlook: The Market Is Pessimistic On The Wrong Side Of The AI Trade](https://seekingalpha.com/article/4980670-2027-outlook-the-market-is-pessimistic-on-the-wrong-side-of-the-ai-trade?source=feed_symbol_SOXX) |
| 利多 | NVDA・分析・12/29 04:16 | [Nvidia's Biggest Threat: When Customers Become Competitors (Rating Upgrade)](https://seekingalpha.com/article/4980664-nvidia-biggest-threat-when-customers-become-competitors-rating-upgrade?source=feed_symbol_NVDA) |
| 利多 | NVDA・分析・12/29 03:56 | [Nvidia: What 576 GPUs Could Reveal About The Future Of The AI Capex Cycle (Rating Upgrade)](https://seekingalpha.com/article/4980659-nvidia-what-576-gpus-could-reveal-about-the-future-of-the-ai-capex-cycle-upgrade?source=feed_symbol_NVDA) |
| 中性 | NVDA・新聞・12/29 02:51 | [Sovereign, agentic AI to shape technology industry in 2027, Counterpoint says](https://seekingalpha.com/symbol/NVDA/news?source=feed_symbol_NVDA) |
| 中性 | NVDA・分析・12/29 02:09 | [Nvidia: The Importance Of Having An Edge In Investing (Rating Downgrade)](https://seekingalpha.com/article/4980638-nvidia-the-importance-of-having-an-edge-in-investing-rating-downgrade?source=feed_symbol_NVDA) |
| 利多 | NVDA・分析・12/28 23:54 | [Nvidia Replaced Enron In The S&P 500 - That's Not All They Have In Common (Rating Upgrade)](https://seekingalpha.com/article/4980602-nvidia-replaced-enron-in-the-sp-500-thats-not-all-they-have-in-common?source=feed_symbol_NVDA) |

- 「新聞」= Seeking Alpha 新聞台；「分析」= 投稿作者的意見文章，方向只依標題關鍵字判斷。來源：Seeking Alpha 公開 RSS（個股 combined feed、Wall Street Breakfast、Market Outlook、Macro View）。

## 怎麼用

- 問「能不能加碼」：讀第一格。它由 `trade_plan.side` 先決定（有驗證過的買訊才是「可以加碼」），其次評級、吊燈停損、崩跌分數、VIX 期限結構。
- 問「宏觀怎麼樣」：第二格 + 08_today_news.md。
- 問「費半走向」：第三格 + 上面的 SOXX 數字；長期持有者看 `trade_plan.regime.underlying` 的年線濾網。
- 問「大戶 / Put-Call / 崩跌」：第四到六格。大戶方向是 CBOE 延遲鏈的大額權利金推估，不是 13F 或暗池資料。
- 六個儀表全部由既有欄位推導（欄位名在每個儀表的 fields）；燈號規則寫在 soxl_quant/dashboard.py；因子等級 = 24 因子評分表的 7 個類別平均分對應 A+（≥1.5）… F（＜−1.0），借用 Seeking Alpha 因子等級的呈現方式，不是 Seeking Alpha 的評級。

---
_本簡報由公開資料自動計算，僅供研究參考，不構成投資建議；SOXL 為三倍槓桿 ETF，單日波動可達 ±15%，請自行評估風險。_

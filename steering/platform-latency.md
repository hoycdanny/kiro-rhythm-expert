---
inclusion: auto
---

# 平台延遲特性

<!-- File Purpose / 本檔案用途: Platform latency characteristics - structural sources of audio and input latency, buffer size tradeoffs, Bluetooth, per-platform structural facts, latency budget table. NO concrete latency values by policy. / 平台延遲特性，涵蓋延遲的結構性來源、緩衝區取捨、抖動來源、藍牙、各平台結構性事實、延遲預算表。依政策不提供任何具體延遲數字。 -->

> **English summary**: The structural sources of audio and input latency. **This file deliberately contains no concrete latency value for any platform** — latency varies with model, OS version, audio path, and peripherals, and the spread across models routinely exceeds the value itself, so any stated average would be actively misleading as a specification. Every number appearing here is either a derivation example or marked `UNVERIFIED`. Contents: (1) the three independent chains (audio output, input, display) and the bracketed segments — Bluetooth, wireless, vsync — that vary most; plus the **critical distinction between fixed latency (fully removable by offset) and jitter (not correctable, eats directly into the judgment window)**, which sets optimization priority: shrinking buffers reduces fixed latency and helps jitter little, so if judgment is unstable, buffers are not the problem; (2) buffer size tradeoffs, derivable: buffer time is `frames / sample_rate`, but the buffer **is also the audio thread's deadline**, so any stall longer than it produces a dropout — and a dropout is worse than 10 ms of extra latency, because latency is calibratable while a dropout destroys that section's judgment outright. Managed-language GC pauses make very small buffers risky; (3) **jitter sources**, headed by per-frame input polling, whose uniform quantization gives `σ_j = a/√12` — 4.81 ms at 60 fps, forcing `W ≥ 32 ms`. This is the single most useful conclusion in the file: it ties frame rate, input handling, and judgment window together, and the fix (platform input event timestamps) is entirely under your control; (4) **Bluetooth as structural fact** — encode latency is unavoidable, transport buffers for reliability, low-latency codecs need both ends to support them, and crucially **latency can change mid-connection**, so it contributes both fixed latency and jitter, and a player reporting sudden mid-song desync may have no bug in your code; (5) per-platform structural facts for desktop, mobile, console (the TV is in the chain), browser, and arcade; (6) **platform-reported latency values are useful but not trustworthy** — they systematically underestimate in exactly the Bluetooth and external-device cases where latency is worst; (7) a latency budget table to fill per platform, where **a blank table means that platform's judgment window has no basis**; (8) this file's own boundaries.

本指引處理音訊與輸入延遲的**結構性來源**，以及各平台的結構性事實。

> ⚠️ **本檔不提供任何平台的具體延遲數字。** 延遲值隨機型、OS 版本、音訊路徑、周邊裝置變動，跨機型的變異常大於數值本身。所有出現的數字都是**推導示例**或標 `UNVERIFIED` 的量級參考，**不得直接寫進產品規格**。取得真實值的唯一方法是實測（`verification-policy.md`）。

---

## 1. 延遲的組成

三條獨立鏈路，分別對應 `audio-input-offset.md` §1 的 `A`、`I`、`D`：

```
音訊輸出鏈（A）
  應用程式混音 → 音訊緩衝區 → OS 音訊堆疊 → [藍牙編碼/傳輸/解碼]
  → DAC → 擴大 → 喇叭/耳機 → 空氣傳播

輸入鏈（I）
  物理接觸 → 感測 → 去彈跳 → 裝置韌體 → [無線傳輸]
  → OS 輸入堆疊 → 應用程式取得事件

顯示鏈（D）
  應用程式繪製 → GPU → 合成器 → [vsync 等待] → 傳輸 → 面板影像處理 → 發光
```

方括號的段落是**變異最大**的部分——它們的有無會讓同一款遊戲在不同裝置上的延遲差好幾倍。

### 1.1 固定延遲與抖動要分開看（關鍵區分）

| | 可否用 offset 校正 | 對判定窗的影響 |
|---|-----------------|--------------|
| **固定延遲** | 可以完全消除 | 無（校正後就不影響） |
| **抖動** | **不能** | 直接吃掉判定窗（`timing-windows.md` §4） |

這個區分決定了優化的優先順序：**縮小緩衝區主要是在減少固定延遲，對抖動幫助有限**。若你的問題是判定不穩，縮緩衝區不會解決，要找的是抖動來源（§3）。

固定延遲仍然值得減少，但理由是**體感反應性**（按下到聽到判定音的延遲），不是判定公平性。

---

## 2. 緩衝區大小的取捨（`HIGH`——可自行驗算）

### 2.1 緩衝區貢獻的延遲

```
單一緩衝區的時間 = buffer_frames / sample_rate

@ 48 kHz：
   256 frames →  5.33 ms
   512 frames → 10.67 ms
  1024 frames → 21.33 ms
  2048 frames → 42.67 ms

實際延遲通常是這個值的 1～2 倍以上（多重緩衝在途）
```

### 2.2 緩衝區同時是音訊執行緒的截止時間

這是取捨的真正代價，常被忽略：

```
緩衝區 256 frames @ 48 kHz → 音訊回呼必須在 5.33 ms 內產生 5.33 ms 的音訊

任何超過 5.33 ms 的停頓 → 必定產生斷音（dropout）
  - GC 停頓 10 ms → 斷音
  - 主執行緒鎖住音訊資料 → 斷音
  - 排程延遲 → 斷音
```

**所以緩衝區大小不是「愈小愈好」，它同時設定了你的音訊執行緒的即時性要求。** 決策依據：

```
1. 先確認音訊執行緒的最壞情況執行時間（含 GC、鎖競爭）
2. 緩衝區 ≥ 該時間的 2～3 倍
3. 剩下的延遲交給 offset 校正處理（它是固定延遲，可校正）
```

托管語言（C#、TypeScript）的 GC 停頓使極小緩衝區風險偏高。**斷音對節奏遊戲比多 10 ms 延遲糟得多**——延遲可校正，斷音會直接毀掉那一段的判定。

### 2.3 音訊資料不要與主執行緒共用鎖

音訊回呼被主執行緒的鎖擋住就會斷音。譜面資料、判定佇列若在兩邊共用，要用無鎖結構或雙緩衝。這是實作細節，交給對應引擎 agent，但**設計階段就要把它列為需求**，否則後期改架構代價很高。

---

## 3. 抖動的主要來源

### 3.1 逐幀輪詢輸入（最大且最容易修的來源，`HIGH`）

若輸入只在每幀輪詢一次，事件的實際發生時間被量化到幀邊界，誤差是 0 到一個幀間隔的均勻分佈：

```
均勻分佈 U(0, a) 的標準差 = a / √12

60 fps：a = 16.67 ms → σ_j = 16.67 / 3.464 = 4.81 ms
120 fps：a = 8.33 ms → σ_j = 8.33 / 3.464 = 2.41 ms
30 fps：a = 33.3 ms → σ_j = 33.3 / 3.464 = 9.62 ms
```

代入判定窗規則 `σ_j ≤ 0.15 × W`（`timing-windows.md` §4.5）：

```
60 fps 逐幀輪詢 → W ≥ 4.81 / 0.15 = 32 ms
120 fps 逐幀輪詢 → W ≥ 2.41 / 0.15 = 16 ms
30 fps 逐幀輪詢 → W ≥ 9.62 / 0.15 = 64 ms
```

**結論（重要）：在 60 fps 逐幀輪詢輸入的遊戲，Perfect 窗不可能公平地窄於 ±32 ms。** 想要更窄的窗，只有兩條路：

1. **用平台提供的輸入事件時間戳**（`rhythm-general.md` §5）——這會直接消除這個抖動來源，是首選
2. 提高幀率（線性改善，但成本高且不一定可控）

這個推導是本 Power 最實用的單一結論之一：它把「幀率」「輸入處理方式」「判定窗」三件看似無關的事綁在一起，而且完全可驗算。

### 3.2 其他抖動來源

| 來源 | 特性 | 應對 |
|------|------|------|
| OS 排程變異 | 隨負載變動 | 提高音訊／輸入執行緒優先權（平台允許時） |
| 無線輸入裝置 | 傳輸間隔 + 重傳 | 實測；有線作為對照 |
| 藍牙音訊 | 見 §4——可能**曲中改變** | 偵測並警告；放寬窗 |
| 掉幀 | 逐幀輪詢時抖動暴增 | 用事件時間戳（§3.1）即可免疫 |
| 觸控手勢辨識 | 系統可能等待判斷是點擊還是滑動 | 實測；若平台可關閉手勢辨識則關閉 |
| 動態頻率調節／省電模式 | 低電量時延遲上升 | 實測時涵蓋低電量情境 |

---

## 4. 藍牙音訊（結構性事實）

以下是**結構性的**（`HIGH`——來自協定設計的必然結果），具體毫秒數 `UNVERIFIED`：

1. **編碼延遲不可避免。** 藍牙音訊必須把 PCM 壓縮成封包，編碼以區塊為單位，必須先累積一個區塊才能編碼
2. **傳輸為了可靠性而緩衝。** 藍牙在 2.4 GHz 的擁擠頻段運作，靠重傳保證音質，重傳需要接收端有足夠緩衝
3. **接收端解碼再緩衝。** 耳機端也有自己的緩衝
4. **不同編解碼器的延遲差異大**，且**低延遲編解碼器需要兩端都支援**——手機支援不代表耳機支援，實際使用哪一種需查詢連線後的協商結果
5. **延遲可能在連線期間改變。** 干擾變強時緩衝會加深——這代表藍牙延遲**同時貢獻固定延遲與抖動**，而且抖動可能在一首曲子中間變化

第 5 點是最容易誤診的：玩家回報「玩到一半突然不同步」，而遊戲程式沒有任何問題。

**實務建議：**

```
1. 偵測到輸出裝置為藍牙時，明確告知玩家「無線音訊延遲較高且不穩定，建議使用有線」
2. 為藍牙輸出保留獨立的 offset profile（audio-input-offset.md §5.1）
3. 若有排行榜，考慮不把藍牙輸出的成績納入共同排行，或在成績上標記
4. 不要假設藍牙延遲是常數——它不是
```

第 3 點在競技型遊戲值得認真考慮：藍牙玩家的抖動可能大到讓判定窗規則（`timing-windows.md` §4.5）無法滿足，此時同榜比較不公平。

---

## 5. 各平台的結構性事實

**具體數字一律 `UNVERIFIED`，各平台音訊 API 的名稱與行為以官方文件為權威**（見 `POWER.md` 參考資料）。

### 5.1 桌面（PC／Mac）

- 音訊路徑相對短，且使用者常用有線耳機 → 延遲與抖動通常是各平台中最好的
- 但**音訊 API 的模式選擇會顯著改變延遲**（共享模式經過系統混音、獨佔模式繞過）——查證你的引擎使用哪一種，以及是否可設定
- 玩家硬體變異極大（內建音效、USB 音效卡、藍牙、HDMI 到螢幕喇叭）→ **per-device profile 是必要的，不是加分項**
- 幀率通常較高 → §3.1 的抖動較小

### 5.2 行動裝置（iOS／Android）

- **音訊路徑結構性地比桌面長**（更多層抽象、更保守的緩衝策略）
- 兩個平台都有**低延遲音訊路徑，但需要特定的 API 使用方式與緩衝區設定才會生效**；部分裝置根本不支援。查證方式：官方音訊文件中關於低延遲路徑的啟用條件與裝置能力查詢
- 觸控輸入額外增加取樣與手勢辨識的延遲
- **Android 的機型變異極大**，用「Android 的平均延遲」做規格會失敗——變異大於平均值本身
- 常見使用情境是藍牙耳機（§4），使問題複合

### 5.3 主機

- 硬體受控 → **同型主機之間的變異小**，這是主機平台最大的優勢
- 但**電視在鏈路上**：面板影像處理可能加入大量顯示延遲，遊戲模式可關掉部分處理。音訊可能走 HDMI／eARC 到電視或音響，各有各的延遲
- 音訊與影像可能經由不同路徑到不同裝置 → 玩家端的 A/V 不同步，遊戲只能靠 offset 讓玩家自己校
- 無線控制器是標準配備 → 輸入延遲比有線高
- **必須提供校正流程**：主機玩家的電視／音響組合是你完全無法預測的

### 5.4 瀏覽器

- 多一層瀏覽器音訊實作
- Web Audio API 有回報延遲的屬性（`baseLatency`、`outputLatency`——**以規格文件確認名稱與可用性**），可當初始估計（但見 §6）
- 背景分頁節流會影響計時 → 失焦時必須暫停並重新錨定（`rhythm-general.md` §3.3）
- 各瀏覽器與各版本行為不同，變異接近行動裝置的量級

### 5.5 街機／自製硬體

- 整條鏈路自有 → 可以做到最低延遲與最小抖動，也是唯一能可靠支援極窄判定窗的環境
- 代價是你要自己負責整條鏈路的驗證

---

## 6. 平台回報的延遲值：可用但不可信

若平台提供「目前的輸出延遲」查詢，它是**很好的初始估計**，但不能當最終值：

```
回報值通常涵蓋：應用程式緩衝 + OS 音訊堆疊
回報值通常不含：藍牙傳輸與解碼、外部裝置的 DSP、擴大與喇叭、電視的音訊處理
```

也就是說，**回報值在有線直連時可能相當準，在藍牙或電視情境下會系統性低估**——而那正是延遲最大的情境。

正確用法：

```
1. 用回報值當校正流程的預設起點（減少玩家的調整幅度）
2. 一定要提供實際校正（audio-input-offset.md §3）
3. 量測「回報值」與「實測值」的差，作為該裝置類別的補償常數
   （量測方法見 verification-policy.md §2）
```

---

## 7. 延遲預算表（每個支援平台各填一份）

實測後填這張表，它會直接決定該平台的判定窗：

| 項目 | 值 | 來源 |
|------|---|------|
| `A`（音訊輸出延遲） | | 迴路量測（`verification-policy.md` §2.2） |
| `I`（輸入延遲） | | 由 `judgeOffset − A` 推得 |
| `D`（顯示延遲） | | 由 `A − audioOffset` 推得 |
| `σ_j`（抖動標準差） | | 重複量測 n ≥ 30（`verification-policy.md` §3） |
| 最大偏差 | | 同上，記錄尾部 |
| **`W_min = σ_j / 0.15`** | | 推導（`timing-windows.md` §4.5） |
| 是否納入共同排行榜 | | 由 `W_min` 與實際採用的 `W` 比較決定 |

**表格空白就代表該平台的判定窗還沒有依據。** 在填完之前給出的任何判定窗數字都是猜的。

---

## 8. 本檔的能力邊界

- **不提供任何平台的延遲數字。** 只提供結構性事實、推導方法與量測需求
- **不覆寫引擎或平台官方文件。** 音訊 API 的名稱、參數、行為以官方文件為權威；本 Power 未實測任何引擎
- **不判斷特定機型是否適合。** 需要實測，且機型組合是無窮的
- **無法讓抖動變小。** 抖動來自硬體與 OS；本 Power 能做的是（a）指出可控的抖動來源（§3.1 是最大的一個）、（b）在抖動已知時算出公平的判定窗

---
inclusion: auto
---

# 節奏遊戲基準原則

<!-- File Purpose / 本檔案用途: Baseline principles and timeline architecture - where game time comes from. Drift derivations, anchor-plus-interpolation, re-anchoring triggers, symptom-to-root-cause table. / 節奏遊戲基準原則與時間軸架構，涵蓋漂移推導、錨點內插、重新錨定時機、症狀對根因對照表。 -->

> **English summary**: Defines the foundation everything else rests on: **where game time comes from**. Read this for any timing-architecture question. Contents: (1) five baseline principles; (2) why the audio timeline is the only source of truth, with three independent drift sources quantified — per-frame estimation error (0.1 ms/frame at 60 fps reaches ~1.08 s over 3 minutes), an assumed frame rate that differs from actual (treating 59.94 Hz as 60 Hz drifts ~180 ms over 3 minutes), and float32 accumulation rounding; (3) the two-independent-clocks argument, showing that keeping 3-minute drift under ±10 ms requires 56 ppm relative accuracy, which consumer oscillators do not guarantee; (4) **why offset calibration cannot fix drift** — offset is a constant, drift is a function of time, and the symptom descriptions differ diagnostically; (5) the **anchor-plus-interpolation architecture** with pseudocode, whose error is bounded at ~0.021 ms because the authoritative value resets it every buffer — structurally different from unbounded accumulation, not merely better; (6) the complete list of situations requiring re-anchoring; (7) why scheduling audio on frame boundaries quantizes to ±8.3 ms at 60 fps; (8) a symptom-to-root-cause table; (9) input event timestamps, where using frame time adds a uniform 0–16.7 ms error at 60 fps whose random component becomes jitter that offset cannot absorb.

本指引定義節奏遊戲最底層的一件事：**遊戲時間從哪裡來**。其他所有指引都建立在這之上——判定窗（`timing-windows.md`）、offset 校正（`audio-input-offset.md`）、譜面時間（`beatmap-authoring.md`）全部假設你已經有一條可信的權威時間軸。若時間軸是錯的，調整那些參數只是在補救錯誤的基礎。

---

## 1. 五條基準原則

| # | 原則 | 若違反的後果 |
|---|------|------------|
| 1 | **音訊播放位置是唯一權威時間** | 譜面在長曲後段整體偏移，且無法用 offset 修正 |
| 2 | **不累加時間，只查詢時間** | 誤差隨曲長線性增長（§2.2） |
| 3 | **時間單位一律用秒或毫秒的浮點／整數，不用 frame** | frame 數在變動幀率下不是時間 |
| 4 | **譜面存 beat + tempo map，執行期才換算成秒** | 改 BPM 或 offset 要重算整份譜面（`beatmap-authoring.md` §1） |
| 5 | **判定用的時間與呈現用的時間是兩條，各有各的 offset** | 見 `audio-input-offset.md` §2 |

---

## 2. 音訊時間軸才是唯一真相

### 2.1 為什麼不能用遊戲主迴圈計時

音訊硬體有自己的時鐘（DAC 的取樣時鐘），遊戲主迴圈有自己的節奏（vsync 或 CPU 排程）。**這是兩個獨立的時鐘源，沒有任何機制保證它們同速。**

音樂一旦開始播放，它的推進速度就由音訊時鐘決定，遊戲無法干預。所以只有一個選擇：**遊戲去對齊音訊，而不是反過來**。

### 2.2 累加式計時的誤差量級（`HIGH`——可自行驗算）

任何形式的 `elapsed += deltaTime` 都會累積誤差。誤差有三個獨立來源，量級差很多：

**來源一：每幀的估計誤差累積**

```
drift(t) = per_frame_error × fps × t

per_frame_error = 0.1 ms, fps = 60, t = 180 s（3 分鐘）
  = 0.1 ms × 60 × 180
  = 1,080 ms ≈ 1.08 秒
```

每幀只差 **0.1 毫秒**——遠低於任何人能感知的量——3 分鐘後就是 **1 秒**。這是任何 Perfect 判定窗（通常 ±20 ms 上下）的 50 倍以上。**這就是「開頭對得上、副歌開始怪、結尾完全跑掉」的標準病徵。**

**來源二：假設的幀率與實際不符（最容易中招）**

若程式假設 60 Hz 但顯示實際是 59.94 Hz：

```
假設幀時間 = 1/60     = 16.6667 ms
實際幀時間 = 1/59.94  = 16.6833 ms
每幀誤差   = 0.0167 ms
180 秒的幀數 = 59.94 × 180 = 10,789 幀
累積漂移 = 10,789 × 0.0167 ms ≈ 180 ms
```

180 ms 的漂移，比多數遊戲的 Good 判定窗還寬——曲末幾乎全 miss。而這只是把 59.94 當成 60 而已。

**來源三：float32 累加的捨入誤差**

用單精度浮點累加時間會有 ULP（最小可表示間隔）問題：

```
float32 有效位數 24 bit（23 顯式 + 1 隱含），值在 [2^e, 2^(e+1)) 時 ULP = 2^(e−23)
t ∈ [128, 256) 秒 → e = 7，ULP = 2^(7−23) = 2^-16 ≈ 1.526e-5 s = 0.0153 ms
每次加法的最大捨入 = ULP/2 ≈ 0.0076 ms
3 分鐘約 10,800 次加法：
  隨機遊走期望 ≈ √10,800 × 0.0044 ms ≈ 0.46 ms（多半無害）
  系統性偏誤最壞 ≈ 10,800 × 0.0076 ms ≈ 82 ms（有害）
```

實際落在兩者之間，取決於數值分佈。**結論：float32 累加是次要問題（用 double 就大致解決），但它證明了累加本身是脆弱的架構**——真正致命的是來源一與來源二，換成 double 也救不了。

### 2.3 兩個獨立時鐘的相對誤差下限（`HIGH` 推導 + `UNVERIFIED` 硬體規格）

就算你的累加完美無誤，兩個時鐘的物理速率也不同。要讓 3 分鐘曲子的漂移控制在 ±10 ms 內，需要的相對精度是：

```
允許相對誤差 = 10 ms / 180,000 ms = 5.6e-5 = 56 ppm
```

消費級石英振盪器的頻率容差常見在 **±20～±100 ppm** 的量級（`UNVERIFIED`——這是硬體規格範疇，實際值看料件）。若你的裝置落在 100 ppm，光是時鐘速率差就會產生 `100e-6 × 180,000 ms = 18 ms` 的漂移，超過允許值。

**這是「為什麼一定要查詢音訊位置，而不是自己數時間」的物理理由：**你無法用任何軟體技巧讓遊戲時鐘追上音訊時鐘，只能持續向音訊時鐘問「現在播到哪」。

### 2.4 offset 校正救不了漂移

這點必須講清楚，因為很多人以為 offset 可以補：

| 問題 | 特徵 | 能不能用 offset 修 |
|------|------|------------------|
| 固定延遲 | 全曲偏移量相同 | **可以**，這正是 offset 的用途 |
| 漂移 | 偏移量隨時間增長 | **不行**，offset 是常數，漂移是時間函數 |

玩家的症狀描述可以直接分類根因：「整首都偏早／偏晚」→ offset 問題；「開頭還好，愈後面愈糟」→ 時間軸架構問題。**先問這一句，可以省下大量無效的 offset 調整。**

---

## 3. 正確的時間軸架構

### 3.1 為什麼不能直接用原始查詢值

音訊播放位置通常**每個緩衝區才更新一次**，不是連續的。原始查詢值是階梯狀的：

```
緩衝區 1024 frames @ 48 kHz → 1024 / 48000 = 21.33 ms 一階
```

21.33 ms 的階梯比 Perfect 判定窗還寬。直接拿它判定，等於引入了最多一個緩衝區長度的誤差；直接拿它畫面，note 會一格一格跳。

### 3.2 錨點 + 內插（推薦架構，`HIGH` 誤差界限）

做法：**用音訊位置當錨點，用系統高解析度時鐘在錨點之間內插，每次音訊位置更新就重新錨定。**

```
# 每幀
raw = audio_playback_position()          # 階梯狀，權威
now = high_resolution_wall_clock()       # 連續，不權威

if raw != last_raw:                      # 音訊時鐘前進了 → 重新錨定
    anchor_audio = raw
    anchor_wall  = now
    last_raw     = raw

songTime = anchor_audio + (now - anchor_wall)
songTime = max(songTime, last_songTime)  # 單調性保護，禁止時間倒退
last_songTime = songTime
```

**為什麼這樣是安全的（這是關鍵差異）：** 內插只在兩個錨點之間有效，最長就是一個緩衝區的時間。誤差有上界：

```
內插期間最長 = 21.33 ms
即使 wall clock 相對誤差高達 1,000 ppm：
  誤差 = 1000e-6 × 21.33 ms = 0.021 ms
```

**0.021 ms，完全無害。** 累加會漂移是因為誤差沒有上界；內插不會漂移是因為每 21 ms 就被權威值歸零。這不是「同一件事的較好版本」，而是結構上不同的東西。

### 3.3 必須重新錨定的時機

- 音訊位置查詢值改變（正常情況，每緩衝區一次）
- 暫停／恢復
- Seek（練習模式跳段、重試）
- 播放速率變更（0.75× 練習速度）
- 音訊輸出裝置變更（見 `platform-latency.md` §5——此時 offset 也要換 profile）
- 應用程式失焦／恢復（多數平台會暫停或改變音訊路徑）

漏掉任何一項，songTime 會在該事件後跳掉或凍結。

### 3.4 排程音效不要靠幀（`HIGH`）

若遊戲需要在拍點播音效（節拍器、keysound、判定音），**不要在遊戲迴圈裡「時間到了就播」**——那會被幀率量化：

```
60 fps → 播放時機誤差 ±8.3 ms（半個幀間隔）
30 fps → ±16.7 ms
```

正確做法是用音訊 API 自己的排程能力，帶一段 lookahead（例如提前 100 ms 把接下來的音效排入音訊時間軸）。各引擎的排程 API 名稱與精度**以該引擎官方文件為權威**（見 `POWER.md` 參考資料）。

### 3.5 判定與呈現分成兩條時間

`songTime` 是權威時間，但**判定和畫面各要套不同的 offset**：

```
t_judge  = songTime_at_input_event - audioOffset - inputOffset
t_visual = songTime_now            - audioOffset
```

原因與推導見 `audio-input-offset.md` §2。這裡只強調架構上的要求：**兩者不能共用同一個修正值**。

---

## 4. 症狀 → 根因對照表

排查時先用這張表定位，不要一開始就調參數。

| 玩家／測試回報 | 最可能根因 | 先查哪裡 |
|--------------|-----------|---------|
| 開頭正常，愈後面愈不同步 | 累加式計時，或整數 BPM 對非整數曲 | 本檔 §2.2、`beatmap-authoring.md` §2 |
| 整首都偏晚（要提前按才 Perfect） | audio offset 未校正 | `audio-input-offset.md` §3 |
| 藍牙耳機時特別糟，有線正常 | audio offset 需 per-device profile | `platform-latency.md` §2、§5 |
| 看畫面打得準，閉眼聽音打不準（或反之） | 只有單一 offset 參數 | `audio-input-offset.md` §2 |
| note 移動一格一格跳 | 直接用原始音訊位置，未內插 | 本檔 §3.2 |
| 同一份譜面在手機上分數明顯較低 | 判定窗窄於該平台抖動 | `timing-windows.md` §4 |
| 明明按到卻判 miss，且沒有規律 | 抖動過大，或輸入事件時間戳取自處理時而非發生時 | `timing-windows.md` §4、`platform-latency.md` §3 |
| 重試後第一個 note 判定異常 | seek／重新播放未重新錨定 | 本檔 §3.3 |
| 校正過但還是不準，且每次校正結果差很多 | 校正取平均值或取樣數不足 | `audio-input-offset.md` §4 |

---

## 5. 輸入事件時間戳（容易被忽略的一項）

判定用的不是「遊戲處理這個輸入的時間」，而是「輸入實際發生的時間」。若平台提供輸入事件的時間戳，**用它**，不要用發現該事件的那一幀的時間。

```
用幀時間當輸入時間 → 額外引入 0 ～ 一個幀間隔的誤差
60 fps → 0 ～ 16.7 ms，均勻分佈，平均 8.3 ms 偏晚
```

這 8.3 ms 的平均偏差會被 offset 校正吸收掉（因為它是固定偏差），**但那 ±8.3 ms 的隨機部分不會**——它直接變成抖動，吃掉判定窗（`timing-windows.md` §4）。在 30 fps 或掉幀時更嚴重。

平台是否提供輸入時間戳、精度多少，**以平台與引擎官方文件為權威**。若不提供，就把這一項當成抖動來源計入預算，並在 `verification-policy.md` 的量測中一併驗證。

---
inclusion: auto
---

# 譜面設計

<!-- File Purpose / 本檔案用途: Beatmap authoring - storing beat index plus tempo map instead of absolute milliseconds, BPM precision, density curves, readability, UGC validation gates. / 譜面設計，涵蓋 note 時間表示、BPM 精度、tempo map、與音樂結構的對應、可讀性、UGC 驗證閘門。 -->

> **English summary**: Beatmap data representation and design principles. Contents: (1) **store beat index plus a tempo map, never absolute milliseconds** — a table shows which edits force recomputing the whole file, the painful one being BPM correction, which is nearly certain to happen and destroys already-aligned work; variable tempo cannot be expressed at all in absolute times; (2) **BPM precision, the top cause of "lines up at the start, drifts by the end"** — 128.64 BPM recorded as 128 is a 0.50% error drifting ~896 ms over 3 minutes, symptomatically identical to accumulated-`deltaTime` drift, so check both. Keeping 3-minute drift under 10 ms needs `ε ≤ 5.6e-5`, i.e. **BPM to three decimal places**. Obtain it by inverting from two onsets spanning as much of the song as possible: precision improves linearly with span, so a 240-second span gives 42 ppm while a 10-second span gives 1,000 ppm and 180 ms of drift. Also distinguishes `songOffset` (a chart property) from the player's `audioOffset` (a device property) — mixing them makes charts unshareable; (3) tempo maps: conversion must accumulate segment by segment, with legality conditions and a note that `bpm ≤ 0` produces `NaN` whose symptoms appear far from the cause. For gradual tempo changes, stepped approximation is safe because local error is bounded and does not accumulate — the same principle as anchor interpolation; (4) matching musical structure: **every note needs an audible anchor**, or the game becomes a memory test rather than a rhythm game; density should follow arrangement energy with recovery windows after peaks; plan target NPS per section; (5) **ten UGC validation gates**, each derived from a constraint stated elsewhere rather than chosen by taste; (6) readability: scroll speed should scale with NPS, and pattern transitions cost more than density alone; (7) a checklist.

本指引處理譜面（beatmap／chart）的資料表示與設計原則：note 時間該怎麼存、BPM 精度為什麼是同步問題的常見根因、密度曲線與音樂結構的對應、可讀性，以及 UGC 譜面的自動化驗證閘門。

難度的量化指標在 `difficulty-tiers.md`；判定窗對密度的約束在 `timing-windows.md` §5。

---

## 1. note 時間必須存 beat，不是毫秒（`HIGH`）

### 1.1 表示方式

```
譜面檔存：
  songOffset       # 第 0 拍對應音訊檔的哪個秒數
  tempoMap[]       # 每段的起始拍與 BPM
  notes[]          # { beat, lane, type, durationBeats }

執行期換算一次成秒，之後判定與呈現都用秒。
```

定速曲的換算：

```
sec_per_beat = 60 / BPM
t_note = songOffset + beat_index × 60 / BPM
```

### 1.2 為什麼不能存絕對毫秒

存絕對毫秒的譜面，以下每一種修改都要重算整份檔案：

| 修改 | 存 beat | 存絕對毫秒 |
|------|---------|-----------|
| 調整 songOffset（發現音訊開頭有靜音） | 改一個數字 | 全部 note 平移，且無法還原原始意圖 |
| 修正 BPM（發現原本記錯） | 改一個數字 | 全部重算，且**已經對齊的 note 會被破壞** |
| 換不同 mastering 的同一首曲子 | 改 offset | 幾乎等於重做 |
| 表達變速 | tempoMap 加一段 | **無法正確表達**（見 §3） |
| 譜面編輯器顯示小節線 | 直接由 beat 得出 | 要反推，且 BPM 有誤時反推也錯 |

第三列是實務上最痛的：修 BPM 這件事幾乎必然會發生（§2），而存絕對毫秒時修 BPM 會摧毀既有工作。

---

## 2. BPM 精度：「開頭對、結尾跑掉」的頭號原因（`HIGH`）

### 2.1 誤差量級

BPM 的相對誤差直接變成時間的相對誤差：

```
drift(t) = ε × t        # ε = BPM 相對誤差

真實 128.64 BPM，譜面記成 128：
ε = 0.64 / 128.64 = 0.004975 ≈ 0.50%
3 分鐘（180 秒）的漂移 = 0.004975 × 180,000 ms ≈ 896 ms
```

**約 900 ms。** 這和用 `deltaTime` 累加造成的漂移（`rhythm-general.md` §2.2）在症狀上完全一樣——開頭正常、愈後面愈糟。所以排查時這兩個要一起檢查，不要確認了時間軸架構正確就以為問題不在漂移。

反推可容忍的 BPM 誤差：

```
要讓 3 分鐘曲子的漂移 ≤ 10 ms：
ε ≤ 10 / 180,000 = 5.6e-5 = 0.0056%
BPM = 128 時，允許誤差 = 128 × 5.6e-5 = 0.0071 BPM
```

**也就是說 BPM 需要精確到小數第三位。** 從網路上抄一個整數 BPM，或用「敲擊測 BPM」的工具測幾拍，都達不到這個精度。

### 2.2 怎麼取得足夠精確的 BPM（`HIGH`）

不要測幾拍取平均，要**用相隔很遠的兩個 onset 反推**：

```
BPM = 60 × (兩點間的拍數) / (兩點間的秒數)

在音訊編輯器中標定第 0 拍與第 512 拍：
  t0 = 0.482 s, t1 = 240.482 s，間隔 240.000 s，512 拍
  BPM = 60 × 512 / 240.000 = 128.000
```

這個方法的精度隨標定跨度線性改善：

```
若 t0、t1 各有 ±5 ms 的標定誤差（合計 10 ms），跨度 240 秒：
ε = 10 / 240,000 = 4.2e-5 = 42 ppm
3 分鐘曲子的漂移 = 42e-6 × 180,000 = 7.5 ms   ← 在可接受範圍
```

若只用跨度 10 秒的兩點標定，同樣 ±10 ms 的誤差會放大 24 倍，`ε = 1,000 ppm`，3 分鐘漂移 180 ms——完全不可用。

**規則：標定跨度愈長愈好，盡量橫跨整首曲子。** 這是唯一能同時取得高精度 BPM 與驗證「曲末對得上」的做法。

### 2.3 songOffset 與 audio offset 是不同的東西

容易混淆，明確區分：

| | 屬性 | 誰決定 | 存在哪 |
|---|------|-------|-------|
| `songOffset` | 譜面第 0 拍在音訊檔的位置 | 譜面作者，每首曲子一個值 | 譜面檔 |
| `audioOffset` | 玩家裝置的音訊視覺延遲 | 玩家校正，每套裝置一個值 | 玩家設定（`audio-input-offset.md` §5） |

把玩家的 `audioOffset` 混進 `songOffset` 會導致譜面檔隨玩家裝置而異，無法分享。這在 UGC 場景會直接壞掉。

---

## 3. tempo map 與變速曲

### 3.1 換算必須逐段累加（`HIGH`）

變速曲**不能用單一 BPM 反推**，必須逐段累加：

```
t(target_beat):
    t = songOffset
    for i in tempo_segments:
        seg_start = segment[i].beat
        seg_end   = segment[i+1].beat  if exists else target_beat
        span      = min(target_beat, seg_end) − seg_start
        if span <= 0: break
        t += span × 60 / segment[i].bpm
    return t
```

實作要注意：這是 `O(段數)` 的查詢。譜面載入時**預先算出每段起始的累積秒數**，之後每個 note 只需一次段內插值——否則變速密集的譜面在載入時會有明顯延遲。

### 3.2 tempo map 的合法性條件

```
- 段落依 beat 嚴格遞增，不重疊、不留空隙
- 第一段的起始 beat 必須 ≤ 譜面第一個 note 的 beat
- 所有 BPM > 0（BPM = 0 或負值會讓換算發散）
- 最後一段延伸至譜面結束
```

這些是 UGC 驗證的必檢項（§5）。BPM ≤ 0 特別要擋——它不會立刻爆，而是產生 NaN 或無限大的 note 時間，症狀出現在很遠的地方。

### 3.3 漸變速度（gradual tempo change）

若曲子有連續加速，用「多段小台階」近似即可，但要算出台階造成的誤差：

```
線性加速 120 → 140 BPM 歷時 8 秒，用 N 段等分近似
每段的 BPM 誤差最大 = (140−120) / (2N)
N = 8 → 最大 1.25 BPM 誤差，佔約 0.96%
   → 但每段僅 1 秒，段內漂移 = 0.0096 × 1,000 ms ≈ 10 ms
   → 且誤差不累積（每段起點由前段精確累加得出）
```

關鍵在最後一行：**只要每段的起始時間是精確累加來的，段內的近似誤差不會累積到後面。** 這和 `rhythm-general.md` §3.2 的錨點內插是同一個原理——有界的局部誤差是安全的，無界的累積誤差才致命。

---

## 4. 與音樂結構的對應

### 4.1 每個 note 都要有可聽見的錨點

**最常見的譜面設計失敗：note 對應不到任何聽得見的音樂事件。**

後果不是「不好玩」這麼模糊的事，而是機制上的轉變：玩家無法從音樂預測那個 note 何時該按，只能**背下來**。節奏遊戲變成記憶遊戲——第一次遊玩必定失敗，且失敗原因無法從音樂中理解。

檢查方法：把譜面的 note 時間疊在音訊波形／頻譜上，逐一確認每個 note 位置有對應的 onset（打擊、音符起始、人聲切入）。找不到錨點的 note 要刪除或移到有錨點的位置。

例外：刻意的「填充」設計（例如以固定 1/8 拍節奏對應持續的低音）可以接受，但那本身是一個可預期的規律，玩家仍能從音樂推導。**不可預期又沒有錨點的 note 才是問題。**

### 4.2 密度跟隨編曲能量

```
intro      低密度，建立節奏感
verse      中低密度
build-up   密度遞增（讓玩家預期到高潮）
chorus/drop 峰值密度
breakdown  明顯回落（恢復窗口）
outro      收束
```

這是設計慣例（`MEDIUM`），理由是密度曲線若與音樂能量脫節，玩家的體感是「這譜面在跟另一首歌打」。

**峰值後要有恢復窗口**：連續高密度而不留空隙，玩家的失誤來自體力而非技術。建議峰值後至少 1 個小節明顯降密度（`MEDIUM`——具體長度依難度與受眾調整）。

### 4.3 量化的密度規劃

每個段落給一個目標 NPS 範圍，而不是逐 note 憑感覺：

```
段落表（設計階段就寫出來）：
  intro     bars 1-8    目標 NPS 1.0-1.5
  verse     bars 9-24   目標 NPS 2.0-3.0
  build     bars 25-32  目標 NPS 3.0-5.0（遞增）
  chorus    bars 33-48  目標 NPS 5.0-6.5
  break     bars 49-56  目標 NPS 1.5-2.5
```

完成後用 `difficulty-tiers.md` §1、§2 的指標驗算實際值是否落在計畫內，以及峰值是否超出該難度帶。

---

## 5. UGC 譜面的驗證閘門

開放玩家自製譜面時，必須有自動化驗證——否則會出現物理上打不出來、或與音訊長度不符的譜面。以下閘門**全部可從其他指引的約束推導出來**，不是憑感覺訂的：

| # | 檢查 | 依據 | 失敗處理 |
|---|------|------|---------|
| 1 | 同 lane 相鄰 note 間隔 ≥ `2 × W_miss` | `timing-windows.md` §5 | 拒絕（判定歧義） |
| 2 | 同 lane 相鄰 note 間隔 ≥ 生理下限 | `difficulty-tiers.md` §4 | 警告（可能無法打出） |
| 3 | 同時 note 數 ≤ 可用輸入數 | 硬體限制 | 拒絕 |
| 4 | 最後一個 note（含長按結束）在音訊長度內 | 音訊解碼長度 | 拒絕 |
| 5 | tempo map 合法（§3.2 全部條件） | §3.2 | 拒絕 |
| 6 | 同 lane note 時間嚴格遞增、無重複 | 資料完整性 | 拒絕 |
| 7 | 長按 end > start，且長度 > 釋放窗 | `timing-windows.md` §8.1 | 拒絕 |
| 8 | 無負時間 note（beat 換算後 < 0） | 音訊起點 | 拒絕 |
| 9 | 整體 NPS 與 peak NPS 落在宣告難度帶內 | `difficulty-tiers.md` §5 | 警告 + 建議改標難度 |
| 10 | 曲末同步檢查（最後 note 對得上音訊） | `verification-policy.md` §5 | 警告（可能 BPM 有誤） |

**閘門 1 是最容易被忽略卻最必要的**：它不是品味問題，違反時判定行為未定義。

閘門 9 建議用「警告 + 自動建議難度」而非拒絕——難度標錯是內容問題，不是資料錯誤，強制拒絕會讓作者無法上傳實驗性譜面。

---

## 6. 可讀性

### 6.1 捲動速度應隨密度調整（`HIGH`）

玩家看得見的 note 數量：

```
notes_on_screen = NPS × T_read
T_read = 可視距離 / 捲動速度
```

固定捲動速度下，NPS 從 3 變成 9 時螢幕上的 note 數也變成三倍：

```
T_read = 1.5 s
NPS = 3 → 螢幕上 4.5 個 note（清楚）
NPS = 9 → 螢幕上 13.5 個 note（擁擠，難以分辨哪個先到）
```

要維持固定的螢幕 note 數，`T_read` 需與 NPS 成反比，也就是**捲動速度與 NPS 成正比**。

這是為什麼多數節奏遊戲把捲動速度開放給玩家調整：不同難度的 NPS 差好幾倍，單一速度不可能同時適合。**若你的遊戲只有固定速度，高難度譜面必然擁擠。**

### 6.2 模式轉換的成本

玩家讀譜的成本主要來自**模式改變**，不是密度本身。同樣 6 NPS，持續的規律交替比每兩拍換一種模式容易得多。

具體建議（`MEDIUM`）：

- 不要在同一拍同時做「密度躍升」與「模式切換」——兩件事各自都要反應時間，疊在一起會造成必失誤
- 新模式第一次出現時給低密度版本，之後再加密度（教學梯度）
- 模式維持至少 1 個小節再換，讓玩家有時間進入

### 6.3 長按與同時 note 疊加

長按進行中疊加其他 note 是難度來源，但要注意：長按期間手指被佔用，實際可用的輸入數減少。驗證閘門 3（§5）應把「進行中的長按」計入已佔用輸入，否則會產生需要三隻手指在兩指可及範圍內的譜面。

---

## 7. 檢查清單

- [ ] note 時間存 beat + tempoMap，不是絕對毫秒
- [ ] BPM 由跨越整首曲子的兩個 onset 反推，精確到小數第三位
- [ ] `songOffset` 與玩家的 `audioOffset` 是分開的兩個值
- [ ] tempo map 通過 §3.2 全部合法性條件
- [ ] 變速曲的段落起始時間為精確累加，非單一 BPM 反推
- [ ] 每個 note 都能在波形／頻譜上找到對應 onset
- [ ] 各段落有目標 NPS 範圍，且實際值已驗算
- [ ] 峰值後有恢復窗口
- [ ] 最外層判定窗滿足 `W_miss ≤ Δ_min / 2`
- [ ] （UGC）§5 的 10 個閘門已實作
- [ ] 曲末同步已驗證（不是只看開頭）

---
inclusion: auto
---

# 驗證政策

<!-- File Purpose / 本檔案用途: Verification policy - source authority order, staleness list, end-to-end latency measurement, separating A/I/D, jitter sampling, beatmap sync checks, regression tests, and what cannot be verified. / 驗證政策，涵蓋來源權威順序、會過期的斷言清單、端到端延遲量測、分離三種延遲、抖動取樣數、譜面同步驗證、回歸測試、無法驗證的事項。 -->

> **English summary**: How to know whether the preceding designs actually hold. Contents: (0) **source authority order** — your measurements on the target device outrank everything, then official engine/platform docs, then standards specs, then self-derivable mathematics, and community discussion last (always `UNVERIFIED`). Plus an explicit **staleness list** naming which claims in this Power expire and why, and which never do because they are pure derivation; (1) end-to-end latency measurement, primarily by microphone recording, where 48 kHz gives 0.0208 ms resolution so **resolution is not the limiting factor — reliably identifying the physical contact onset is**, which is hard on touchscreens. High-speed video needs resolution ≤ W/4, so 240 fps to verify a ±16 ms window and **60 fps is unusable**; (2) **separating `A`, `I`, and `D`** with two software measurements plus one hardware measurement, then solving `I = judgeOffset − A` and `D = A − audioOffset`; a negative computed `D` indicates a measurement or sign error; (3) jitter sampling: the relative standard error of a σ estimate is `1/√(2(n−1))`, giving 13.1% at `n = 30` (recommended) versus 19.6% at `n = 14`; **the tail matters more than σ**, and a maximum far beyond `3σ̂` indicates an intermittent source (GC, background processes, interference) that widening the window will not fix; measurement must cover realistic conditions, not just ideal ones; (4) validating the normal assumption against real error distributions, where **bimodality with peaks separated by roughly `I + D` is the fingerprint of the single-offset-parameter problem**; (5) **beatmap sync verification must check the end of the song**, with an automatable offline check whose three diagnostics separate root causes — median deviation means `songOffset` is wrong, **regression slope means BPM is wrong and the slope equals the relative error so it converts directly into a correction**, and a localized maximum means a missing tempo segment; (6) validating the calibration flow itself; (7) a CI-able regression test list, where the score-formula test turns a design decision into an enforced invariant; (8) **an explicit list of what this Power and an agent cannot verify** — no device's actual latency, no jitter magnitude, no player precision, no fun, no engine behavior, no licensing; (9) a recommended order, cheapest first, where step 1 (checking the authoritative time source) needs no equipment and finds the most serious problem.

本指引處理「怎麼知道前面那些設計真的成立」：端到端延遲怎麼量、三個延遲成分怎麼分離、抖動要測幾次才可信、判定窗的常態假設要怎麼驗證、譜面在曲末有沒有漂移、以及哪些事情本 Power 與 agent **無法**代為驗證。

---

## 0. 來源權威順序與會過期的斷言

### 0.1 權威順序

```
1. 你在目標裝置上的實測資料          ← 最高權威，覆寫以下所有
2. 引擎／平台官方文件（查證當下的版本）
3. 標準規格文件（IEEE-754、Web Audio API 規格等）
4. 可自行推導的數學結論
5. 社群與產業討論                    ← 最低，一律標 UNVERIFIED
```

第 1 與第 4 不衝突：數學推導告訴你「在什麼條件下會怎樣」，實測告訴你「你的條件是什麼」。兩者都需要。

### 0.2 本 Power 中會過期的斷言

以下內容**會隨時間失效**，引用時必須重新查證：

| 斷言類型 | 為什麼會過期 | 出現在 |
|---------|------------|-------|
| 各平台的延遲量級 | 硬體世代、OS 版本、音訊堆疊改版 | `platform-latency.md` 全篇 |
| 低延遲音訊 API 的啟用條件與名稱 | 平台改版、API 汰換 | `platform-latency.md` §5 |
| 引擎音訊 API 的行為 | 引擎版本更新 | `POWER.md` 參考資料 |
| 藍牙編解碼器的延遲差異 | 新編解碼器、裝置支援度變化 | `platform-latency.md` §4 |
| 玩家時序精度（`σ_p`）的量級 | 受眾組成、遊戲類型普及度 | `timing-windows.md` §2.2 |
| 社群難度評分系統的細節 | 這些系統本身持續改版 | `difficulty-tiers.md` §3.7 |
| 生理重複敲擊速率 | 個體差異大，且與輸入裝置耦合 | `difficulty-tiers.md` §4 |

以下內容**不會過期**（純推導，`HIGH`）：

- 漂移的累積公式與量級（`rhythm-general.md` §2.2）
- 單一 offset 參數的矛盾量 `I + D`（`audio-input-offset.md` §2.4）
- 判定窗與抖動的有效精度、`σ_j ≤ 0.15 W` 規則（`timing-windows.md` §4）
- 窗重疊約束 `W_miss ≤ Δ_min / 2`（`timing-windows.md` §5）
- 逐幀輪詢輸入的抖動 `a/√12`（`platform-latency.md` §3.1）
- 無上限連段乘數的二次爆炸（`scoring-and-combo.md` §2）
- 中位數的離群值抵抗力與取樣數需求（`audio-input-offset.md` §4）
- 通關率的樣本數需求（`difficulty-tiers.md` §6.2）

---

## 1. 端到端延遲量測

### 1.1 該量什麼

端到端延遲 = **玩家實際按下** 到 **玩家聽到判定回饋** 之間的時間 ≈ `I + 處理 + A`。

這個值的用途：驗證軟體校正得到的 `judgeOffset`（= `A + I`）是否與物理量測一致。**兩者若差距很大，代表校正流程有問題**（例如別名、離群值污染、或號誌反了）。

### 1.2 方法一：麥克風錄音（推薦，門檻最低）

同時錄下兩個聲音，測它們在錄音檔中的間隔：

```
訊號 A：手指／按鍵的物理接觸聲（機械軸清脆，觸控較弱）
訊號 B：遊戲發出的判定音效

錄音檔中兩個 onset 的間隔 = 端到端延遲
```

解析度不是限制因素：

```
48 kHz 錄音 → 每個取樣點 1/48000 s = 0.0208 ms
```

**限制因素是能不能可靠辨識物理接觸的 onset。** 觸控螢幕的接觸聲很小，做法：

- 用指節或指甲敲擊（聲音較清脆）
- 或用接觸式麥克風貼在裝置上
- 或在裝置旁放一個會同時發聲的機械開關（但那量到的是開關不是手指，只適合相對比較）

### 1.3 方法二：高速攝影

拍攝手指與螢幕，數影格：

```
240 fps → 解析度 4.17 ms
120 fps → 解析度 8.33 ms
 60 fps → 解析度 16.7 ms
```

**要驗證 ±16 ms 的判定窗，解析度應 ≤ 窗寬的 1/4，即 ≤ 4 ms → 需要 240 fps。** 120 fps 勉強（誤差已達窗寬的一半），60 fps 不可用（解析度本身就等於窗寬）。

高速攝影的優勢是**可以同時看到螢幕**，所以能量到顯示延遲（§2.3）；劣勢是需要器材且分析費時。

### 1.4 方法三：比對回報值

用平台回報的延遲值與實測值相減，得到「回報值未涵蓋的部分」（`platform-latency.md` §6）。這個差值對同一類裝置（例如同一款藍牙耳機）是可重用的補償常數，值得記錄下來。

---

## 2. 分離 `A`、`I`、`D`

單一端到端量測無法分離三者。完整解法是**兩個軟體量測 + 一個硬體量測**：

### 2.1 兩個軟體量測（不需器材）

用 `audio-input-offset.md` §3.1 的兩模式敲擊校正：

```
模式 A（只有聲音）→ judgeOffset = A + I
模式 V（只有畫面）→ 殘差 = D + I
兩者相減          → audioOffset = A − D
```

### 2.2 一個硬體量測：直接測 `A`

```
1. 讓遊戲在已知的音訊位置（例如每 2 秒整）輸出一個短脈衝
2. 用迴路線或擷取裝置錄下實際輸出
3. 錄音中脈衝的實際時刻 − 程式排定的時刻 = A
```

若沒有迴路線，可用麥克風錄喇叭輸出（會多算空氣傳播，30 cm 約 0.87 ms——`HIGH`，音速約 343 m/s，通常可忽略，但麥克風放遠就不能忽略）。

### 2.3 解出全部三個

```
已知：judgeOffset = A + I
      audioOffset = A − D
      A（§2.2 實測）

推出：I = judgeOffset − A
      D = A − audioOffset
```

**三個值全部得到，只需要一次硬體量測。** 這也提供一個一致性檢查：算出的 `D` 應該與該裝置的合理範圍相符（至少一個幀間隔）；若 `D` 算出負數，代表某個量測或號誌有錯。

---

## 3. 抖動的量測與取樣數

### 3.1 量測方式

抖動要用**重複量測的散佈**來測，不是單次量測：

```
重複 n 次端到端量測（§1.2 的錄音法可一次錄多下，離線分析）
報告：中位數、MAD → σ̂ = 1.4826 × MAD、最大偏差、|誤差| 的 95 百分位
```

用 MAD 而非樣本標準差的理由與校正相同（`audio-input-offset.md` §4.3）。

### 3.2 需要多少次（`HIGH`）

標準差估計的相對標準誤：

```
relative SE ≈ 1 / √(2(n−1))

n = 14 → 19.6%
n = 30 → 13.1%
n = 51 → 10.0%
n = 101 → 7.1%
```

**建議 n ≥ 30**（相對誤差約 13%）。理由：`σ_j` 會直接乘上 6.67 倍變成 `W_min`（`timing-windows.md` §4.5），13% 的誤差傳遞後仍是 13%，可接受；n = 14 的 20% 誤差則會讓 `W_min` 的不確定性過大。

### 3.3 尾部比 `σ` 重要

`σ_j` 用於 `σ_j ≤ 0.15 W` 的規則，但玩家的體感由**最壞情況**決定——偶發的大偏差會造成「莫名其妙的 miss」，而那比整體略微不準更令人挫敗。

所以一定要記錄最大偏差。若最大偏差遠大於 `3σ̂`（常態下 3σ 外的機率約 0.27%，n = 30 時期望出現 0.08 次），代表分佈有厚尾或存在間歇性的額外延遲來源——**這種情況調判定窗沒用，要找那個間歇來源**（常見是 GC、背景程序、無線干擾）。

### 3.4 量測情境要涵蓋真實條件

```
必測：正常狀態
應測：低電量／省電模式、背景有其他 app、無線裝置有干擾、長時間遊玩後（熱節流）
```

只在理想條件下量測會低估抖動，而玩家不會在理想條件下遊玩。

---

## 4. 判定窗的驗證：檢驗常態假設

`timing-windows.md` §2 的推導假設誤差近似常態。這個假設**可以也應該被驗證**：

### 4.1 收集真實誤差分佈

在試玩中記錄每個 note 的**原始誤差**（不套判定窗、不做任何截斷，包含超出窗的）。然後檢查四件事：

| 檢查 | 通過條件 | 不通過代表什麼 |
|------|---------|--------------|
| 中位數 | 接近 0 | offset 校正有系統性偏差，先修校正 |
| 形狀 | 單峰、大致對稱 | 見 §4.2 |
| 實際 Perfect 率 | 接近 `2Φ(W/σ̂) − 1` | 有未建模的抖動或偏差來源 |
| 尾部 | 不比常態厚太多 | 常態推導會**高估**命中率，窗需放寬 |

### 4.2 雙峰分佈是明確的診斷訊號

若誤差分佈出現兩個峰，可能原因：

- **兩條不同的輸入路徑**（例如部分輸入有時間戳、部分被幀量化）——這是 bug，不是玩家差異
- **玩家分成看畫面打與聽聲音打兩群**，而你的兩個 offset 沒分開（`audio-input-offset.md` §2.4）——峰間距應接近 `I + D`，可用來驗證這個診斷
- 混入了不同裝置的資料而未分組

**峰間距接近 `I + D` 是「單一 offset 參數」問題的指紋**，這是一個很好用的判別方法。

### 4.3 分佈右偏是正常的

人的敲擊通常略偏慢（右偏）。輕微右偏不必修，但要知道兩個後果：

- 對稱窗下，「慢」方向的掉級會多於「快」方向
- 若採用不對稱窗（`timing-windows.md` §6），要用實測的偏度決定不對稱程度，不要憑感覺

---

## 5. 譜面同步驗證：一定要驗曲末

### 5.1 為什麼只驗開頭沒用

漂移與 BPM 誤差的量級隨時間線性成長（`rhythm-general.md` §2.2、`beatmap-authoring.md` §2）。**開頭 10 秒對得上，完全不代表 3 分鐘後對得上。**

```
0.5% 的 BPM 誤差：
  10 秒處的偏差 = 50 ms（可能察覺不到）
  180 秒處的偏差 = 900 ms（完全跑掉）
```

### 5.2 可自動化的離線檢查（推薦，可進 CI）

```
1. 離線對音訊檔做 onset 偵測，得到 onset 時間清單
2. 把譜面的 note 時間（經 tempo map 換算）與最近的 onset 配對
3. 報告：偏差的中位數、最大偏差、以及「偏差對時間做線性迴歸的斜率」
```

三個指標各自對應一種問題（`HIGH`）：

| 指標 | 異常代表 |
|------|---------|
| 偏差中位數 ≠ 0 | `songOffset` 錯 |
| 迴歸斜率 ≠ 0 | **BPM 誤差**——斜率就是相對誤差 `ε`，可直接換算修正量 |
| 最大偏差在特定段落突增 | 該處 tempo map 少一段（變速沒標） |

斜率能直接給出修正值：

```
斜率 = ε → 正確 BPM = 標示 BPM × (1 + ε)
```

**這是「開頭對、結尾跑掉」問題的自動化解法**，不需要人耳逐段對。onset 偵測的實作不在本 Power 範圍（`POWER.md` 能力邊界），但它的輸出如何用於此檢查就是上面三行。

### 5.3 執行期的健全性檢查

```
最後一個 note 的計算時間 ≤ 音訊解碼長度
長按的結束時間 ≤ 音訊解碼長度
```

這兩項應該是 UGC 的硬閘門（`beatmap-authoring.md` §5 閘門 4）。

---

## 6. 校正流程本身的驗證

校正流程也需要被驗證，否則它會安靜地產生錯誤的值：

| 檢查 | 方法 | 通過條件 |
|------|------|---------|
| 別名 | 用已知高延遲裝置（藍牙）校正 | 結果應為大正值，**不是小負值**（見 `audio-input-offset.md` §3.2） |
| 離群值韌性 | 校正時故意漏一拍 | 結果與未漏拍時相差 < 幾 ms（中位數應吸收掉） |
| 號誌 | `audio-input-offset.md` §2.6 的兩個防呆檢查 | 行為方向正確 |
| 重複性 | 同一裝置同一玩家校正 5 次 | 5 次結果的散佈應小於 `SE_median`（`audio-input-offset.md` §4.4）的幾倍 |
| 與物理量測一致 | `judgeOffset` vs §1 的端到端量測 | 差距在量測誤差內 |
| 負值支援 | 在 `D > A` 的裝置上校正 | `audioOffset` 能存負值且行為正確 |

**「故意漏一拍」這個測試值得寫成自動化測試**：把已知的離群值注入校正樣本，斷言輸出變化在容許範圍內。它能防止未來有人把中位數改回平均值。

---

## 7. 回歸測試（可進 CI）

以下都是純函式，容易寫成自動化測試：

```
1. beat → 秒的換算：給定已知 tempo map 與預期輸出的黃金測資
   （含變速、含段落邊界、含 BPM 為非整數的情況）
2. 判定函式的單調性：|error| 增加時，判定等級不得變好
3. 判定窗邊界：恰在窗邊界內外的輸入判定正確（含浮點邊界）
4. UGC 閘門：對每個閘門各準備一份應被拒絕的譜面
5. 校正統計：對固定樣本（含離群值）斷言中位數與 MAD 的輸出
6. 譜面同步檢查（§5.2）：對已知 BPM 錯誤的譜面斷言能偵測出來
7. 分數公式：斷言「同樣判定組合、不同 miss 位置」的分數差異在容許範圍內
   （這個測試會擋住有人把連段乘數改成無上限，見 scoring-and-combo.md §2）
```

第 7 項是很好的架構護欄：它把一個設計決策變成了自動化斷言。

CI 的建置與執行交叉引用 `kiro-game-devops-expert`。

---

## 8. 本 Power 與 agent 無法驗證的事

**誠實聲明，不要用推測填補：**

- **任何裝置的實際延遲值。** agent 不能操作硬體、不能錄音、不能拍高速影片。本檔提供方法與所需解析度，**值必須你自己測**
- **抖動的實際大小。** 同上。所有 `σ_j` 的計算都需要你提供實測值作為輸入
- **玩家的實際時序精度 `σ_p`。** 需要目標受眾的實測資料
- **譜面好不好玩。** 可以驗證物理可打、密度符合難度帶、與 tempo map 對齊；**不能驗證有趣**。試玩流程設計交叉引用 `kiro-usability-expert`
- **手感。** 「判定手感紮實」無法從規格判斷。可以確認判定是公平的、回饋是即時的，但爽感需要真人
- **引擎音訊 API 的實際行為。** 本 Power 未實測任何引擎，以官方文件為權威
- **音樂是否適合做節奏遊戲。** 涉及編曲判斷，屬 `audio-team` 範圍
- **音樂授權。** 法律問題，交叉引用 `kiro-game-compliance-expert` 與當地律師

---

## 9. 驗證順序建議

依成本從低到高，且前面的失敗會讓後面的量測失去意義：

```
1. 程式碼檢查：權威時間是否來自音訊播放位置（rhythm-general.md §2）
   ← 這一項失敗，後面全部白做
2. 自動化測試：§7 的純函式測試
3. 離線譜面檢查：§5.2 的同步驗證
4. 軟體量測：§2.1 的兩模式校正，取得 judgeOffset 與 audioOffset
5. 硬體量測：§1.2 端到端 + §2.2 的 A → 解出 I 與 D
6. 抖動量測：§3，n ≥ 30，涵蓋真實情境
7. 由 σ_j 推導 W_min，回頭檢查判定窗（timing-windows.md §4.6）
8. 真人試玩：§4 的誤差分佈驗證 + 難度通關率（difficulty-tiers.md §6）
```

**第 1 步是唯一不需要任何器材、卻能發現最嚴重問題的檢查。** 先做它。

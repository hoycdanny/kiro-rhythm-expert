---
inclusion: auto
---

# 難度分級與量化指標

<!-- File Purpose / 本檔案用途: Difficulty tiers and quantified metrics - NPS traps, why NPS is insufficient, supplementary metrics, ladder spacing, clear-rate validation. / 難度分級與量化指標，涵蓋 NPS 的定義與陷阱、補充指標、生理上限、階梯間距、以通關率驗證。 -->

> **English summary**: Quantifying difficulty honestly. Contents: (1) NPS definition and three traps — using **total song length** as the denominator instead of active duration (understates by 37.5% in the worked example, and makes NPS incomparable across songs, which is its only use); treating average NPS as difficulty; forgetting to divide by lane count; (2) **why NPS is insufficient**: two charts with identical 5.00 average NPS can differ 3× in peak instantaneous demand, and identical NPS with different patterns (hand alternation, single-hand alternation, same-key jacks, frequent pattern changes, holds) varies enormously in difficulty — **none of which appears in NPS**, so it can only rank candidates, never decide a label; (3) **supplementary metrics**, all implementable: peak NPS over 1 s and 4 s windows (the most important addition, where `peakNPS/avgNPS` itself indicates burstiness), jack ratio, lane distribution entropy, chord density, minimum same-lane IOI, and pattern transition rate — with an **honest note that pattern classification has no agreed standard**, so this Power explains why it matters but does not supply an algorithm. Composite formulas are addressed honestly: weights have no theoretical basis, are `UNVERIFIED`, and can only be fitted to clear-rate data. That existing community rating systems are repeatedly-revised fits is itself evidence that no closed-form formula predicts difficulty; (4) the **physiological ceiling** on min IOI (5–8 Hz, `UNVERIFIED`), and a worked example showing 180 BPM 1/16 notes fall below it *and* force `W_miss ≤ 41.7 ms`, so three constraints tighten simultaneously at high difficulty; (5) ladder design using non-overlapping metric **ranges**, with adjacent peak NPS ratios of 1.3–1.6, one new pattern per tier, and cross-difficulty monotonicity checks; (6) **clear rate is the only real evidence** a label is correct — needing roughly 250–400 attempts per chart for ±5 points, so a 60-attempt beta gives only ±12.7 points and labels must be adjustable post-launch. Failure-position distribution is the most useful supplementary data.

本指引處理節奏遊戲難度的量化：NPS 怎麼算、為什麼 NPS 不足以描述難度、該補哪些指標、難度階梯的間距，以及**難度標對了沒有只能用通關率驗證**這件事。

譜面的密度規劃見 `beatmap-authoring.md` §4；判定窗與密度的互相約束見 `timing-windows.md` §5。

---

## 1. NPS 的定義與陷阱

### 1.1 定義

```
NPS = note 總數 / 有效時長

有效時長 = 最後一個 note 的時間 − 第一個 note 的時間
```

### 1.2 陷阱一：用整首曲長當分母（`HIGH`）

這是最常見的計算錯誤：

```
譜面 300 notes
曲長 240 秒（含 60 秒 intro 與 30 秒 outro，兩段都沒有 note）
有效時長 = 240 − 90 = 150 秒

用曲長算：300 / 240 = 1.25 NPS
用有效時長：300 / 150 = 2.00 NPS

低估 37.5%
```

不同曲子的 intro／outro 長度差異很大，所以用曲長算的 NPS **在不同曲子之間不可比**——而 NPS 的唯一用途就是比較。

### 1.3 陷阱二：把平均 NPS 當難度（本檔核心，見 §2）

平均 NPS 抹平了分佈。這不是精度問題，是**指標本身測不到難度的主要來源**。

### 1.4 陷阱三：多 lane 遊戲的 NPS 沒有除以 lane 數

NPS 是全譜面的總速率，不是每 lane 的速率。4 lane 遊戲的 8 NPS 若平均分佈，每 lane 只有 2 NPS——和 1 lane 的 8 NPS 是完全不同的難度。跨遊戲比較 NPS 時必須說明 lane 數，否則數字無意義。

---

## 2. 為什麼 NPS 不充分（`HIGH`）

### 2.1 相同 NPS，三倍的瞬時需求

```
譜面 A：均勻 5 NPS，持續 60 秒
        = 300 notes，note 間隔固定 200 ms

譜面 B：20 個循環，每循環 = 1 秒內 15 notes + 2 秒休息
        = 20 × 15 = 300 notes，總時長 20 × 3 = 60 秒
        平均 NPS = 300 / 60 = 5.00        ← 與 A 完全相同
        1 秒窗的峰值 NPS = 15             ← 是 A 的 3 倍
```

**兩份譜面的平均 NPS 一模一樣，但 B 的瞬時需求是 A 的三倍。** 任何只看平均 NPS 的難度公式會把它們標成同一級，而玩家的體感差距是「輕鬆」與「打不出來」。

### 2.2 相同 NPS，不同的模式

同樣 5 NPS，200 ms 間隔，難度依模式而異：

| 模式 | 為什麼難度不同 |
|------|--------------|
| 兩手交替（左右左右） | 每隻手實際只要 2.5 NPS，最輕鬆 |
| 單手內交替 | 該手要 5 NPS，另一手閒置 |
| 同一鍵連打（jack） | 受單指重複速率限制（§4），200 ms 已接近極限 |
| 每 2 拍換模式 | 密度不變，但讀譜與運動計畫成本大增 |
| 混入長按 | 手指被佔用，可用輸入數減少 |

**這些差異完全不出現在 NPS 裡。** 所以 NPS 只能當「候選排序」用，不能當難度判定。

---

## 3. 補充指標

以下指標各自捕捉 NPS 漏掉的一個維度。定義都可直接實作（`HIGH`——都是明確的統計量）。

### 3.1 峰值 NPS（最重要的補充）

```
peakNPS(w) = 所有寬度 w 的滑動窗中，note 數 / w 的最大值
```

建議同時算兩個窗寬：

| 窗寬 | 捕捉什麼 |
|------|---------|
| 1 秒 | 短爆發（burst）——瞬時手速上限 |
| 4 秒 | 持續段落——體力與續航 |

`peakNPS(1s) / avgNPS` 的比值本身就是有用的指標：**接近 1 代表均勻，遠大於 1 代表爆發型譜面**（§2.1 的 B 譜面此值為 3.0）。

### 3.2 jack ratio（同鍵重複比例）

```
jackRatio = (前一個 note 在同一 lane 的 note 數) / (總 note 數)
```

jack 受生理重複速率限制（§4），所以高 jackRatio 的譜面在同樣 NPS 下顯著更難。

### 3.3 lane 分佈熵

```
p_i = lane i 的 note 佔比
H = −Σ p_i · log₂(p_i)
normalizedH = H / log₂(lane 數)        # 1.0 = 完全均勻，接近 0 = 集中在少數 lane
```

低熵代表負擔集中在單手／單指。**同樣 NPS 下，normalizedH = 0.5 的譜面比 1.0 的難得多**，因為實際的單手速率是全譜面速率除以該手負責的比例。

### 3.4 chord density（同時按密度）

```
chordDensity = note 總數 / 不同 onset 時間的數量
```

= 1.0 表示全是單點；2.5 表示平均每個時間點按 2.5 個鍵。

chord 對「全 Perfect」機率的影響是乘冪關係（`timing-windows.md` §8.2），所以 chord 密集的譜面在評價門檻上實質更嚴——這個效果不在 NPS 裡。

### 3.5 最小同 lane 間隔（min IOI）

```
minIOI_lane = min over lanes of (該 lane 相鄰 note 的最小間隔)
```

這個值同時是**難度指標**與**合法性約束**（`timing-windows.md` §5、`beatmap-authoring.md` §5 閘門 1、2）。

### 3.6 模式轉換率

```
patternTransitionRate = 模式類別改變的次數 / 有效時長
```

**誠實說明：這個指標的難處在「模式分類」本身。** 要先定義模式類別（交替／jack／階梯／跳躍／同時按…），而分類規則沒有公認標準，不同遊戲的模式詞彙也不同。本 Power 可以說明它為什麼重要（§2.2 最後一列），但**不提供分類演算法**——那需要依你的 lane 數與輸入方式自訂。

### 3.7 綜合指標的誠實立場

可以把上述指標加權成單一難度數值：

```
difficultyProxy = w₁·peakNPS(1s) + w₂·jackRatio·avgNPS
                + w₃·(1 − normalizedH)·avgNPS + w₄·chordDensity + …
```

但必須明說：**權重沒有理論依據，只能用你自己的通關率資料擬合**（§5）。權重值一律 `UNVERIFIED`。

社群既有的難度評分系統（星等、MSD 類指標）都是**反覆改版的擬合結果**，而不是從第一原理導出的公式——這件事本身就是證據：**沒有任何封閉形式的公式能可靠預測難度。**（社群系統的具體細節與版本沿革屬 `UNVERIFIED`，本 Power 未查證。）

綜合指標的正確用途是**排序候選、找出離群譜面**，不是決定難度標籤。

---

## 4. 生理上限：min IOI 的天花板

單指重複敲擊有速率上限，持續敲擊常見引用在 **5～8 Hz** 的量級（`UNVERIFIED`——屬運動生理學範疇，本 Power 未查證，且個體差異大）。換算成間隔：

```
8 Hz → 125 ms
5 Hz → 200 ms
```

意義：

- **同 lane 間隔低於約 125 ms 時，難度不再是「快」而是「多數玩家做不到」。** 這時該 lane 需要換指或換手，而那取決於輸入配置（鍵盤可換指，觸控的同一位置不行）
- **觸控輸入的同點重複上限更低**（手指要離開再接觸螢幕），實際值須實測
- 交替兩指可超過單指上限，所以 `jackRatio`（§3.2）比 NPS 更能預測「打不出來」

具體數字必須實測——量測方法很簡單：讓目標受眾在你的實際輸入裝置上盡力連打 10 秒，統計實際達到的間隔分佈。**這個量測比引用任何文獻值都可靠，因為它同時包含了你的輸入裝置延遲與去彈跳行為。**

與判定窗的交互（`HIGH`）：

```
1/16 拍 @ 180 BPM：
  sec_per_beat = 60/180 = 333.3 ms
  1/16 = 333.3 / 4 = 83.3 ms

→ 低於單指生理上限（若上限 125 ms）
→ 且要求 W_miss ≤ 83.3/2 = 41.7 ms（timing-windows.md §5）
```

也就是說，**180 BPM 的 1/16 連打不只考驗玩家，還迫使你的最外層判定窗縮到 ±41.7 ms 以下**——而那個窗又要通過抖動檢查（`timing-windows.md` §4.5）。三個約束會在高難度譜面上同時收緊，這是最高難度該做到哪裡的真正決定因素。

---

## 5. 難度階梯

### 5.1 用帶而不是點

每個難度定義為**一組指標的範圍**，不是單一數字：

```
Tier 3 (Hard):
  avgNPS        3.5 – 5.0
  peakNPS(1s)   ≤ 8.0
  minIOI_lane   ≥ 150 ms
  jackRatio     ≤ 0.15
  chordDensity  ≤ 1.6
  允許模式      交替、階梯、簡單 jack（≤ 3 連）
```

範圍**不要重疊**——重疊會讓同一份譜面同時符合兩個難度，UGC 的自動難度建議會不穩定。

### 5.2 階梯間距

建議相鄰難度的 `peakNPS` 比約 **1.3～1.6 倍**（`MEDIUM`——設計慣例，理由見下）：

```
以 1.45 倍、起點 2.0 NPS 的五級階梯：
  Tier 1: 2.0
  Tier 2: 2.9
  Tier 3: 4.2
  Tier 4: 6.1
  Tier 5: 8.8
  跨度 = 4.4 倍
```

理由：

- **間距太小（< 1.2×）**：玩家感受不到進階，難度標籤失去導航意義
- **間距太大（> 1.8×）**：相鄰難度之間出現斷層，玩家在 Tier 3 卡住無法過渡到 Tier 4，中間需要補一級

### 5.3 每級只引入一種新模式

密度成長與新機制**不要在同一級同時發生**。同時做兩件事的難度躍升遠大於各自的和——玩家要同時面對「更快」與「沒見過」。

具體做法：新模式在前一級以低密度形式先出現一次（教學），下一級才提高其密度。

### 5.4 跨難度一致性檢查（UGC 必備）

同一首曲子的多個難度必須單調：

```
對同曲的難度 i < j：
  avgNPS(i)      ≤ avgNPS(j)
  peakNPS(i)     ≤ peakNPS(j)
  minIOI_lane(i) ≥ minIOI_lane(j)
```

聽起來理所當然，但 UGC 譜面經常違反（作者先做了 Hard，後補的 Insane 反而更稀疏）。這是自動檢查就能抓到的錯誤。

---

## 6. 難度標對了沒有：只能用通關率驗證

### 6.1 通關率是唯一的真實依據

指標與公式是**用來排序候選**的。判定難度標對了沒有，只有一個依據：**目標受眾的實際通關率**。

每個難度設定目標通關率帶，例如「Tier 3 的目標是一般玩家首次嘗試通關率 40～60%」——**具體數字 `UNVERIFIED`，取決於你的受眾與遊戲的挫敗容忍度，必須自己定並用資料校準。**

### 6.2 需要多少樣本（`HIGH`）

估計一個比例 `p` 的所需樣本數：

```
n = z² · p(1−p) / E²

95% 信心（z = 1.96）、誤差 ±5 個百分點（E = 0.05）：
  p = 0.5 → n = 3.8416 × 0.25 / 0.0025 = 385（取上界）
  p = 0.8 → n = 3.8416 × 0.16 / 0.0025 = 246
  p = 0.9 → n = 3.8416 × 0.09 / 0.0025 = 139
```

**每份譜面需要約 250～400 次嘗試才能把通關率估到 ±5 個百分點。** 這個數字決定了驗證難度分級的實務成本：

- 封測階段 20 個人各打 3 次 = 60 次 → 誤差約 ±12.7 個百分點（`E = 1.96√(0.25/60) = 0.127`），只夠抓出「明顯標錯」
- 要精細校準，需要上線後的真實資料

所以實務策略是：**上線前用指標抓明顯錯誤，上線後用通關率資料修正標籤。** 事先把難度標籤設計成可調整的（不要寫死在譜面檔裡）。

### 6.3 通關率之外該看的資料

通關率只有通過／失敗兩態，資訊量低。同時收集：

| 資料 | 揭露什麼 |
|------|---------|
| 失敗位置分佈 | 難度集中在哪一段（通常是某個特定模式，不是整體密度） |
| 各判定等級的比例 | 玩家是「打不到」還是「打得到但不準」——兩者要用不同方式修 |
| 重試次數分佈 | 挫敗程度；長尾代表有玩家卡住 |
| 放棄率 | 比通關率更早的警訊 |

**失敗位置分佈最有用**：它常顯示難度來自譜面中某 4 個小節，而不是整體標籤錯了。這種問題改譜面比改難度標籤正確。

試玩流程的設計與玩家訪談交叉引用 `kiro-usability-expert`。

---

## 7. 檢查清單

- [ ] NPS 用有效時長為分母，不是曲長
- [ ] 已算 `peakNPS(1s)` 與 `peakNPS(4s)`，不只看平均
- [ ] 已算 `jackRatio`、`normalizedH`、`chordDensity`、`minIOI_lane`
- [ ] `minIOI_lane` 高於在**實際輸入裝置上實測**的生理上限
- [ ] `minIOI_lane` 滿足 `≥ 2 × W_miss`（`timing-windows.md` §5）
- [ ] 難度以指標**範圍**定義且不重疊
- [ ] 相鄰難度的 `peakNPS` 比在 1.3～1.6 倍之間
- [ ] 每級只引入一種新模式
- [ ] 同曲多難度通過單調性檢查
- [ ] 難度標籤可在上線後調整，未寫死
- [ ] 已規劃通關率資料收集，且知道需要約 250～400 次嘗試才可信
- [ ] 綜合難度公式的權重標為 `UNVERIFIED` 並待資料擬合

---
inclusion: auto
---

# 分數、連段與評價

<!-- File Purpose / 本檔案用途: Scoring, combo and grades - score decomposition, the quadratic blow-up of an uncapped combo multiplier, judgment weights and discrimination, grade thresholds versus jitter noise. / 分數、連段與評價，涵蓋分數分解、無上限乘數的二次爆炸、判定權重對鑑別力的影響、等第門檻、生命值與 fail 條件。 -->

> **English summary**: Score structure and its statistical consequences. Contents: (1) the two purposes a score must serve simultaneously, and the tension between them; (2) **the quadratic blow-up of an uncapped combo multiplier** — score becomes a quadratic function of combo length, so a single miss in the middle of a long chart costs vastly more than the same miss near the end. The player's score therefore mainly reflects *where* they broke rather than *how accurately* they played. Includes the precise calculation, and shows that a **capped** multiplier makes the penalty position-independent; also how to keep a sense of combo without the pathology; (3) accuracy and judgment weights: how weights affect the visible gap between skill levels, and the important counter-intuitive result that **adjusting weights does not improve the signal-to-noise ratio** — plus the easily-misunderstood point that a jitter-induced bias does not average out as charts get longer; (4) grade tiers: threshold spacing must exceed the systematic score difference between platforms, or grades reflect hardware rather than skill; the top grade is better defined by judgment counts than by a pure accuracy threshold; and chords reduce the all-Perfect rate as `p^n`, which affects threshold fairness invisibly to NPS; (5) life and fail conditions, including the length bias created by a fixed per-miss life cost, death spirals, and no-fail modes; (6) cross-chart comparability; (7) a checklist. **Note**: the regression test in `verification-policy.md` §7 item 7 turns the combo-cap decision into an automated assertion, which is worth adding — an uncapped multiplier reintroduced later would otherwise look harmless in review.

本指引處理分數系統的結構：分數該由什麼組成、無上限連段乘數為什麼是結構性錯誤、判定權重如何影響鑑別力、評價門檻與平台抖動的關係、以及生命值系統的長度偏誤。

判定分級本身見 `timing-windows.md`；平台抖動的量化見 `timing-windows.md` §4。

---

## 1. 分數要同時滿足兩個目的

| 目的 | 要求 |
|------|------|
| **排名**（跨玩家、跨譜面比較技術） | 相同表現要得到相同分數；不同技術層級要拉開可辨識的差距 |
| **即時回饋**（讓玩家在遊玩中知道打得好不好） | 要對當下的表現敏感、要有正向增強 |

這兩個目的會衝突：即時回饋偏好「連段乘數」這種會急遽變化的機制，排名偏好與順序無關的穩定指標。**解法是把分數分成兩個成分，而不是用一個公式硬兼顧。**

建議結構：

```
score = MAX_SCORE × (w_acc × accuracy + w_combo × comboRatio)

accuracy   = Σ weight(judgment_i) / N       # 與順序無關
comboRatio = maxCombo / N                   # 捕捉「有沒有斷」
w_acc + w_combo = 1，建議 w_acc ≥ 0.85
MAX_SCORE 為固定值（例如 1,000,000），與 N 無關 → 跨譜面可比（§6）
```

`w_acc ≥ 0.85` 的理由見 §2：連段成分的權重一旦太高，分數就主要反映「在哪裡斷」而不是「打得多準」。

---

## 2. 無上限連段乘數的二次爆炸（`HIGH`——可自行驗算）

### 2.1 問題

若每個 note 的得分等於當下的連段數（或與之成正比）：

```
score = Σ combo_i
```

無失誤時，連段是 1, 2, 3, …, N，所以分數是連段長度的**二次函數**：

```
N = 1,000，全連：
score_max = Σ(1..1000) = 1000 × 1001 / 2 = 500,500
```

### 2.2 一次 miss 的代價取決於位置（這是災難所在）

```
在正中間（第 500 個）miss 一次，斷成 499 + 500：
score = Σ(1..499) + Σ(1..500) = 124,750 + 125,250 = 250,000
      = 500,500 的 49.95%          ← 分數直接掉一半

在第 100 個 miss 一次，斷成 99 + 900：
score = Σ(1..99) + Σ(1..900) = 4,950 + 405,450 = 410,400
      = 82.0%

在第 900 個 miss 一次，斷成 899 + 100：
score = 404,550 + 5,050 = 409,600
      = 81.8%
```

**兩個玩家的判定完全相同（各 miss 一次），分數卻可以差 32 個百分點——差異純粹來自 miss 的位置。**

這違反排名系統最基本的要求：相同表現應得到相同分數。實際後果：

- 玩家的最優策略變成「開頭故意放掉一個」來避免中段斷連的巨大損失——這是明顯的策略退化
- 分數無法反映技術；一個中段斷連的高手會輸給一個開頭斷連的普通玩家
- 玩家無法從分數理解自己該改進什麼

### 2.3 有上限的乘數：懲罰變成與位置無關（`HIGH`）

改成有上限的階梯乘數：

```
mult = min(4, 1 + floor(combo / 16))     # 48 個 note 內爬到 ×4 上限

N = 1,000 全連：
  combo 0–15   → ×1，16 notes  → 16
  combo 16–31  → ×2，16 notes  → 32
  combo 32–47  → ×3，16 notes  → 48
  combo 48–999 → ×4，952 notes → 3,808
  合計 = 3,904

中段 miss 一次（兩段都超過 48 個 note）：
  重新爬坡期間本來可拿 4 × 48 = 192，實際只拿 96 → 少 96
  miss 的那個 note 本身少 4
  合計損失 = 100 → 3,804 / 3,904 = 97.4%（掉 2.6%）
```

關鍵不是「懲罰變小」，而是：**只要兩段都長於爬坡長度，損失就與 miss 的位置無關。** 懲罰變成「miss 幾次」的函數，而不是「在哪裡 miss」的函數。這才符合排名的要求。

| | 一次 miss 的代價 | 是否與位置有關 |
|---|---------------|--------------|
| 無上限線性乘數 | 18% ～ 50% | **是**（最壞在正中間） |
| ×4 上限、48 note 爬坡 | 2.6% | 否（除非在最後 48 個 note 內） |
| 純 `comboRatio` 成分（§1） | 依 `w_combo` 而定，可控 | 部分（maxCombo 取最長段） |

### 2.4 若要保留「連段感」

玩家喜歡連段成長的回饋，這是真的。做法是**把回饋和計分分開**：

- **視覺與音效上**大方呈現連段成長（數字放大、特效層次、音效疊加）——這部分不必有上限
- **分數上**用 §1 的 `comboRatio` 成分，權重限制在 15% 以內

這樣玩家得到連段的爽感，但排名不會被 miss 的位置決定。

---

## 3. 準確率與判定權重

### 3.1 權重設定

```
accuracy = Σ weight(judgment_i) / N

Perfect = 1.00
Great   = w_g
Good    = w_o
Miss    = 0
```

`w_g` 的選擇決定「準確度」在分數中的鑑別力。

### 3.2 權重如何影響可見差距（`HIGH`）

兩個玩家，同一份 1,000 note 譜面（假設只有 Perfect 與 Great）：

```
玩家 A：95% Perfect / 5% Great  → acc = 0.95 + 0.05·w_g
玩家 B：90% Perfect / 10% Great → acc = 0.90 + 0.10·w_g

差距 = 0.05 × (1 − w_g)

w_g = 0.70 → 差距 1.50 個百分點
w_g = 0.90 → 差距 0.50 個百分點
w_g = 0.98 → 差距 0.10 個百分點
```

`w_g` 愈接近 1，分數愈壓縮——所有人都在 99.x%，排名由極小的差異決定。

### 3.3 但調權重不會改善信噪比（重要且反直覺，`HIGH`）

看起來降低 `w_g` 就能拉開差距、讓排名更有意義。**實際上不會**，因為抖動造成的分數偏移也同比例放大：

```
平台抖動造成的 Perfect 率系統性偏移 = 4.44 個百分點（timing-windows.md §4.3）
換成準確率偏移 = 0.0444 × (1 − w_g)

技術差距（5 個百分點 Perfect 率）= 0.05 × (1 − w_g)

信噪比 = 0.05(1−w_g) / 0.0444(1−w_g) = 1.13        ← 與 w_g 無關
```

**權重只改變刻度，不改變訊號與雜訊的比例。** 要讓排名真正反映技術，只有兩條路：

1. 降低抖動（`platform-latency.md`）
2. 放寬判定窗（`timing-windows.md` §4.5）

**不要用調權重來「解決」跨平台不公平——那只是把同一個問題換個刻度顯示。**

### 3.4 抖動偏移不會因譜面變長而平均掉（容易誤解）

單一玩家的**run 之間變異**會隨 note 數縮小：

```
SE(Perfect 率) = √(p(1−p)/N)
p = 0.95, N = 1,000 → √(0.0475/1000) = 0.0069 = 0.69 個百分點
```

所以同一平台上，5 個百分點的技術差距是 SE 的 7 倍以上，清楚可辨。

但**平台抖動造成的 4.44 個百分點是期望值的系統性位移，不是隨機雜訊**——它不會隨 N 增加而縮小。所以：

- **同平台內**排名有效（雜訊 0.69 pp << 訊號 5 pp）
- **跨平台**排名把硬體差異（4.44 pp）和技術差異（5 pp）混在一起，量級相當

結論：**跨平台共用排行榜前，必須先確認各平台的抖動差異遠小於你要鑑別的技術差距。** 若做不到，就分平台排行榜——這比假裝公平好。

---

## 4. 評價等第（S／SS 之類）

### 4.1 門檻間距必須大於跨平台系統性差異（`HIGH`）

```
跨平台準確率系統性差異 Δ_sys = 0.0444 × (1 − w_g)
w_g = 0.70 → Δ_sys = 1.33 個百分點

規則：相鄰等第門檻至少相隔 2 × Δ_sys = 2.66 個百分點
```

檢查常見的門檻設計：

| 門檻設計 | 間距 | 判定 |
|---------|------|------|
| S = 95%, SS = 99% | 4.0 pp | 通過（> 2.66） |
| SS = 99%, SSS = 99.5% | 0.5 pp | **不通過**——等第由硬體決定 |
| A = 90%, S = 95% | 5.0 pp | 通過 |

**最高等第的門檻幾乎總是踩在這個陷阱上**，因為設計者想讓它「很難拿」，於是把門檻放在 99.5% 這種抖動雜訊的量級裡。玩家的體驗會是「在我的裝置上拿不到 SSS，重試一百次也不行」——而他是對的。

### 4.2 最高等第建議用判定計數定義，不是準確率門檻

```
不好：SSS = 準確率 ≥ 99.5%
較好：SSS = 全 Perfect（0 個 Great 以下）
     SS  = 0 個 Miss 且 Good 以下 ≤ 3
```

理由：計數型條件的意義明確、玩家能理解自己差多少，而且不會落在準確率的小數點雜訊裡。

**但要先確認它在最差平台上數學上可達成**——`timing-windows.md` §4.4 的例子中，抖動使全 Perfect 的理論上限只有 89%，那種情況下「全 Perfect」等第在該平台不可能達成。這個檢查必做。

### 4.3 chord 對全 Perfect 條件的影響

`timing-windows.md` §8.2：逐 note 判定下，n note 的 chord 全 Perfect 的機率是 `p^n`。所以 chord 密集的譜面在「全 Perfect」條件下實質更難，而這個難度差異不在 NPS 裡（`difficulty-tiers.md` §3.4）。

若最高等第用全 Perfect 定義，chord 密集的譜面就是隱形的高難度——要嘛接受（並在難度標籤中反映 `chordDensity`），要嘛把等第條件改成容許少量非 Perfect。

---

## 5. 生命值與 fail 條件

### 5.1 固定扣血量造成的長度偏誤（`HIGH`）

```
生命 100，每次 miss 扣 5 → 20 次 miss 就 fail，與譜面長度無關

500 note 的譜面 → 容許 miss 率 = 20/500 = 4.0%
2,000 note 的譜面 → 容許 miss 率 = 20/2,000 = 1.0%
```

**長譜面在「miss 率」的意義下嚴格四倍，而玩家看不出來。** 修法：

```
扣血量 = 基準 × (參考長度 / N)
或：fail 條件直接用滾動 miss 率（例如任意 100 note 窗內 miss > 8%）
```

### 5.2 死亡螺旋

低血量時若加上壓力效果（畫面變暗、警示音、震動），玩家表現會進一步下滑，形成「快死→更容易死」的螺旋。這讓 fail 帶有隨機性——同樣技術有時過有時不過，取決於是否在中段掉進螺旋。

若要保留張力，建議壓力效果只影響**視聽表現**，不影響可讀性（不要遮蔽 note、不要改變捲動速度）。

### 5.3 no-fail 模式

提供不會 fail 的模式（分數照算但不計排名，或標記為練習）有兩個實際好處：

- 新玩家能聽完整首曲子，這是節奏遊戲的核心體驗之一
- 校正與裝置測試需要一個不會中斷的環境（`audio-input-offset.md` §5.2 的路由變更情境）

---

## 6. 跨譜面可比性

```
score = MAX_SCORE × (w_acc × accuracy + w_combo × comboRatio)
```

因為 `accuracy` 與 `comboRatio` 都已經除以 `N`，分數自動與 note 數無關，滿分固定。這讓「這首拿了 98 萬」在不同曲子之間有意義。

**但可比不等於等難度**：不同難度的譜面拿同樣分數不代表同樣強。若要跨譜面排總名次，需要用難度權重加權，而難度權重必須用通關率／準確率分佈資料擬合（`difficulty-tiers.md` §6），不能用 NPS 直接當權重。

---

## 7. 檢查清單

- [ ] 分數分成 accuracy（與順序無關）與 combo 兩個成分
- [ ] 連段乘數有上限，且 `w_combo ≤ 0.15`
- [ ] 已驗算「一次 miss 在不同位置的分數差異」，確認與位置無關
- [ ] 滿分固定、與 note 數無關（跨譜面可比）
- [ ] 已確認判定權重的可見差距足夠，但**未**用調權重當作解決跨平台不公平的手段
- [ ] 相鄰等第門檻間距 ≥ 2 × 跨平台系統性差異
- [ ] 最高等第在最差支援平台上數學上可達成
- [ ] 生命值扣減已依譜面長度正規化
- [ ] 低血量的壓力效果不影響譜面可讀性
- [ ] 跨平台排行榜前已確認抖動差異遠小於要鑑別的技術差距，否則分平台

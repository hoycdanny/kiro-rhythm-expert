---
inclusion: auto
---

# 判定窗設計

<!-- File Purpose / 本檔案用途: Judgment window design - deriving window width from target hit rate and measured player precision, the quantified relationship to platform jitter, overlap constraints. / 判定窗設計，涵蓋從目標命中率反推窗寬、與平台抖動的量化關係、窗重疊約束、其他 note 類型的判定。 -->

> **English summary**: How to derive judgment windows rather than copy them. Contents: (1) tier structure and the two jobs of the outermost window; (2) **deriving width from a target hit rate**: `P(|error| ≤ W) = 2Φ(W/σ_p) − 1`, inverted to `W = z · σ_p`, with a z-table and a worked three-tier example (±20/±33/±70 ms) plus the resulting hit-rate matrix across audience segments — note that `σ_p` is `UNVERIFIED` and must be measured; (3) how many tiers the platform can actually support; (4) **the core section on jitter**: latency is a fixed bias that offset removes, jitter is not correctable and adds directly to player error. A nominal ±16 ms window with ±10 ms jitter leaves only ±6 ms of guaranteed precision. Jitter costs ~4.4 percentage points of Perfect rate in the worked case, about 44 notes on a 1,000-note chart. There is an **impossible-fairness region** where even a zero-error player is capped below 100%. This yields the design rule **`σ_j ≤ 0.15 × W`**, equivalently `W ≥ 3.3 × J`, and the procedure is measure jitter first, then set windows; (5) adjacent-note overlap: **`W_miss ≤ Δ_min / 2`**, which couples windows to chart density so they cannot be decided independently; (6) symmetric versus asymmetric, and why asymmetry impairs player self-correction and biases calibration; (7) **why not to narrow windows per difficulty** by default; (8) holds and chords, where an n-note chord's all-Perfect probability is `p^n`; (9) a pre-ship checklist.

本指引處理判定窗（timing window）的推導：從目標命中率反推毫秒數、判定窗與平台抖動的量化關係、相鄰 note 造成的窗寬上限、以及判定窗該不該隨難度收窄。

前提：時間軸架構正確（`rhythm-general.md`）且 offset 已分成兩個參數並可校正（`audio-input-offset.md`）。**判定窗處理的是校正後的殘餘誤差；若 offset 沒校好，任何判定窗都會產生系統性偏差。**

---

## 1. 判定窗與判定分級

判定窗是「輸入時間與 note 名義時間的差」的容許範圍。基本結構：

```
error = t_judge − t_n        （t_judge 定義見 audio-input-offset.md §2.5）

|error| ≤ W_perfect  → Perfect
|error| ≤ W_great    → Great
|error| ≤ W_good     → Good
|error| ≤ W_miss     → Miss（有按到但太偏）
超出               → 該 note 未被此輸入判定
```

`W_miss` 有兩個職責：判定「按了但太偏」，以及界定一個輸入最多能影響多遠的 note——後者受 §5 的約束。

---

## 2. 從目標命中率反推窗寬（`HIGH` 推導 + `UNVERIFIED` 參數）

### 2.1 推導式

把玩家的敲擊誤差近似為零均值常態分佈，標準差 `σ_p`（校正後）。則某窗寬 `W` 的命中率是：

```
P(|error| ≤ W) = 2Φ(W / σ_p) − 1        # Φ 為標準常態累積分佈

反推：W = z · σ_p
```

| 目標命中率 | `z` |
|-----------|-----|
| 50% | 0.674 |
| 70% | 1.036 |
| 80% | 1.282 |
| 90% | 1.645 |
| 95% | 1.960 |
| 99% | 2.576 |

推導屬 `HIGH`（標準常態分佈）。**常態近似屬 `MEDIUM`**——真實的敲擊誤差分佈通常單峰但略右偏（人偏向慢而非快），尾部比常態厚。用它做初版設計沒問題，最終要用實測分佈驗證（`verification-policy.md` §4）。

### 2.2 `σ_p` 必須實測

`σ_p` 是整套推導唯一的輸入，而它**依受眾而變，差異可達三倍以上**。以下是量級參考，**全部 `UNVERIFIED`**，來自訓練資料中的社群討論，未經查證：

| 受眾 | `σ_p` 量級（`UNVERIFIED`） |
|------|------------------------|
| 長期玩節奏遊戲的熟練玩家 | 10 ms |
| 一般玩家 | 20 ms |
| 休閒／首次接觸 | 35 ms |

**不要把這些數字直接寫進規格。** 取得真實值的方法：讓目標受眾用你的校正流程敲擊，收集原始殘差，用 MAD 估 σ̂（`audio-input-offset.md` §4.3）。這個量測你本來就要做（校正流程需要），順手就有資料。

### 2.3 工作範例：三級窗的推導

設計目標（這是**設計決策**，不是通用真理）：

```
熟練玩家（σ_p = 10）→ 約 95% Perfect      → W_perfect = 1.96 × 10 ≈ ±20 ms
一般玩家（σ_p = 20）→ 約 90% Great 以上    → W_great   = 1.645 × 20 ≈ ±33 ms
休閒玩家（σ_p = 35）→ 約 95% Good 以上     → W_good    = 1.96 × 35 ≈ ±69 → 取 ±70 ms
```

回頭驗算這組窗對三種受眾的表現（`2Φ(W/σ_p) − 1`）：

| | Perfect (±20) | Great 以上 (±33) | Good 以上 (±70) |
|---|---|---|---|
| 熟練 σ_p=10 | 95.4% | 99.9% | ~100% |
| 一般 σ_p=20 | 68.3% | 90.1% | 100.0% |
| 休閒 σ_p=35 | 43.2% | 65.4% | 95.4% |

這張表就是設計檢查表。**看它決定要不要調整**：

- 休閒玩家 43% Perfect——若你希望休閒玩家也常看到 Perfect（正向回饋），要放寬 `W_perfect`
- 熟練玩家 99.9% Great 以上——代表 Great 對他們幾乎無鑑別力，鑑別力全在 Perfect／Great 邊界，等於分數完全由 `W_perfect` 決定
- 一般玩家 68% Perfect——若排行榜以 Perfect 率為主，一般與熟練玩家的差距是 68% vs 95%，鑑別力充足

**能不能用這組窗，還要通過 §4 的抖動檢查。**

---

## 3. 分級數量

| 分級數 | 適用 | 代價 |
|-------|------|------|
| 2 級（Hit／Miss） | 休閒、觸控、節奏只是輔助機制 | 無法區分技術層級，排行榜只能比 combo |
| 3 級（Perfect／Good／Miss） | 多數情況的合理起點 | — |
| 4～5 級 | 有競技排行榜、需要細緻鑑別 | 玩家難以感知相鄰級的差別；且最窄的一級容易掉進 §4 的抖動區 |
| 6 級以上 | 硬體受控環境（街機、專用控制器） | 在消費級硬體上，最窄的幾級實際上在量測硬體抖動 |

**分級數不該超過「該平台的抖動允許鑑別的層數」。** 判斷方法：最窄的一級必須通過 §4 檢查；通不過就減一級或放寬。

---

## 4. 判定窗與平台抖動（本檔核心）

### 4.1 抖動不是延遲

- **延遲（latency）**是固定偏差 → offset 校正可以完全消除
- **抖動（jitter）**是延遲的變動量 → **無法校正**，它直接疊加在玩家自己的誤差上

校正後，實際被記錄的誤差是兩個獨立隨機量的和：

```
error_observed = error_player + jitter
```

### 4.2 保證邊界：最壞情況的有效精度（`HIGH`）

若抖動範圍是 ±`J`，要**保證**落在 ±`W` 內，玩家自己的誤差必須落在 ±(`W` − `J`)：

```
W = 16 ms, J = 10 ms
有效保證精度 = 16 − 10 = 6 ms
縮減比例 = 1 − 6/16 = 62.5%
```

**判定窗名目上 ±16 ms，玩家實際能倚賴的只有 ±6 ms。** 換句話說：玩家必須把自己的誤差控制在 6 ms 內，才能「每次都」拿到 Perfect。而 6 ms 已經接近甚至低於熟練玩家的 `σ_p`（§2.2），意味著**即使頂尖玩家也無法穩定拿 Perfect，且失敗與否由硬體決定**。

反過來：一個誤差為零的完美輸入，仍會因抖動記錄成 ±10 ms 的誤差，雖然還在 ±16 ms 內，但已經吃掉 62.5% 的餘裕。

### 4.3 統計影響：Perfect 率下降多少（`HIGH` 推導 + `MEDIUM` 常態假設）

兩個獨立常態量相加，變異數相加：

```
σ_obs = √(σ_p² + σ_j²)

設 ±10 ms 的抖動範圍約對應 ±2σ → σ_j ≈ 5 ms
設熟練玩家 σ_p = 8 ms

無抖動：σ_obs = 8      → P(|e| ≤ 16) = 2Φ(16/8) − 1   = 2Φ(2.000) − 1 = 95.45%
有抖動：σ_obs = √(64+25) = 9.43
                        → P(|e| ≤ 16) = 2Φ(16/9.43) − 1 = 2Φ(1.696) − 1 = 91.01%

Perfect 率下降 4.44 個百分點
1,000 note 的譜面 → 多出約 44 個非 Perfect
```

44 個 note 的差距足以決定任何以準確率排序的排行榜名次。**玩家會覺得「我在這台裝置上就是打不好」，而他是對的。**

### 4.4 不可能公平的區間（`HIGH`）

當窗寬進一步收窄，抖動會讓**理論上完美的玩家**也拿不到滿分：

```
W = 8 ms, σ_j = 5 ms, σ_p = 0（假想的完美玩家）
P(|jitter| ≤ 8) = 2Φ(8/5) − 1 = 2Φ(1.600) − 1 = 89.04%
```

**在這個平台上，Perfect 率的理論上限是 89%。** 若你的最高評價要求「全 Perfect」，那個評價在該平台上**不可能達成**——不是很難，是數學上不可能。玩家會反覆嘗試、歸因於自己，而問題在規格。

### 4.5 設計規則：`σ_j ≤ 0.15 × W`（推導）

要讓抖動造成的 Perfect 率損失小於 1 個百分點（以 σ_p = 8、W = 16 為基準）：

```
目標 P = 95.45% − 1% = 94.45%
2Φ(z) − 1 = 0.9445 → Φ(z) = 0.97225 → z ≈ 1.915
σ_obs = W / z = 16 / 1.915 = 8.355
σ_j   = √(8.355² − 8²) = √5.81 = 2.41 ms

σ_j / W = 2.41 / 16 ≈ 0.15
```

**規則：`σ_j ≤ 0.15 × W`。** 換成半範圍表示（`J ≈ 2σ_j`）：

```
J ≤ 0.30 × W    ⟺    W ≥ 3.3 × J
```

也就是 `POWER.md` 警示中的「**判定窗至少要是平台抖動半範圍的 3 倍**」。兩種表述等價。

### 4.6 該怎麼用這條規則

流程是**先量抖動，再定窗**，不是反過來：

```
1. 實測目標平台的 σ_j（verification-policy.md §1、§3）
2. W_min = σ_j / 0.15 = 6.67 × σ_j
3. 若 §2 推導出的 W_perfect < W_min：
   a. 放寬 W_perfect 到 W_min（推薦），或
   b. 該平台不提供最高評價／不納入共同排行榜，並明說理由，或
   c. 減少判定分級數
4. 跨平台共同排行榜 → 用最差平台的 σ_j 決定 W
```

第 4 點是必須主動提出的：**若 PC 與手機共用排行榜而窗是照 PC 抖動設的，手機玩家的劣勢來自硬體。** 這不是平衡問題，是規格缺陷。

---

## 5. 相鄰 note 造成的窗寬上限（`HIGH`）

同一個輸入通道（lane／按鍵）上相鄰兩個 note 的間隔為 `Δ`。若最外層窗 `W_miss` 滿足 `2 × W_miss > Δ`，兩個 note 的窗會重疊，落在重疊區的輸入無法明確歸屬：

```
約束：W_miss ≤ Δ_min / 2

反過來，最大同通道密度：
  max_notes_per_second_per_lane = 1 / (2 × W_miss)
```

工作範例：

```
W_miss = 70 ms → Δ_min = 140 ms → 同通道上限 7.1 notes/s
若譜面要求同通道 8 notes/s（Δ = 125 ms）→ W_miss 必須 ≤ 62.5 ms
```

**這代表判定窗與譜面密度是互相約束的，不能各自獨立決定。** 定案順序建議：

```
1. 由難度上限決定 Δ_min（difficulty-tiers.md §4 的 min IOI）
2. W_miss ≤ Δ_min / 2
3. 內層窗依 §2 推導，且必須 ≤ W_miss
4. 最窄的窗通過 §4.5 檢查
```

若 3 與 4 衝突（推導出的窗太窄以致抖動超標，但放寬又會超過 `Δ_min/2`），那就是**譜面密度超出該平台硬體所能公平判定的範圍**——必須降低最高難度的密度，而不是硬上。這個結論很少有人願意接受，但它是前面幾條約束的必然結果。

### 5.1 替代方案：最近未判定 note

有些設計不縮窗，而是用「把輸入指派給最近的未判定 note」解決重疊。可行，但語意有代價：**一個極晚的輸入會吃掉下一個 note**，造成連鎖錯位（玩家慢了一拍之後，後面每一下都判給前一個 note）。若採用，必須額外設一個上限防止連鎖，實務上又回到類似 §5 的約束。

---

## 6. 對稱與不對稱窗

多數設計用對稱窗。不對稱（通常「晚」比「早」寬鬆）的理由是人類敲擊偏向慢，寬鬆晚側可提高感受上的命中率——屬 `MEDIUM` 設計慣例。

採用前要知道兩件事：

1. **不對稱窗會讓玩家難以自我修正。** 玩家從判定回饋推測自己偏快或偏慢時，不對稱窗使「早」比「晚」更容易掉級，玩家會誤以為自己偏快而過度補償
2. **不對稱窗與 offset 校正互相干擾。** 若校正資料取自判定結果，不對稱會讓中位數偏移——這是 `audio-input-offset.md` §4.2「校正必須用原始殘差」的另一個理由

若採用不對稱，建議在判定回饋中明確顯示「早／晚」方向與量級，讓玩家能正確歸因。

---

## 7. 判定窗要隨難度收窄嗎

**預設建議：不要。** 難度用譜面（密度、模式複雜度）表達，窗保持固定。

理由：

- 收窄窗會把「讀譜與手速」和「時序精度」兩種能力混在一起，玩家分不出自己輸在哪
- 高難度收窄窗會直接走進 §4 的不公平區間——難度愈高，硬體抖動的佔比愈大
- 固定窗讓跨難度的準確率可比（同一玩家在 Normal 與 Hard 的準確率差異純粹來自譜面）

若仍要收窄（例如既有系列作的慣例），加兩個護欄：

```
1. 最窄的窗仍須滿足 σ_j ≤ 0.15 × W（§4.5），且用最差支援平台的 σ_j
2. 收窄幅度不要超過 2 倍；跨越 2 倍以上時，玩家的體感是「判定壞了」而非「更難」（MEDIUM）
```

---

## 8. 其他 note 類型的判定

### 8.1 長按（hold）

```
起點判定 ：與一般 tap 相同窗
持續判定 ：需要一個容許短暫斷開的寬限（避免抖動與去彈跳造成誤判斷開）
釋放判定 ：通常比起點寬鬆
```

釋放較寬鬆的理由是**人對「放開」時機的感知精度低於「按下」**——這屬感知宣稱，標 `UNVERIFIED`（心理物理學範疇，本 Power 未查證）。但有一個 `HIGH` 的理由支持同樣的結論：釋放時機沒有音訊 onset 可對齊，玩家缺少參考點，所以誤差本質上較大，套用相同窗會使釋放判定的失敗率遠高於起點。

持續判定的斷開寬限不能小於輸入裝置的去彈跳時間，否則正常持續按住也會被判斷開。實際值須實測。

### 8.2 同時按（chord）

建議**逐 note 判定**（每個 note 對自己的名義時間判定），而不是整個 chord 給一個判定。但要知道統計後果：

```
逐 note 判定下，n 個 note 的 chord 全部 Perfect 的機率 = p^n

p = 0.95：
  2-note chord → 0.95² = 90.3%
  4-note chord → 0.95⁴ = 81.5%
```

**chord 多的譜面，全 Perfect 率會明顯低於同樣 note 數的單點譜面。** 這會影響評價門檻的公平性（`scoring-and-combo.md` §4）——若最高評價要求全 Perfect，chord 密集的譜面實質上更難達成，而這個難度差異不在 NPS 裡（`difficulty-tiers.md` §3）。

---

## 9. 檢查清單

定案判定窗前逐項確認：

- [ ] `σ_p` 來自目標受眾的實測，不是引用慣例值
- [ ] 每一級窗都有推導式與對應的目標命中率
- [ ] 已算出各受眾在這組窗下的命中率表（§2.3），並確認鑑別力落在想要的位置
- [ ] 最窄的窗滿足 `σ_j ≤ 0.15 × W`，且 `σ_j` 是**實測**的
- [ ] 跨平台排行榜的窗以最差平台的 `σ_j` 為準
- [ ] `W_miss ≤ Δ_min / 2`，且 `Δ_min` 與最高難度的譜面密度一致
- [ ] 最高評價門檻在最差支援平台上**數學上可達成**（§4.4）
- [ ] 長按的釋放窗與持續寬限已分別定義，寬限大於去彈跳時間
- [ ] chord 對全 Perfect 率的影響已納入評價門檻考量

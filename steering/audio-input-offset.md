---
inclusion: auto
---

# audio offset 與 input offset

<!-- File Purpose / 本檔案用途: The two-offset model and calibration - why one offset parameter is provably insufficient, the two-stage tap calibration flow, robust statistics, per-device profiles. / audio offset 與 input offset 的代數模型、為何單一參數必然錯、兩段式校正流程、中位數與 MAD、per-device profile。 -->

> **English summary**: The most commonly mis-implemented thing in rhythm games: **offset is two parameters, not one**. Contents: (1) the three latency terms and their independent hardware sources — `A` audio output, `I` input path, `D` display — which combine freely, so Bluetooth-plus-keyboard and wired-plus-touch are opposite situations; (2) **the core algebra**: judgment needs `A + I`, visuals need `A − D`, so they differ by **`I + D`** and a single parameter is necessarily wrong by that amount unless `I + D = 0`. The player experiences this as "playing to the visuals gets misses, playing to the audio looks wrong", with no slider position that satisfies both. Worked scenarios show errors of tens of milliseconds. `A − D` is **negative** whenever display latency exceeds audio latency (common on touch, TVs with game mode off, streaming), so **clamping the offset range to non-negative makes those devices permanently uncalibratable**. Recommended parameterization uses two independently measurable values, plus sign conventions and two pre-ship assertions, since inverted signs are the top bug here; (3) the **two-stage tap calibration flow** — both stages have the player tap, never judge audio-visual simultaneity, and the player's own motor delay `I` cancels in the subtraction. Includes the aliasing rule (beat interval ≥ 2 × expected max latency), where a too-short interval produces a plausible-looking small negative result that triggers no warning; sampling design; and the requirement that the UI report calibration quality; (4) **statistics**: median not mean, because one missed beat shifts a 16-sample mean by 31.3 ms — more than most Perfect windows — while the median is unmoved (50% breakdown point). Use raw residuals, never judgment-filtered ones. MAD for dispersion. Sample size from `n = (1.2533 σ̂ / SE_target)²`; (5) per-device profile storage and audio route change handling; (6) a common-error table.

本指引處理節奏遊戲最常被做錯的一件事：**offset 是兩個參數，不是一個**。內容涵蓋兩種延遲的來源、代數模型、為什麼合成單一參數會讓某些裝置組合永遠校不準、可實作的兩段式校正流程，以及校正資料的統計處理。

前提是時間軸架構已正確（`rhythm-general.md` §2、§3）。**offset 修正的是固定偏差；若時間軸會漂移，offset 無論怎麼調都無效。**

---

## 1. 兩種延遲的來源

### 1.1 audio output latency（記為 `A`）

程式認為音樂播到位置 `p` 時，對應的聲音**還沒到玩家耳朵**。中間的路徑：

```
混音緩衝區 → 作業系統音訊堆疊 → （藍牙編碼／傳輸／解碼）→ DAC → 擴大 → 喇叭／耳機 → 空氣
```

方向：**玩家聽到的比程式認為的晚。**

### 1.2 input path latency（記為 `I`）

玩家實際按下的瞬間，程式**還沒收到**。中間的路徑：

```
物理接觸 → 感測與去彈跳 → 裝置韌體 → （無線傳輸）→ OS 輸入堆疊 → 應用程式輪詢／事件
```

方向：**程式收到的比玩家實際按的晚。**

### 1.3 display latency（記為 `D`）

畫面算完到玩家看見之間也有延遲（合成、緩衝、面板響應、電視影像處理）。方向：**玩家看到的比程式畫的晚。**

`D` 常被忽略，但它是「為什麼兩個 offset 不能合成一個」的關鍵項之一（§2.3）。

### 1.4 三者互相獨立

| | 來源硬體 | 玩家換裝備時 |
|---|---------|------------|
| `A` | 音訊輸出裝置（喇叭／有線耳機／藍牙耳機／電視） | 換耳機就變 |
| `I` | 輸入裝置（鍵盤／有線控制器／藍牙控制器／觸控） | 換控制器就變 |
| `D` | 顯示裝置與合成路徑（螢幕／電視／串流） | 換螢幕就變 |

三者可以任意組合。**藍牙耳機 + 有線鍵盤**（`A` 大、`I` 小）和**有線耳機 + 觸控**（`A` 小、`I` 大）是完全相反的狀況，任何單一參數都無法同時服務這兩種玩家。

---

## 2. 代數模型（本檔核心，`HIGH`——可自行推導）

### 2.1 符號與設定

- `songTime`：權威時間，即每幀查詢到的音訊播放位置（`rhythm-general.md` §3.2）
- `t_n`：譜面上某個 note 的名義時間
- 假設時間軸無漂移（漂移屬另一個問題，見 `rhythm-general.md` §2.4）

### 2.2 判定需要的修正量 = `A + I`

追蹤一個「完美玩家」——他在**聽到**拍點的瞬間按下：

```
1. 譜面位置 t_n 的聲音，到達耳朵的時刻是 t_n + A（以 songTime 尺度計）
2. 玩家在該瞬間按下
3. 程式收到該輸入時，songTime 已經是 t_n + A + I
4. 若直接用 songTime 判定：誤差 = (t_n + A + I) − t_n = A + I（判為「慢」）
```

**所以判定要扣掉 `A + I`。** 注意 `A` 也在裡面——玩家反應的是**已經延遲了 `A` 的聲音**，這一段延遲同樣算在判定誤差裡。

### 2.3 畫面需要的修正量 = `A − D`

要讓「眼睛看到 note 到判定線」與「耳朵聽到拍點」同時發生：

```
在牆鐘時刻 w 算出的畫面，會在 w + D 才被看見
在 w + D 那一刻，耳朵聽到的譜面位置是 songTime(w) + D − A

因此這一幀應該把「譜面位置 songTime(w) − (A − D)」畫在判定線上
→ t_visual = songTime_now − (A − D)
```

直覺檢查：`A > D` 時修正量為正，`t_visual` 變小，note 距判定線更遠、更晚抵達——**聲音晚，畫面就要跟著晚**，方向正確。

### 2.4 為什麼單一參數必然錯（關鍵結論）

兩種用途需要的修正量不同：

```
判定需要： C_judge  = A + I
畫面需要： C_visual = A − D

差距 = C_judge − C_visual = (A + I) − (A − D) = I + D
```

**單一參數 `C` 無法同時滿足兩者，除非 `I + D = 0`。** 而 `I` 與 `D` 都是非負且通常不小，所以單一參數必然對其中一種用途錯了 `I + D`。

玩家的實際體感就是：**照畫面打會被判 miss，照聲音打畫面看起來不對**。他調滑桿只能在兩者之間選一邊，永遠找不到「都對」的位置——因為那個位置在單參數模型裡不存在。

**量化兩個真實情境**（`A`／`I`／`D` 的值為 `UNVERIFIED` 示意值，必須實測；代數為 `HIGH`）：

| 情境 | `A` | `I` | `D` | `C_judge` | `C_visual` | 單參數的錯誤量 |
|------|-----|-----|-----|-----------|------------|--------------|
| 藍牙耳機 + 有線鍵盤（桌面） | 200 | 5 | 16 | 205 | 184 | 21 ms |
| 有線耳機 + 觸控（手機） | 20 | 60 | 33 | 80 | −13 | 93 ms |
| 電視喇叭 + 無線控制器（主機） | 90 | 40 | 50 | 130 | 40 | 90 ms |

第二列有兩個重點：

1. **錯誤量 93 ms**，是多數 Perfect 窗的四、五倍——不是微調範圍，是「完全不對」的量級
2. **`C_visual` 是負數**（因為 `D > A`）。若你的 offset 設定 UI 把下限鎖在 0，這個裝置組合**在你的遊戲裡永遠無法正確校正**。這是一個一行程式碼造成的、只在特定硬體上出現的結構性缺陷

> ⚠️ **offset 設定必須允許負值。** 顯示延遲大於音訊延遲是常見情況（電視遊戲模式關閉、串流、觸控裝置），把範圍夾在非負會讓這些玩家無法校準。

### 2.5 建議的參數化（兩個獨立參數，各自對應一個量測程序）

不要用「一個 offset 再加一個微調」，用**兩個各自可獨立量測的參數**：

```
audioOffset ≡ A − D      # 音訊視覺同步偏差
judgeOffset ≡ A + I      # 聲音到被辨識輸入的總往返

# 用途一：畫面
t_visual = songTime_now - audioOffset

# 用途二：判定
t_judge  = songTime_at_input_event - judgeOffset
error    = t_judge - t_n            # >0 慢, <0 快
```

這樣每個參數**正好等於一個校正程序直接量到的值**（§3），不需要中間換算，也不會有人搞錯該加還是該減。

若你的 UI 沿用業界常見的「audio offset + input offset」兩欄，等價關係是：

```
inputOffset = judgeOffset - audioOffset = (A + I) - (A - D) = I + D
```

**注意：這個 `inputOffset` 的物理意義是 `I + D`，不是單純的輸入延遲。** 這不是問題（數學上等價），但文件與變數註解要寫對，否則後續維護者會用錯誤的心智模型去改它。

### 2.6 符號慣例與防呆檢查

號誌搞反是這個領域的頭號 bug，而且症狀是「調了之後更糟」，很容易被誤判成別的問題。定義：

- **offset 為正 = 玩家經驗到的比程式名義上的晚**（延遲都是正的）
- **修正一律用減法**（見 §2.5 的兩式）

上線前的兩個防呆檢查（可寫成開發選單的斷言）：

```
1. 把 audioOffset 調大 → 畫面上的 note 應該「更晚」到判定線
2. 把 judgeOffset 調大 → 同一個按鍵時機應該被判得「更早」（early 方向移動）
```

若行為相反，就是號誌錯了。**不要靠感覺調到「好像對了」——那通常是兩個號誌都錯而互相抵消，換一台裝置就會暴露。**

---

## 3. 兩段式校正流程（可實作）

### 3.1 核心設計：兩次都用「敲擊」，不要用主觀同時性判斷

常見做法是讓玩家拖滑桿直到「閃光和click看起來同時」。問題：**人類判斷視聽同時性有偏誤且容差很寬**（數十毫秒量級，`UNVERIFIED`——屬心理物理學範疇），玩家會把滑桿停在一個很寬的區間裡的任意位置。

更穩健的做法是**兩種模式都讓玩家敲擊**，取殘差中位數：

```
模式 A（只有聲音，畫面不給拍點提示）：
  玩家聽節拍器敲擊
  殘差 r_A = 收到輸入時的 songTime − 最近拍點
           = A + I                        ← 這正好是 judgeOffset

模式 V（只有畫面，靜音）：
  玩家看視覺節拍器敲擊
  殘差 r_V = D + I

兩者相減：
  r_A − r_V = (A + I) − (D + I) = A − D    ← 這正好是 audioOffset
```

**兩個參數都拿到了，而且完全沒有用到主觀的視聽同時性判斷。** 玩家自己的運動延遲 `I` 出現在兩式中，相減時自動消掉——這是這個設計的關鍵好處。

推導屬 `HIGH`（純代數）。

**已知限制（`MEDIUM`）：** 人對聽覺節拍的預期性（entrainment）通常強於視覺節拍，所以 `r_V` 可能帶有額外偏誤，使 `audioOffset` 的估計不如 `judgeOffset` 可靠。緩解方式：

- 視覺節拍器用**連續移動的標記**（例如等速移動撞線），不要用瞬間閃光——連續運動可預期，離散閃光只能反應
- 兩種模式都用**慢速**（見 §3.2）
- 允許玩家在自動校正後手動微調 `audioOffset`（這個參數的容錯較寬，判定不受它影響）

**若只能做一段校正：做模式 A。** 判定錯會直接讓玩家打不到，畫面偏一點還能玩。此時 `audioOffset` 只能用平台回報的延遲值推估——那是近似，要在 UI 上說明並保留手動微調。

### 3.2 節拍間隔必須夠慢（別名問題）

殘差計算要把每個敲擊指派到「最近的拍點」。若延遲超過半個拍距，**指派會錯到下一拍**，量到的殘差符號還會反過來：

```
拍距 500 ms（120 BPM），真實延遲 300 ms
→ 300 ms > 250 ms（半個拍距）
→ 敲擊被指派給下一拍，殘差變成 −200 ms
→ 校正結果完全錯誤，而且看起來是個「合理」的小負數，不會觸發任何警訊
```

**規則：拍距 ≥ 2 × 預期最大延遲。**

```
藍牙音訊延遲可能達 300 ms 量級（UNVERIFIED，需實測）
→ 拍距 ≥ 600 ms；取安全值 1,000 ms（60 BPM）→ 可無別名處理到 ±500 ms 延遲
```

更保險的替代設計：**孤立單擊 + 長間隔**，每個間隔只接受一次敲擊，完全消除指派歧義。代價是校正時間變長。

### 3.3 取樣設計

```
總拍數      ：N_total = 20（1,000 ms 拍距 → 約 20 秒）
丟棄前段    ：前 4 拍不計（玩家需要跟上節拍）
可用樣本    ：n = 16
```

丟棄前段是必要的：玩家頭幾拍還在對齊，殘差偏大且偏向一邊，會污染估計。

### 3.4 校正 UI 必須回報品質

只給玩家一個「校正完成」是不夠的——他無法知道自己校得準不準。回報三項：

| 顯示 | 來源 | 給玩家的意義 |
|------|------|------------|
| 校正值 | 中位數（§4.1） | 「你的延遲大約是 X ms」 |
| 一致度 | 由 MAD 推估的 σ̂（§4.3） | 「你的敲擊穩定度」——σ̂ 大代表這次校正不可信 |
| 是否需重做 | 由 SE 判定（§4.4） | 明確的「建議重新校正」而不是讓他自己猜 |

不回報一致度的後果：玩家隨便亂敲也會得到一個看似正常的數字，然後帶著錯誤的 offset 玩整款遊戲，並認為遊戲判定有問題。

---

## 4. 校正資料的統計處理

### 4.1 取中位數，不要取平均（`HIGH`）

校正資料**必然含離群值**：玩家漏拍、分心、手滑、多按一次。離群值的量級可達半個拍距。

```
拍距 1,000 ms → 單一離群值的殘差誤差可達 500 ms
樣本數 n = 16，其中 1 個離群值偏離 500 ms：

平均值被推移 = 500 / 16 = 31.3 ms
中位數被推移 = 0（只要離群值少於半數）
```

**31.3 ms 大於多數 Perfect 判定窗。** 也就是說，**一次漏拍就足以讓平均值法的校正失效，而玩家完全不會察覺**——因為結果看起來還是個合理的數字。

中位數的**崩潰點（breakdown point）是 50%**：只要離群值少於一半，估計值就不會被任意拉走。這是穩健統計的標準結果（`HIGH`）。

不需要額外做離群值剔除——中位數配 MAD（§4.3）已經處理了。若仍想剔除（例如把偏離超過半拍距的樣本標為漏拍並提示玩家），那是為了**回報品質**，不是為了修正中位數。

### 4.2 一定要用原始殘差，不要用判定後的資料

蒐集殘差時**不要套用判定窗**。若只記錄「被判為命中」的敲擊，資料會被截斷在窗邊界內，中位數被拉向窗中心——你會量到一個偏向零的假結果，而且判定窗愈窄偏差愈大。

校正模式應該接受**所有**敲擊並記錄原始殘差，判定窗在校正階段完全不參與。

### 4.3 用 MAD 估計散佈（`HIGH`）

```
MAD = median(|r_i − median(r)|)
σ̂   = 1.4826 × MAD          # 常態分佈下與標準差一致的換算常數
```

用 MAD 而非樣本標準差，理由和 §4.1 相同：標準差本身會被離群值嚴重放大，一個 500 ms 的離群值會讓 σ̂ 完全失去意義。

### 4.4 樣本數需求（`HIGH`）

中位數的漸近標準誤（常態分佈下）：

```
SE_median = 1.2533 × σ / √n
```

反推所需樣本數：

```
n = (1.2533 × σ / SE_target)²
```

設定 `SE_target`：校正誤差應遠小於 Perfect 窗，取 `SE_target = W / 5`。以 `W = ±20 ms` 為例，`SE_target = 4 ms`：

| 玩家一致度 σ̂ | 所需 n | 說明 |
|-------------|-------|------|
| 10 ms | 10 | 穩定的玩家，16 拍綽綽有餘 |
| 20 ms | 40 | 需要更長的校正，或提示玩家重做 |
| 30 ms | 89 | 不切實際——應直接判定這次校正不可用 |

**實作建議：** 先收 16 個樣本並算 σ̂，再判斷：

```
n_required = (1.2533 × σ̂ / (W / 5))²

if n_required ≤ 16:      校正完成
elif n_required ≤ 40:    延長校正，繼續收樣本
else:                    提示「敲擊不夠穩定，建議重新校正」並說明可能原因
```

這比用一個硬編的門檻（例如「σ̂ > 30 ms 就重做」）好，因為它會隨你的判定窗自動調整——寬窗的遊戲不需要那麼精準的校正。

---

## 5. 儲存與裝置 profile

### 5.1 offset 必須依裝置組合儲存

`A` 取決於音訊輸出裝置、`I` 取決於輸入裝置、`D` 取決於顯示裝置（§1.4）。所以：

```
profile key = (音訊輸出裝置識別, 輸入裝置識別)
儲存值      = { audioOffset, judgeOffset, σ̂, 校正時間戳, 樣本數 }
```

存 `σ̂` 與樣本數的用途：之後可以告訴玩家「你上次在這組裝置上的校正品質不佳，要不要重做」。

設定持久化的架構（存檔格式、遷移、雲端同步）交叉引用 `kiro-game-systems-expert`。

### 5.2 必須偵測音訊路由變更

插拔耳機、藍牙連線／斷線會讓 `A` 改變數十至數百毫秒，**既有 offset 立即失效**。處理方式：

```
偵測到輸出裝置變更
  → 若該裝置有既存 profile：自動切換，並在畫面上明示已切換
  → 若沒有：提示校正；曲中發生時不要強制中斷，用平台回報值暫代並在結算時提示
```

這是一個玩家絕對會遇到、但很少被實作的情境：戴著藍牙耳機玩到一半沒電、切到手機喇叭，如果 offset 沒跟著換，玩家會以為遊戲壞了。

### 5.3 不要出貨「一個全平台預設值」

可以有預設值，但要：

- **依平台分別給**，而不是一個全域數字
- 明確標示為**估計值，未經校正**
- 首次進入遊戲時就引導校正，不要等玩家自己去設定選單找

若平台提供回報的輸出延遲值（各平台 API 是否提供、名稱為何、以官方文件為權威），可以用它當**初始估計**，但不要當最終值——回報值常不含藍牙傳輸段或喇叭端的 DSP 處理，會低估。差異的量測方式見 `verification-policy.md` §2。

### 5.4 保留手動微調

自動校正給起點，手動滑桿給收尾。理由：

- 玩家的敲擊習慣有個人偏誤（有人習慣搶拍），自動校正會把它算進 offset，而部分玩家寧可自己調
- 換曲風或難度時，部分玩家會想微調
- 自動校正失敗時（環境吵、手邊沒有安靜空間）需要退路

微調滑桿的範圍必須含負值（§2.4），步進建議 1 ms，並即時顯示效果。

---

## 6. 常見錯誤對照

| 錯誤 | 症狀 | 修正 |
|------|------|------|
| 只有一個 offset 參數 | 照畫面打會 miss，照聲音打畫面不對 | §2.5 分成兩個 |
| offset 範圍夾在非負 | 特定裝置（`D > A`）永遠校不準 | §2.4 允許負值 |
| 校正取平均值 | 校正結果不穩定，偶爾偏掉數十 ms | §4.1 改中位數 |
| 校正只記錄命中的敲擊 | 校正值系統性偏向零，窄窗更明顯 | §4.2 用原始殘差 |
| 校正節拍太快（120 BPM 以上） | 高延遲裝置量到反號的小值 | §3.2 拍距 ≥ 2× 最大延遲 |
| 沒丟棄前幾拍 | 校正值偏向一邊 | §3.3 丟棄前 4 拍 |
| 不回報校正品質 | 玩家帶著壞 offset 玩整款遊戲 | §3.4 回報 σ̂ 與建議 |
| 全域單一 offset，不分裝置 | 換耳機後全部重來 | §5.1 per-device profile |
| 不處理耳機插拔 | 曲中突然全部 miss | §5.2 偵測路由變更 |
| 用 offset 想修漂移 | 調不好，怎麼調都是「前面對後面錯」 | `rhythm-general.md` §2.4——根因不在 offset |
| 號誌反了但靠感覺調到「好像可以」 | 換裝置就爆 | §2.6 兩個防呆檢查 |

---
inclusion: auto
---

# 語言慣例（繁體中文／台灣）

<!-- File Purpose / 本檔案用途: Language and terminology conventions - Traditional Chinese (Taiwan) usage, which rhythm-game terms stay in English, unit and formula presentation, confidence-level phrasing. / 語言慣例，涵蓋台灣技術用語、保留原文的專有名詞、時間單位與數值寫法、公式呈現、錯誤訊息引用、信心等級措辭、排版。 -->

> **English summary**: Applies whenever text is produced. **This Power responds in whichever language the developer writes in** — this file governs the conventions when that language is Chinese, and its unit, formula, and confidence-level rules apply regardless of language. Contents: (1) language selection and the Traditional Chinese default when no preference is detectable; (2) Taiwan-specific technical vocabulary; (3) which terms **stay in English** — including `note`, `offset`, `beat`, `BPM`, `jack`, `chord`, and all API names, parameter names, and enum values, which are quoted verbatim and never translated — plus which terms get a Chinese gloss on first use and English thereafter; (4) **time unit and numeric conventions**: how to write milliseconds, how to express signed values and ranges (`±20 ms` rather than ambiguous forms), and percentage versus percentage-point usage — a distinction that matters throughout this Power because hit-rate changes are stated in percentage points; (5) formula presentation, so derivations stay checkable by the reader; (6) how to quote error messages and identifiers; (7) **phrasing for the three confidence levels** `HIGH` / `MEDIUM` / `UNVERIFIED`, so the distinction survives translation and does not soften into vagueness; (8) typographic conventions.

本指引規範本 Power 產出文字時的用語與呈現方式。目的是讓輸出與呼叫端專案（`kiro-multi-agent-game-studio`）及其他 Power 的文件風格一致，避免同一份設計文件裡出現兩種術語系統。

---

## 1. 語言選擇

- **回應使用者所使用的語言。** 使用者用英文問就用英文答
- **無法判斷時預設繁體中文（台灣）**
- 使用者用簡體中文時，回應簡體中文，但**技術術語仍用該地區慣用詞**，不要混用兩地用語

---

## 2. 台灣技術用語

| 用 | 不用 |
|---|-----|
| 貼圖 | 纹理／材质贴图 |
| 網格 | 网格模型（mesh 可保留原文） |
| 匯出／匯入 | 导出／导入 |
| 效能 | 性能 |
| 記憶體 | 内存 |
| 預設值 | 默认值 |
| 程式 | 程序 |
| 檔案 | 文件 |
| 資料夾 | 文件夹 |
| 執行緒 | 线程 |
| 緩衝區 | 缓存区 |
| 取樣率 | 采样率 |
| 延遲 | 时延 |
| 幀／影格 | 帧（「幀」可用，指影片影格時「影格」較清楚） |
| 迴圈 | 循环（音訊 loop 可保留原文） |
| 佇列 | 队列 |
| 變異數／標準差 | 方差／标准偏差 |
| 中位數 | 中值 |
| 百分位 | 分位点 |

---

## 3. 保留原文的專有名詞

節奏遊戲的術語多數沒有穩定的中文譯名，**硬翻會讓使用者搜不到資料**。以下一律保留原文：

### 3.1 一定保留原文

```
BPM、NPS、IOI、offset、jitter、onset、tempo map、beatmap、chart
combo、jack、chord、lane、hold、tap、scroll speed
Perfect／Great／Good／Miss（判定等級名稱）
MAD、SE、ULP、ppm
```

### 3.2 首次出現時加中文說明，之後用原文

```
timing window（判定窗）
audio offset（音訊延遲補正）
input offset（輸入延遲補正）
jack（同鍵連打）
IOI（inter-onset interval，相鄰 note 間隔）
NPS（notes per second，每秒 note 數）
breakdown point（崩潰點）
entrainment（節奏同步／跟拍）
```

### 3.3 note 這個字

`note` 在節奏遊戲中指「玩家要打的一個物件」，**保留原文**，不要譯成「音符」——音符是音樂的概念，note 是遊戲物件，兩者不一定一對一（一個音符可能對應多個 note，一個 note 也可能對應和弦）。這個區別在和 `audio-team` 溝通時很重要。

### 3.4 API 名稱、參數名、enum 值一律照原文

```
✅ AudioContext.outputLatency、AVAudioSession、deltaTime、songTime
❌ 音訊內容.輸出延遲
```

---

## 4. 時間單位與數值

### 4.1 單位

```
毫秒寫 ms，不寫「毫秒」以外的縮寫（不用 msec、mS）
秒寫 s 或「秒」
數值與單位之間空一格：16 ms、48 kHz、180 秒
Hz、kHz 大小寫照標準寫法（不寫 KHZ、khz）
ppm 用於相對誤差，不譯
```

### 4.2 正負與範圍

```
判定窗用 ±：±16 ms（表示前後各 16 ms）
範圍用波浪號或 to：1.3～1.6 倍
不要寫成「16ms 左右」——節奏遊戲的數字要精確，「左右」會被當成可以隨意調
```

### 4.3 百分比

```
比率變化用「個百分點」，不要只寫 %：
✅ Perfect 率下降 4.44 個百分點
❌ Perfect 率下降 4.44%（會被誤解為相對下降 4.44%）
```

這個區別在討論判定窗與抖動的影響時很重要——相對變化與絕對變化差很多。

---

## 5. 公式呈現

**公式一律放程式碼區塊，讓使用者可以複製去驗算：**

```
drift(t) = per_frame_error × fps × t
         = 0.1 ms × 60 × 180 s
         = 1,080 ms
```

規則：

- **給公式，也給代入過程與結果**——只給公式使用者要自己代，只給結果使用者無法驗證
- **每個符號都要定義**，不要出現未說明的變數
- **乘號用 `×`**，除號用 `/`，指數用 `^` 或上標，平方根用 `√`
- **千分位加逗號**（1,080 ms、500,500），避免看錯位數
- 中間結果保留足夠位數，最終結果再四捨五入，並說明取幾位

---

## 6. 錯誤訊息與引用

- **錯誤訊息照原文引用，不要翻譯**

```
✅ 收到 "Unknown action: manage_audio" 時，以錯誤訊息列出的合法值為準
❌ 收到「未知的動作」時
```

理由：使用者要用原文去搜尋、去對照官方文件；翻譯過的訊息搜不到。

- **引用官方文件時寫來源名稱與該查的章節，不要編造 URL**

```
✅ 查 Web Audio API 規格中 AudioContext 的 outputLatency 屬性定義
❌ 見 https://example.com/webaudio/outputLatency
```

---

## 7. 信心等級的措辭

三個等級一律用固定標記，不要用「大概」「應該」這類模糊詞：

| 標記 | 措辭範例 |
|------|---------|
| `HIGH` | 「這是均勻分佈的標準差公式，可自行驗算」 |
| `MEDIUM` | 「這是常見做法，理由是 X；若你的 Y 不同則應調整」 |
| `UNVERIFIED` | 「這個數字屬 `UNVERIFIED`，**必須用你自己的實測資料取代**」 |

**延遲數字一律 `UNVERIFIED` 且附上量測方法**，不要只標等級就結束——使用者需要知道怎麼取得真值。

避免的措辭：

```
❌ 「業界一般設 ±16 ms」          ← 沒有來源、沒有推導、沒有適用條件
❌ 「建議注意延遲問題」            ← 零資訊
❌ 「這個值應該可以」              ← 沒有判準
✅ 「W = z·σ_p，取 z = 1.96（95%）、σ_p = 10 ms（UNVERIFIED，需實測）→ ±20 ms；
    但須通過 σ_j ≤ 0.15 W 檢查，該檢查需要你實測的抖動值」
```

---

## 8. 排版

- 中文與英文／數字之間空一格，與呼叫端專案及既有 Power 文件一致（例如「使用 60 fps 時的 σ_j 約 4.81 ms」）
- 中文使用全角標點（，。：；），全角標點前後不再加空白
- 表格優於長段落：只要是「多項對照」就用表格
- 交叉引用用檔名加節號：`` `timing-windows.md` §4.5 ``
- **不要在多份 steering 重複同一段內容**——重複的內容會各自漂移，改一份忘另一份。需要時交叉引用

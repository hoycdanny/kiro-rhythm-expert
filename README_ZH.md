# 音樂節奏遊戲專家

[English](README.md) | [繁體中文](README_ZH.md) | [简体中文](README_CN.md) | [日本語](README_JP.md) | [한국어](README_KR.md)

> **語言說明**：README 提供 5 種語言版本，各語言的範例與推導刻意保持平行對應。steering 檔案（領域知識本體）以繁體中文撰寫，每份檔案開頭附英文摘要。本 Power 會以開發者使用的語言回覆。若遇到語言障礙，歡迎開 issue。

把你的 IDE 變成節奏遊戲的系統設計顧問。本 Power 涵蓋節奏遊戲中「做錯就不能玩」而不只是「手感差一點」的那些部分：**權威時間軸的建立**、判定窗推導、audio offset 與 input offset 的分離與校正、譜面時間表示、難度量化、分數與連段結構，以及平台音訊延遲的結構性特性。

節奏遊戲和其他類型有一個根本差異：**它的正確性是可量化的**。判定窗、延遲、抖動、密度都是有單位的數字，錯了就是不能玩。因此本 Power 的重點不是給你慣例值，而是給**你可以代入自己參數重算的推導式**，以及判斷某個設計在你的目標硬體上「是否可能公平」的方法。

## 顧問，不是加速器

這是一個 **Knowledge Base Power**，不含 MCP server，也不產出引擎程式碼。這個定位會實際改變回應方式：

| 被問到 | 加速器會 | 本 Power 會 |
|---|---|---|
| 「判定窗該設多少 ms」 | 給 ±16／±40／±80 一組數字 | 先問目標平台與輸入方式，因為平台抖動會吃掉判定窗；再給推導式，並判斷該窗在該平台上是否公平 |
| 「怎麼做遊戲計時」 | 示範 `deltaTime` 累加 | 指出那是結構性錯誤，算出累積誤差量級，改用音訊播放位置為權威 |
| 「offset 怎麼做」 | 加一個滑桿讓玩家調 | 說明兩者是不同來源、不同方向的參數，合成一個會讓某些裝置組合永遠校不準 |
| 成功標準 | 音樂會播、note 會掉、判定有反應 | 你知道自己的判定在目標裝置上是否公平、offset 模型是否可校準、譜面在曲末是否還對得上 |

## 三條不可妥協的原則

**一、音訊時間軸才是唯一真相。** 判定、譜面推進、畫面呈現都必須以「每幀查詢到的音訊播放位置」為權威時間，不能用 frame 計數或 `deltaTime` 累加。音訊硬體時鐘與遊戲主迴圈是兩個獨立時鐘。量級：60 fps 下每幀只差 0.1 ms，3 分鐘後累積約 1.08 秒——是任何判定窗的數十倍。推導見 [`steering/rhythm-general.md`](steering/rhythm-general.md) §2。

**二、audio offset 與 input offset 是兩個參數，不能合成一個。** 兩者來源不同（音訊輸出路徑 vs 輸入裝置路徑）、影響對象不同（畫面對拍 vs 判定時間）。用單一參數時，兩種用途的需求會相差 `輸入延遲 + 顯示延遲`，在觸控或藍牙上可達數十毫秒，玩家被迫在「畫面對得上」與「判定對得上」之間二選一。代數推導見 [`steering/audio-input-offset.md`](steering/audio-input-offset.md) §2。

**三、每個數字都標信心等級。** 推導式與代數結論屬 `HIGH`（可自行驗算）；判定窗與難度的具體毫秒數、NPS 帶、人類時序精度屬 `MEDIUM` 或 `UNVERIFIED`（設計慣例，隨受眾與硬體變動）；**各平台的具體延遲數字一律 `UNVERIFIED`**，必須實測。

## 功能

每項能力放在獨立的 steering 檔案，需要時才載入。

- **顧問參與流程** — 回答任何數值前必須知道的四個前提（平台／輸入／譜面來源／UGC）、「判定怪怪的」的固定排查順序、回應結構、責任邊界
- **時間軸架構** — 累加式計時為何漂移與漂移多少、錨點加內插的架構與其誤差上界、哪些時機必須重新錨定、症狀對根因對照表
- **判定窗** — 從目標命中率與實測玩家精度反推窗寬、與平台抖動的量化關係、`σ_j ≤ 0.15 × W` 公平性規則、相鄰 note 的窗重疊約束
- **offset 校正** — audio／input／display 三種延遲的代數模型、為何單一參數可證明不足、兩段式校正流程、取中位數與離群值處理、取樣數推導
- **譜面設計** — 存 beat index 加 tempo map 而非絕對毫秒、BPM 精度是曲末漂移的頭號原因、密度曲線與音樂結構的對應、可讀性、UGC 驗證閘門
- **難度分級** — NPS 涵蓋與未涵蓋什麼、讓分級誠實的補充指標（峰值 NPS、jack ratio、lane 分佈熵、chord density、min IOI、模式轉換率）、階梯間距、用通關率驗證分級
- **分數與連段** — 分數分解為準確率與連段、無上限連段乘數的二次爆炸、判定權重如何影響鑑別力、等第門檻與抖動雜訊的關係
- **平台延遲** — 音訊與輸入延遲的結構性來源、緩衝區大小取捨（緩衝區同時是音訊執行緒的截止時間）、藍牙的結構性事實、per-device profile 與路由變更處理
- **驗證政策** — 端到端延遲的量測方法與所需解析度、抖動取樣數推導、可進 CI 的曲末同步自動檢查，以及明確列出哪些事沒有真人就無法驗證

## 架構

本 Power 服務的上游專案採兩層架構：**agent 是組織層**（誰做、何時做、用什麼 Contract 交付給誰），**Power 是領域知識層**（這個領域實際上要怎麼正確做）。

```
開發者（自然語言）
    → AI 層（agent：意圖理解、規劃、委派）
        → Kiro Power（本 repo：領域知識）
            → 引擎 agent 與其 accelerator Power（實作）

kiro-rhythm-expert（知識層）
├── POWER.md      → 入口文件：顧問定位、onboarding、steering 索引、能力邊界
├── steering/     → 10 份領域知識檔案，需要時載入
├── templates/    → 待填的產出範本（延遲預算、判定窗預設、譜面 schema、檢查清單）
├── workshop/     → 可複製貼上的實作演練
└── hooks/        → 選用的 Steering-First 強制 hook
```

知識放在 Power 而不是 agent prompt 的理由是實證的。上游專案的 `unity-team` prompt 曾累積 **7 處實際不存在的 API**，其中「連線自檢先讀 `project_info`」還是基於一個不該假設存在的 resource。手抄在 prompt 裡的工具與領域知識會過時；放在 Power 裡才能獨立於消費它的專案持續更新。

**所以不要把本 repo 的內容複製回 agent prompt。** agent 需要時會來讀。

## 前置需求

- 已安裝 [Kiro IDE](https://kiro.dev/docs/getting-started/installation)
- 一個節奏遊戲專案，或一個節奏遊戲的設計問題

就這些。本 Power 沒有 MCP server、沒有 Node 依賴、沒有 build 步驟。它是知識，不是工具。

## 安裝

開啟 Kiro → 左側面板點 Powers 圖示 → 點「+」→ 選「Add Custom Power」→ 選擇本專案根目錄。

或從來源安裝：`https://github.com/hoycdanny/kiro-rhythm-expert`

安裝後確認 `~/.kiro/powers/installed/kiro-rhythm-expert/` 底下有 `POWER.md` 與 `steering/`。

### 選用：安裝 Steering-First hook

本 Power 的價值取決於「回答之前有真的讀對應的 steering」。附帶的 hook 會在每一輪強制這件事。

```bash
mkdir -p .kiro/hooks
cp hooks/rhythm-steering-first.kiro.hook .kiro/hooks/
```

> 若你的 Kiro 版本只讀 `.kiro/hooks/` 底下的 `.json`，複製後改名為 `rhythm-steering-first.json` 即可，內容是同一份 JSON。
>
> **已知限制**：hook 在 subagent 委派中不會觸發。若你透過多 agent 管線呼叫本 Power，Steering-First 只能靠 `POWER.md` 裡寫的行為規範自律。這件事選擇寫明而不是繞過，因為假裝它不存在更糟。

### 驗證安裝

問一個「答對就必須讀過 steering」的問題：

```
我的節奏遊戲開頭是同步的，但到曲末就跑掉了。根因是什麼？
```

正確的回應會指出累加式計時（或整數化的 BPM）是結構性根因、算出漂移量級，並說明 offset 校正救不了漂移——因為 offset 是常數，漂移是時間的函數。**如果回應只叫你去調 offset，那就是沒讀到 steering。**

## 使用方式

用自然語言問就好，本 Power 會自己決定該套哪一份 steering。

### 範例提問

```
「手機觸控的節奏遊戲，Perfect 窗該設多少？」
「我的譜面為什麼愈到曲末愈不同步？」
「offset 校正流程要怎麼設計，玩家才真的能完成？」
「玩家說明明按到卻判 miss，我該從哪裡查？」
「4 級判定在藍牙耳機上公平嗎？」
「note 時間該怎麼存，才能改 BPM 不用重做譜面？」
「我的連段乘數沒有上限，這對排行榜有什麼影響？」
「校正流程要取幾個樣本，結果才可信？」
```

注意其中大多數問題「不知道你的平台與輸入方式就沒有答案」。被反問是正常的。

### 好的回答長什麼樣

數值問題的回答有固定結構：推導式、代入的假設與其信心等級、結果與適用範圍、哪個假設最脆弱、以及怎麼驗證。例如：

```
目標：讓 σ_p = 10 ms 的熟練玩家達到約 95% Perfect
公式：W = z · σ_p，95% 雙尾對應 z = 1.96
      W = 1.96 × 10 ms ≈ ±20 ms

假設：σ_p = 10 ms 為熟練玩家的敲擊標準差 → UNVERIFIED，必須實測你的受眾
      玩家誤差近似常態 → MEDIUM（真實分佈常右偏）

適用：僅當該平台抖動 σ_j ≤ 0.15 × 20 = 3 ms
      行動裝置通常達不到 → 該平台需放寬或接受分數雜訊

失效條件：受眾若是休閒玩家（σ_p 可能 35 ms 以上），±20 ms 會讓
         Perfect 率掉到 2Φ(20/35)−1 ≈ 43%，體感上會被認為「判定很機車」

驗證：依 verification-policy.md §1 量測該平台端到端延遲與抖動，
      再回頭確認 σ_j 是否滿足上式
```

## Workshop

一步一步的實作演練，每一步都是可以直接複製貼上的 prompt。

| Workshop | 你會做出什麼 |
|---|---|
| [`workshop/01-timeline-and-calibration.md`](workshop/01-timeline-and-calibration.md) | 先建立正確的權威時間軸，再做兩段式 offset 校正流程，最後推導出屬於你自己平台的判定窗，並做公平性檢查 |
| [`workshop/02-diagnose-desync.md`](workshop/02-diagnose-desync.md) | 診斷一個不同步的節奏遊戲，照固定的排查順序走，而不是憑感覺調參數 |

## Templates

`templates/` 底下是待填的產出範本。**所有延遲欄位刻意留空**——填上一個延遲數字就等於製造一份憑空捏造的規格。

| 目錄 | 內容 | 對應 steering |
|---|---|---|
| `templates/latency-budgets/` | 每個平台類別一份預算表（桌面、Android、iOS、主機、瀏覽器、街機），欄位留 null 待實測 | `platform-latency.md` §7 |
| `templates/timing-windows/` | 附推導的判定窗預設——2 級休閒、3 級標準、4 級競技、觸控行動 | `timing-windows.md` §2 |
| `templates/beatmap-schema/` | beat 加 tempo map 的譜面 JSON Schema，附含變速曲的範例 | `beatmap-authoring.md` §1、§3 |
| `templates/calibration/` | 兩段式校正流程設定與 per-device offset profile schema | `audio-input-offset.md` §3、§5 |
| `templates/difficulty-tiers/` | 難度階梯，含 NPS 帶與補充指標 | `difficulty-tiers.md` §3、§5 |
| `templates/verification/` | 延遲量測檢查清單、曲末同步檢查規格、UGC 驗證閘門 | `verification-policy.md` |

## 專案結構

```
kiro-rhythm-expert/
├── POWER.md                        # 給 AI 讀的入口文件
├── README.md                       # 本檔（另有 4 種語言版本）
├── steering/                       # 10 份領域知識檔案
│   ├── advisory-engagement.md      # 入口：回答之前該問什麼
│   ├── rhythm-general.md           # 時間軸架構（任何計時問題先讀這份）
│   ├── timing-windows.md           # 判定窗推導
│   ├── audio-input-offset.md       # 兩參數 offset 模型與校正
│   ├── beatmap-authoring.md        # beat + tempo map、密度、可讀性
│   ├── difficulty-tiers.md         # NPS 與 NPS 漏掉的指標
│   ├── scoring-and-combo.md        # 分數分解、連段、等第
│   ├── platform-latency.md         # 各平台延遲的結構性來源
│   ├── verification-policy.md      # 量測方法、來源權威順序、過期管理
│   └── language-zh-tw.md           # 語言與術語慣例
├── templates/                      # 待填的產出範本
├── workshop/                       # 實作演練
├── hooks/                          # 選用的 Steering-First hook
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── LICENSE
```

## 能力邊界

Knowledge Base Power 必須寫明自己做不到什麼，因為呼叫端的 agent 會照實轉述給使用者。

- **不做引擎實作。** 本 Power 提供時間軸架構、判定邏輯與 offset 模型的設計規格，不產出 Unity／Godot／Unreal／Cocos 的程式碼。各引擎音訊 API 的實際行為**以該引擎官方文件為權威**，本 Power 不覆寫。
- **無法替代真實裝置量測。** 端到端延遲與抖動只能在目標硬體上實測。本 Power 提供量測方法、所需解析度與取樣數推導，但**不提供任何裝置的實際延遲值**——全部標 `UNVERIFIED`。
- **不判斷譜面好不好玩。** 可以檢查譜面是否物理可打、密度是否符合難度帶、是否與 tempo map 對得上；**「打起來爽不爽」需要真人試玩**。交叉引用 `kiro-usability-expert`。
- **不涵蓋音樂本身。** 編曲、混音、母帶、音色選擇、樂器編寫屬 `audio-team` 搭配 `kiro-ableton-accelerator`。分界線：**BPM 與 tempo map 屬本 Power**（它是譜面的時間基準），編曲決策不屬。
- **不提供音樂授權意見。** 授權範圍、改編權、跨區發行的音樂權利都是法律問題，交叉引用 `kiro-game-compliance-expert`，並請諮詢當地律師。未取得授權就出貨是存續級的法律風險，且不在本 Power 範圍。
- **不做 onset detection 演算法實作。** 自動生成譜面涉及訊號處理，本 Power 可說明其輸出該如何接入 tempo map 與密度驗證，但演算法本身超出範圍。

## 接進 multi-agent studio

給 [kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio) 的使用者：

1. **安裝** Power（見上方安裝章節）
2. **`.kiro/steering/global/powers-registry.md`** — 在「Agent ↔ Power 對照表」加一列
3. **`rhythm-expert` 的 `.md`** — 加「領域知識來源」章節與「任務領域 → steering 檔案」對照表，並寫明規範衝突優先順序：**實際錯誤訊息 > Power > 本專案規範**
4. **刪掉 agent prompt 裡被本 Power 取代的手抄知識。** 這步最容易被跳過，但不刪就等於留了第二份會過時的副本，整個整合的意義就沒了。

**驗證方式**：用 subagent 委派該 agent 做一次診斷任務，要它回報「讀了哪些 steering、引用其中一句具體內容」。**答不出具體內容就是沒真的讀到。**

## 疑難排解

| 問題 | 原因與處理 |
|---|---|
| 沒問平台就直接給判定窗數字 | 沒讀 `advisory-engagement.md`。安裝 Steering-First hook，或明確要求「先讀 advisory-engagement.md」 |
| 把延遲數值當成事實引用 | 本 Power 的所有平台延遲數字依政策皆為 `UNVERIFIED`。改問量測方法，見 `verification-policy.md` §1 |
| steering 沒有載入 | 確認 `~/.kiro/powers/installed/kiro-rhythm-expert/steering/` 存在且有 10 份 `.md` |
| hook 沒有觸發 | hook 在 subagent 委派中不會觸發。確認是直接對話，且檔案放在 `.kiro/hooks/` 並使用你的 Kiro 版本讀得到的副檔名 |
| 建議與你的引擎音訊 API 衝突 | 引擎官方文件優先。本 Power 未宣稱驗證過任何引擎的實際行為，來源權威順序見 `verification-policy.md` §0.1 |
| 覺得太抽象，想要程式碼 | 這是刻意的，見能力邊界。實作請找對應引擎的 accelerator Power |

## 相關

- 上游專案：[kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio)
- 參考範本：[`kiro-slot-game-expert`](https://github.com/hoycdanny/kiro-slot-game-expert) — 結構刻意對齊，維護才不會分裂
- 結構標準：[`kiro-unity-accelerator`](https://github.com/hoycdanny/kiro-unity-accelerator)

## 貢獻

見 [CONTRIBUTING.md](CONTRIBUTING.md)。本 repo 最重要的一條規則：**沒有推導式或信心等級的數字不會被合併。**

## 授權

MIT，見 [LICENSE](LICENSE)。

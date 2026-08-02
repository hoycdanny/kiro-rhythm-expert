# 音樂節奏遊戲專家

`kiro-rhythm-expert` · Kiro Power · **Knowledge Base** 型態 · 優先度 **P2**

> ⚠️ **這個 repo 目前只有骨架，內容尚未撰寫。** 這份 README 就是它的建置規格——照著填就對了。

服務於 [kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio) 的 `rhythm-expert`。

---

## 這個 Power 要解決什麼

判定窗與 offset 校正是高度技術性的問題——做錯遊戲直接不能玩，而且有標準做法可循。**音訊時間軸才是唯一真相**（不能用 frame 計時）這一點常被寫錯。

## 為什麼知識要放在 Power 而不是 agent prompt

上游專案採兩層架構：**agent 是組織層**（誰做、何時做、用什麼 Contract 交付給誰），**Power 是領域知識層**（這個領域實際上要怎麼正確做）。

原因是實證的：該專案的 `unity-team` 曾在 prompt 裡累積 **7 處實際不存在的 API**（`manage_asset(list)`、`manage_editor(action:"build")`、`manage_graphics(get_rendering_stats)` 等），其中「連線自檢先讀 `project_info`」還是基於一個不該假設存在的 resource。手抄在 prompt 裡的工具與領域知識會過時；放在 Power 裡才能獨立於專案持續更新。

所以這個 repo 的內容**不要複製回 agent prompt**，agent 需要時會來讀。

## 規格

| 項目 | 內容 |
|------|------|
| Power 名稱 | `kiro-rhythm-expert` |
| 型態 | **Knowledge Base Power**（純知識，無 MCP） |
| MCP server | 無（`mcpServers` 留空或不放 `mcp.json`） |
| 受益 agent | `rhythm-expert` |
| 參考範本 | [`kiro-slot-game-expert`](https://github.com/hoycdanny/kiro-slot-game-expert) — 結構直接照抄，維護才不會分裂 |
| 建議 keywords | `rhythm, beatmap, timing window, audio offset, input latency, calibration, scoring` |

## 要寫的 steering 檔案（10 份）

Kiro 只會在需要時載入對應的 steering，所以**檔案要切得夠細、職責單一**，不要寫成一份大檔。

| 檔名 | 該寫什麼 | 完成 |
|------|---------|------|
| `advisory-engagement.md` | 該問：目標平台（延遲差異大）、輸入方式、譜面來源（自製/匯入） | ☐ |
| `rhythm-general.md` | 基準原則、**音訊時間軸才是唯一真相**（不要用 frame 計時） | ☐ |
| `timing-windows.md` | 判定窗設計（Perfect/Great/Good 的毫秒範圍）與難度的關係 | ☐ |
| `audio-input-offset.md` | audio offset 與 input offset 的差別、**校正流程設計**（讓玩家自己校） | ☐ |
| `beatmap-authoring.md` | 譜面設計原則、密度曲線、與音樂結構的對應 | ☐ |
| `difficulty-tiers.md` | 難度分級的量化指標（NPS、模式複雜度） | ☐ |
| `scoring-and-combo.md` | 分數/連段/評價系統設計 | ☐ |
| `platform-latency.md` | 各平台的音訊延遲特性與應對 | ☐ |
| `verification-policy.md` | 怎麼量測實際端到端延遲、判定窗是否合理的驗證方法 | ☐ |
| `language-zh-tw.md` | 語言慣例 | ☐ |

### 三份必備

1. **入口檔**（`advisory-engagement.md`）——`POWER.md` 要明確指示「任何任務先讀這份」
2. **`verification-policy.md`**——來源層級（官方文件 > 產業指引 > 社群）與「會過期的斷言清單」
3. **`language-zh-tw.md`**——語言慣例，沿用既有 Power

## 驗證來源

各引擎音訊 API 文件（低延遲播放路徑）、平台音訊延遲規格、公開的節奏遊戲判定設計資料。

> **每條可能過期的斷言都要標查核日期。** 這是既有 Power（`kiro-slot-game-expert`、`kiro-comfyui-accelerator`）最有價值的設計之一。

## `POWER.md` 該有什麼

```markdown
---
name: kiro-rhythm-expert
displayName: 音樂節奏遊戲專家
description: 節奏遊戲的 Kiro Power，涵蓋判定窗設計、audio/input offset 校正、譜面設計與平台延遲特性
keywords: [rhythm, beatmap, timing window, audio offset, input latency, calibration, scoring]
---

# 音樂節奏遊戲專家

## Overview
（這個 Power 提供什麼、AI 層與知識層怎麼分工）

## 能力邊界（Knowledge Base 型態必須有）
（這個 Power 做不到什麼——上游 agent 會照實轉述給使用者）

## Core Behaviors
- 語言：回應使用者使用的語言
- **Steering-First：動手前先讀對應的 steering**


## Steering 索引
（任務領域 → steering 檔名的對照表）

## Error Handling
（常見失敗情境與處理方式）
```



## 完成後怎麼接進 multi-agent studio

1. **安裝** Power：Kiro → Powers 面板 → 來源 `https://github.com/hoycdanny/kiro-rhythm-expert`
2. **`.kiro/steering/global/powers-registry.md`**：在「Agent ↔ Power 對照表」加一列
3. **`rhythm-expert` 的 `.md`**：加「領域知識來源」章節 + 「任務領域 → steering 檔案」對照表（照 `unity-team.md` 的格式抄），並寫明規範衝突優先順序：**實際錯誤訊息 > Power > 本專案規範**
4. **刪掉 agent prompt 裡被本 Power 取代的手抄知識** — 這步最容易被跳過，但不刪就等於留了第二份會過時的副本，整個整合的意義就沒了


**驗證方式**：用 subagent 委派該 agent 做一次診斷任務，要它回報「讀了哪些 steering、引用其中一句具體內容」。**答不出具體內容就是沒真的讀到。**

## 完成度檢查清單

- [ ] `POWER.md` 有 frontmatter（`name` / `displayName` / `description` / `keywords`）
- [ ] 有入口 steering，且 `POWER.md` 明確指示先讀它
- [ ] 有 `verification-policy.md`
- [ ] 每條可能過期的斷言都標了查核日期
- [ ] 明確寫出**能力邊界**（這個 Power 做不到什麼）

- [ ] 安裝後 `~/.kiro/powers/installed/kiro-rhythm-expert/` 有 `POWER.md` + `steering/`
- [ ] `powers-registry.md` 已加列
- [ ] 對應 agent 已加「領域知識來源」+ 對照表
- [ ] **agent prompt 裡被取代的手抄知識已刪除**
- [ ] subagent 診斷測試能引用 steering 裡的具體內容

## 相關

- 上游專案：[kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio)
- 完整建置規格（含全部 18 個尚缺 Power）：[`docs/missing-powers.md`](https://github.com/hoycdanny/kiro-multi-agent-game-studio/blob/main/docs/missing-powers.md)
- 參考範本：[`kiro-slot-game-expert`](https://github.com/hoycdanny/kiro-slot-game-expert)

## License

MIT

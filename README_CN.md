# 音乐节奏游戏专家

[English](README.md) | [繁體中文](README_ZH.md) | [简体中文](README_CN.md) | [日本語](README_JP.md) | [한국어](README_KR.md)

> **语言说明**：README 提供 5 种语言版本，各语言的示例与推导刻意保持平行对应。steering 文件（领域知识本体）以繁体中文撰写，每份文件开头附英文摘要。本 Power 会以开发者使用的语言回复。若遇到语言障碍，欢迎开 issue。

把你的 IDE 变成节奏游戏的系统设计顾问。本 Power 覆盖节奏游戏中「做错就不能玩」而不只是「手感差一点」的那些部分：**权威时间轴的建立**、判定窗推导、audio offset 与 input offset 的分离与校准、谱面时间表示、难度量化、分数与连击结构，以及平台音频延迟的结构性特性。

节奏游戏和其他类型有一个根本差异：**它的正确性是可量化的**。判定窗、延迟、抖动、密度都是有单位的数字，错了就是不能玩。因此本 Power 的重点不是给你惯例值，而是给**你可以代入自己参数重算的推导式**，以及判断某个设计在你的目标硬件上「是否可能公平」的方法。

## 顾问，不是加速器

这是一个 **Knowledge Base Power**，不含 MCP server，也不产出引擎代码。这个定位会实际改变回应方式：

| 被问到 | 加速器会 | 本 Power 会 |
|---|---|---|
| 「判定窗该设多少 ms」 | 给 ±16／±40／±80 一组数字 | 先问目标平台与输入方式，因为平台抖动会吃掉判定窗；再给推导式，并判断该窗在该平台上是否公平 |
| 「怎么做游戏计时」 | 演示 `deltaTime` 累加 | 指出那是结构性错误，算出累积误差量级，改用音频播放位置为权威 |
| 「offset 怎么做」 | 加一个滑块让玩家调 | 说明两者是不同来源、不同方向的参数，合成一个会让某些设备组合永远校不准 |
| 成功标准 | 音乐会播、note 会掉、判定有反应 | 你知道自己的判定在目标设备上是否公平、offset 模型是否可校准、谱面在曲末是否还对得上 |

## 三条不可妥协的原则

**一、音频时间轴才是唯一真相。** 判定、谱面推进、画面呈现都必须以「每帧查询到的音频播放位置」为权威时间，不能用 frame 计数或 `deltaTime` 累加。音频硬件时钟与游戏主循环是两个独立时钟。量级：60 fps 下每帧只差 0.1 ms，3 分钟后累积约 1.08 秒——是任何判定窗的数十倍。推导见 [`steering/rhythm-general.md`](steering/rhythm-general.md) §2。

**二、audio offset 与 input offset 是两个参数，不能合成一个。** 两者来源不同（音频输出路径 vs 输入设备路径）、影响对象不同（画面对拍 vs 判定时间）。用单一参数时，两种用途的需求会相差 `输入延迟 + 显示延迟`，在触控或蓝牙上可达数十毫秒，玩家被迫在「画面对得上」与「判定对得上」之间二选一。代数推导见 [`steering/audio-input-offset.md`](steering/audio-input-offset.md) §2。

**三、每个数字都标信心等级。** 推导式与代数结论属 `HIGH`（可自行验算）；判定窗与难度的具体毫秒数、NPS 带、人类时序精度属 `MEDIUM` 或 `UNVERIFIED`（设计惯例，随受众与硬件变动）；**各平台的具体延迟数字一律 `UNVERIFIED`**，必须实测。

## 功能

每项能力放在独立的 steering 文件，需要时才加载。

- **顾问参与流程** — 回答任何数值前必须知道的四个前提（平台／输入／谱面来源／UGC）、「判定怪怪的」的固定排查顺序、回应结构、责任边界
- **时间轴架构** — 累加式计时为何漂移与漂移多少、锚点加插值的架构与其误差上界、哪些时机必须重新锚定、症状对根因对照表
- **判定窗** — 从目标命中率与实测玩家精度反推窗宽、与平台抖动的量化关系、`σ_j ≤ 0.15 × W` 公平性规则、相邻 note 的窗重叠约束
- **offset 校准** — audio／input／display 三种延迟的代数模型、为何单一参数可证明不足、两段式校准流程、取中位数与离群值处理、采样数推导
- **谱面设计** — 存 beat index 加 tempo map 而非绝对毫秒、BPM 精度是曲末漂移的头号原因、密度曲线与音乐结构的对应、可读性、UGC 验证闸门
- **难度分级** — NPS 覆盖与未覆盖什么、让分级诚实的补充指标（峰值 NPS、jack ratio、lane 分布熵、chord density、min IOI、模式转换率）、阶梯间距、用通关率验证分级
- **分数与连击** — 分数分解为准确率与连击、无上限连击乘数的二次爆炸、判定权重如何影响鉴别力、评级门槛与抖动噪声的关系
- **平台延迟** — 音频与输入延迟的结构性来源、缓冲区大小取舍（缓冲区同时是音频线程的截止时间）、蓝牙的结构性事实、per-device profile 与路由变更处理
- **验证政策** — 端到端延迟的测量方法与所需分辨率、抖动采样数推导、可进 CI 的曲末同步自动检查，以及明确列出哪些事没有真人就无法验证

## 架构

本 Power 服务的上游项目采两层架构：**agent 是组织层**（谁做、何时做、用什么 Contract 交付给谁），**Power 是领域知识层**（这个领域实际上要怎么正确做）。

```
开发者（自然语言）
    → AI 层（agent：意图理解、规划、委派）
        → Kiro Power（本 repo：领域知识）
            → 引擎 agent 与其 accelerator Power（实现）

kiro-rhythm-expert（知识层）
├── POWER.md      → 入口文档：顾问定位、onboarding、steering 索引、能力边界
├── steering/     → 10 份领域知识文件，需要时加载
├── templates/    → 待填的产出模板（延迟预算、判定窗预设、谱面 schema、检查清单）
├── workshop/     → 可复制粘贴的实操演练
└── hooks/        → 可选的 Steering-First 强制 hook
```

知识放在 Power 而不是 agent prompt 的理由是实证的。上游项目的 `unity-team` prompt 曾累积 **7 处实际不存在的 API**，其中「连接自检先读 `project_info`」还是基于一个不该假设存在的 resource。手抄在 prompt 里的工具与领域知识会过时；放在 Power 里才能独立于消费它的项目持续更新。

**所以不要把本 repo 的内容复制回 agent prompt。** agent 需要时会来读。

## 前置需求

- 已安装 [Kiro IDE](https://kiro.dev/docs/getting-started/installation)
- 一个节奏游戏项目，或一个节奏游戏的设计问题

就这些。本 Power 没有 MCP server、没有 Node 依赖、没有 build 步骤。它是知识，不是工具。

## 安装

打开 Kiro → 左侧面板点 Powers 图标 → 点「+」→ 选「Add Custom Power」→ 选择本项目根目录。

或从来源安装：`https://github.com/hoycdanny/kiro-rhythm-expert`

安装后确认 `~/.kiro/powers/installed/kiro-rhythm-expert/` 下有 `POWER.md` 与 `steering/`。

### 可选：安装 Steering-First hook

本 Power 的价值取决于「回答之前有真的读对应的 steering」。附带的 hook 会在每一轮强制这件事。

```bash
mkdir -p .kiro/hooks
cp hooks/rhythm-steering-first.kiro.hook .kiro/hooks/
```

> 若你的 Kiro 版本只读 `.kiro/hooks/` 下的 `.json`，复制后改名为 `rhythm-steering-first.json` 即可，内容是同一份 JSON。
>
> **已知限制**：hook 在 subagent 委派中不会触发。若你通过多 agent 管线调用本 Power，Steering-First 只能靠 `POWER.md` 里写的行为规范自律。这件事选择写明而不是绕过，因为假装它不存在更糟。

### 验证安装

问一个「答对就必须读过 steering」的问题：

```
我的节奏游戏开头是同步的，但到曲末就跑掉了。根因是什么？
```

正确的回应会指出累加式计时（或整数化的 BPM）是结构性根因、算出漂移量级，并说明 offset 校准救不了漂移——因为 offset 是常数，漂移是时间的函数。**如果回应只叫你去调 offset，那就是没读到 steering。**

## 使用方式

用自然语言问就好，本 Power 会自己决定该套哪一份 steering。

### 示例提问

```
「手机触控的节奏游戏，Perfect 窗该设多少？」
「我的谱面为什么越到曲末越不同步？」
「offset 校准流程要怎么设计，玩家才真的能完成？」
「玩家说明明按到却判 miss，我该从哪里查？」
「4 级判定在蓝牙耳机上公平吗？」
「note 时间该怎么存，才能改 BPM 不用重做谱面？」
「我的连击乘数没有上限，这对排行榜有什么影响？」
「校准流程要取几个样本，结果才可信？」
```

注意其中大多数问题「不知道你的平台与输入方式就没有答案」。被反问是正常的。

### 好的回答长什么样

数值问题的回答有固定结构：推导式、代入的假设与其信心等级、结果与适用范围、哪个假设最脆弱、以及怎么验证。例如：

```
目标：让 σ_p = 10 ms 的熟练玩家达到约 95% Perfect
公式：W = z · σ_p，95% 双尾对应 z = 1.96
      W = 1.96 × 10 ms ≈ ±20 ms

假设：σ_p = 10 ms 为熟练玩家的敲击标准差 → UNVERIFIED，必须实测你的受众
      玩家误差近似正态 → MEDIUM（真实分布常右偏）

适用：仅当该平台抖动 σ_j ≤ 0.15 × 20 = 3 ms
      移动设备通常达不到 → 该平台需放宽或接受分数噪声

失效条件：受众若是休闲玩家（σ_p 可能 35 ms 以上），±20 ms 会让
         Perfect 率掉到 2Φ(20/35)−1 ≈ 43%，体感上会被认为「判定很苛刻」

验证：依 verification-policy.md §1 测量该平台端到端延迟与抖动，
      再回头确认 σ_j 是否满足上式
```

## Workshop

一步一步的实操演练，每一步都是可以直接复制粘贴的 prompt。

| Workshop | 你会做出什么 |
|---|---|
| [`workshop/01-timeline-and-calibration.md`](workshop/01-timeline-and-calibration.md) | 先建立正确的权威时间轴，再做两段式 offset 校准流程，最后推导出属于你自己平台的判定窗，并做公平性检查 |
| [`workshop/02-diagnose-desync.md`](workshop/02-diagnose-desync.md) | 诊断一个不同步的节奏游戏，照固定的排查顺序走，而不是凭感觉调参数 |

## Templates

`templates/` 下是待填的产出模板。**所有延迟字段刻意留空**——填上一个延迟数字就等于制造一份凭空捏造的规格。

| 目录 | 内容 | 对应 steering |
|---|---|---|
| `templates/latency-budgets/` | 每个平台类别一份预算表（桌面、Android、iOS、主机、浏览器、街机），字段留 null 待实测 | `platform-latency.md` §7 |
| `templates/timing-windows/` | 附推导的判定窗预设——2 级休闲、3 级标准、4 级竞技、触控移动 | `timing-windows.md` §2 |
| `templates/beatmap-schema/` | beat 加 tempo map 的谱面 JSON Schema，附含变速曲的示例 | `beatmap-authoring.md` §1、§3 |
| `templates/calibration/` | 两段式校准流程配置与 per-device offset profile schema | `audio-input-offset.md` §3、§5 |
| `templates/difficulty-tiers/` | 难度阶梯，含 NPS 带与补充指标 | `difficulty-tiers.md` §3、§5 |
| `templates/verification/` | 延迟测量检查清单、曲末同步检查规格、UGC 验证闸门 | `verification-policy.md` |

## 项目结构

```
kiro-rhythm-expert/
├── POWER.md                        # 给 AI 读的入口文档
├── README.md                       # 本文件（另有 4 种语言版本）
├── steering/                       # 10 份领域知识文件
│   ├── advisory-engagement.md      # 入口：回答之前该问什么
│   ├── rhythm-general.md           # 时间轴架构（任何计时问题先读这份）
│   ├── timing-windows.md           # 判定窗推导
│   ├── audio-input-offset.md       # 双参数 offset 模型与校准
│   ├── beatmap-authoring.md        # beat + tempo map、密度、可读性
│   ├── difficulty-tiers.md         # NPS 与 NPS 漏掉的指标
│   ├── scoring-and-combo.md        # 分数分解、连击、评级
│   ├── platform-latency.md         # 各平台延迟的结构性来源
│   ├── verification-policy.md      # 测量方法、来源权威顺序、过期管理
│   └── language-zh-tw.md           # 语言与术语惯例
├── templates/                      # 待填的产出模板
├── workshop/                       # 实操演练
├── hooks/                          # 可选的 Steering-First hook
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── LICENSE
```

## 能力边界

Knowledge Base Power 必须写明自己做不到什么，因为调用端的 agent 会照实转述给使用者。

- **不做引擎实现。** 本 Power 提供时间轴架构、判定逻辑与 offset 模型的设计规格，不产出 Unity／Godot／Unreal／Cocos 的代码。各引擎音频 API 的实际行为**以该引擎官方文档为权威**，本 Power 不覆写。
- **无法替代真实设备测量。** 端到端延迟与抖动只能在目标硬件上实测。本 Power 提供测量方法、所需分辨率与采样数推导，但**不提供任何设备的实际延迟值**——全部标 `UNVERIFIED`。
- **不判断谱面好不好玩。** 可以检查谱面是否物理可打、密度是否符合难度带、是否与 tempo map 对得上；**「打起来爽不爽」需要真人试玩**。交叉引用 `kiro-usability-expert`。
- **不涵盖音乐本身。** 编曲、混音、母带、音色选择、乐器编写属 `audio-team` 搭配 `kiro-ableton-accelerator`。分界线：**BPM 与 tempo map 属本 Power**（它是谱面的时间基准），编曲决策不属。
- **不提供音乐授权意见。** 授权范围、改编权、跨区发行的音乐权利都是法律问题，交叉引用 `kiro-game-compliance-expert`，并请咨询当地律师。未取得授权就发行是存续级的法律风险，且不在本 Power 范围。
- **不做 onset detection 算法实现。** 自动生成谱面涉及信号处理，本 Power 可说明其输出该如何接入 tempo map 与密度验证，但算法本身超出范围。

## 接入 multi-agent studio

给 [kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio) 的使用者：

1. **安装** Power（见上方安装章节）
2. **`.kiro/steering/global/powers-registry.md`** — 在「Agent ↔ Power 对照表」加一行
3. **`rhythm-expert` 的 `.md`** — 加「领域知识来源」章节与「任务领域 → steering 文件」对照表，并写明规范冲突优先顺序：**实际错误信息 > Power > 本项目规范**
4. **删掉 agent prompt 里被本 Power 取代的手抄知识。** 这步最容易被跳过，但不删就等于留了第二份会过时的副本，整个整合的意义就没了。

**验证方式**：用 subagent 委派该 agent 做一次诊断任务，要它回报「读了哪些 steering、引用其中一句具体内容」。**答不出具体内容就是没真的读到。**

## 疑难排解

| 问题 | 原因与处理 |
|---|---|
| 没问平台就直接给判定窗数字 | 没读 `advisory-engagement.md`。安装 Steering-First hook，或明确要求「先读 advisory-engagement.md」 |
| 把延迟数值当成事实引用 | 本 Power 的所有平台延迟数字依政策皆为 `UNVERIFIED`。改问测量方法，见 `verification-policy.md` §1 |
| steering 没有加载 | 确认 `~/.kiro/powers/installed/kiro-rhythm-expert/steering/` 存在且有 10 份 `.md` |
| hook 没有触发 | hook 在 subagent 委派中不会触发。确认是直接对话，且文件放在 `.kiro/hooks/` 并使用你的 Kiro 版本读得到的扩展名 |
| 建议与你的引擎音频 API 冲突 | 引擎官方文档优先。本 Power 未宣称验证过任何引擎的实际行为，来源权威顺序见 `verification-policy.md` §0.1 |
| 觉得太抽象，想要代码 | 这是刻意的，见能力边界。实现请找对应引擎的 accelerator Power |

## 相关

- 上游项目：[kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio)
- 参考范本：[`kiro-slot-game-expert`](https://github.com/hoycdanny/kiro-slot-game-expert) — 结构刻意对齐，维护才不会分裂
- 结构标准：[`kiro-unity-accelerator`](https://github.com/hoycdanny/kiro-unity-accelerator)

## 贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。本 repo 最重要的一条规则：**没有推导式或信心等级的数字不会被合并。**

## 授权

MIT，见 [LICENSE](LICENSE)。

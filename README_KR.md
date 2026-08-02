# 음악 리듬 게임 전문가

[English](README.md) | [繁體中文](README_ZH.md) | [简体中文](README_CN.md) | [日本語](README_JP.md) | [한국어](README_KR.md)

> **언어 안내**: README는 5개 언어로 제공되며, 예시와 유도 과정은 각 언어판에서 의도적으로 대응됩니다. steering 파일(도메인 지식 본체)은 번체 중국어로 작성되어 있고 각 파일 상단에 영어 요약이 있습니다. 이 Power는 개발자가 사용한 언어로 응답합니다. 언어 장벽이 있으면 issue를 열어 주세요.

IDE를 리듬 게임 시스템 설계 컨설턴트로 바꿉니다. 이 Power가 다루는 영역은 리듬 게임에서 **틀리면 게임이 아예 플레이 불가능해지는** 부분입니다. 단순히 "감이 좀 안 좋다"로 끝나는 문제가 아닙니다. 구체적으로는 **권위 있는 타임라인 확립**, 판정 윈도우 유도, audio offset과 input offset의 분리 및 캘리브레이션, 채보 시간 표현, 난이도 정량화, 점수와 콤보 구조, 그리고 플랫폼 오디오 지연의 구조적 특성입니다.

리듬 게임에는 다른 장르와 근본적으로 다른 점이 있습니다. **정확성이 정량화된다**는 것입니다. 판정 윈도우, 지연, 지터, 밀도는 모두 단위를 가진 숫자입니다. 틀리면 플레이할 수 없습니다. 그래서 이 Power의 핵심은 관례값을 건네주는 것이 아니라, **자기 파라미터를 대입해 다시 계산할 수 있는 유도식**과, 그 설계가 목표 하드웨어에서 "애초에 공정할 수 있는지"를 판단하는 방법을 제시하는 것입니다.

## 컨설턴트이지 액셀러레이터가 아님

이것은 **Knowledge Base Power**입니다. MCP 서버가 없고 엔진 코드도 생성하지 않습니다. 이 위치는 응답 방식을 실제로 바꿉니다.

| 질문 | 액셀러레이터라면 | 이 Power는 |
|---|---|---|
| "판정 윈도우를 몇 ms로 해야 하나요?" | ±16／±40／±80 숫자를 준다 | 먼저 목표 플랫폼과 입력 방식을 묻는다. 플랫폼 지터가 윈도우를 잡아먹기 때문. 그다음 유도식을 제시하고, 그 윈도우가 해당 플랫폼에서 공정할 수 있는지 판단한다 |
| "게임 타이밍은 어떻게 하나요?" | `deltaTime` 누적을 시연한다 | 그것이 구조적 오류임을 지적하고, 누적 오차의 자릿수를 계산하고, 권위를 오디오 재생 위치로 옮긴다 |
| "offset은 어떻게 구현하나요?" | 슬라이더를 하나 추가한다 | 두 값은 발생원도 작용 방향도 다른 파라미터이며, 하나로 합치면 일부 기기 조합에서는 영구히 캘리브레이션할 수 없게 된다고 설명한다 |
| 성공 기준 | 음악이 재생되고 note가 떨어지고 판정이 반응함 | 자기 판정이 목표 기기에서 공정한지, offset 모델이 캘리브레이션 가능한지, 채보가 곡 끝에서도 여전히 맞는지 알고 있음 |

## 타협할 수 없는 세 가지 원칙

**1. 오디오 타임라인만이 유일한 진실이다.** 판정, 채보 진행, 렌더링은 모두 매 프레임 조회한 오디오 재생 위치를 권위 있는 시각으로 삼아야 합니다. 프레임 카운터나 `deltaTime` 누적은 쓸 수 없습니다. 오디오 하드웨어 클록과 게임 루프는 독립된 두 개의 클록입니다. 자릿수 감각: 60 fps에서 프레임당 0.1 ms 오차라도 3분 후에는 약 1.08초가 됩니다. 어떤 판정 윈도우보다도 수십 배 큽니다. 유도는 [`steering/rhythm-general.md`](steering/rhythm-general.md) §2에 있습니다.

**2. audio offset과 input offset은 두 개의 파라미터이며 합칠 수 없다.** 발생원이 다르고(오디오 출력 경로 vs 입력 기기 경로) 영향을 주는 대상도 다릅니다(화면 동기 vs 판정 시각). 단일 파라미터를 쓰면 두 용도에 필요한 값이 `입력 지연 + 표시 지연`만큼 벌어집니다. 터치나 Bluetooth에서는 수십 밀리초에 이르며, 플레이어는 "화면이 맞는다"와 "판정이 맞는다" 중 하나를 골라야 합니다. 대수적 유도는 [`steering/audio-input-offset.md`](steering/audio-input-offset.md) §2에 있습니다.

**3. 모든 숫자에 신뢰도를 붙인다.** 유도식과 대수적 결론은 `HIGH`(직접 검산 가능). 판정 윈도우와 난이도의 구체적 밀리초 값, NPS 대역, 인간의 타이밍 정밀도는 `MEDIUM` 또는 `UNVERIFIED`(설계 관례이며 대상층과 하드웨어에 따라 변함). **각 플랫폼의 구체적 지연 값은 전부 `UNVERIFIED`**이며 실기 측정이 필수입니다.

## 기능

각 기능은 독립된 steering 파일에 있으며 필요할 때 로드됩니다.

- **컨설팅 진행 방식** — 어떤 숫자든 답하기 전에 알아야 할 네 가지 전제(플랫폼／입력／채보 출처／UGC), "판정이 이상하다"에 대한 고정된 진단 순서, 응답 구조, 책임 경계
- **타임라인 아키텍처** — 누적 타이밍이 왜 얼마나 드리프트하는지, 앵커＋보간 아키텍처와 그 오차 상한, 재앵커링이 필수인 시점, 증상→근본 원인 대응표
- **판정 윈도우** — 목표 명중률과 실측한 플레이어 정밀도로 윈도우 폭을 역산하는 방법, 플랫폼 지터와의 정량적 관계, `σ_j ≤ 0.15 × W` 공정성 규칙, 인접 note로 인한 윈도우 중첩 제약
- **offset 캘리브레이션** — audio／input／display 세 지연의 대수 모델, 단일 파라미터가 불충분함의 증명, 2단계 캘리브레이션 흐름, 평균이 아니라 중앙값을 쓰는 이유와 이상치 처리, 필요 표본 수 유도
- **채보 작성** — 절대 밀리초가 아니라 beat index와 tempo map으로 저장, BPM 정밀도가 곡말 드리프트의 최대 원인인 이유, 음악 구조에 대응한 밀도 곡선, 가독성, UGC 검증 게이트
- **난이도 티어** — NPS가 포착하는 것과 놓치는 것, 티어링을 정직하게 만드는 보조 지표(피크 NPS, jack ratio, lane 분포 엔트로피, chord density, min IOI, 패턴 전이율), 계단 간격, 클리어율로 검증
- **점수와 콤보** — 점수를 정확도와 콤보로 분해, 상한 없는 콤보 배율의 2차 폭발, 판정 가중치가 식별력에 미치는 영향, 등급 임계값과 지터 노이즈의 관계
- **플랫폼 지연** — 오디오·입력 지연의 구조적 발생원, 버퍼 크기 트레이드오프(버퍼는 오디오 스레드의 마감 시한이기도 함), Bluetooth의 구조적 사실, 기기별 프로필과 경로 변경 처리
- **검증 정책** — 엔드투엔드 지연 측정 방법과 필요한 분해능, 지터 표본 수 유도, CI에 올릴 수 있는 곡말 동기 자동 검사, 그리고 사람 없이는 검증할 수 없는 항목의 명시적 목록

## 아키텍처

이 Power가 지원하는 상위 프로젝트는 2계층 구조입니다. **agent가 조직 계층**(누가 무엇을 언제, 어떤 Contract로 인계하는지), **Power가 도메인 지식 계층**(이 영역을 실제로 올바르게 하는 방법)입니다.

```
개발자(자연어)
    → AI 계층(agent: 의도 이해, 계획, 위임)
        → Kiro Power(이 repo: 도메인 지식)
            → 엔진 agent와 그 accelerator Power(구현)

kiro-rhythm-expert(지식 계층)
├── POWER.md      → 입구 문서: 위치 설정, 온보딩, steering 색인, 능력 경계
├── steering/     → 도메인 지식 10개 파일, 필요 시 로드
├── templates/    → 기입용 템플릿(지연 예산, 윈도우 preset, 채보 schema, 체크리스트)
├── workshop/     → 복사·붙여넣기로 진행하는 실습
└── hooks/        → 선택적 Steering-First 강제 hook
```

지식을 agent prompt가 아니라 Power에 두는 이유는 실증적입니다. 상위 프로젝트의 `unity-team` prompt에는 **실재하지 않는 API 참조가 7곳** 쌓여 있었습니다. 그중 "연결 자체 점검에서 먼저 `project_info`를 읽는다"는 절차는 존재를 가정해서는 안 되는 resource에 기대고 있었습니다. prompt에 손으로 베껴 넣은 도구·도메인 지식은 낡습니다. Power에 두면 그것을 소비하는 프로젝트와 독립적으로 갱신할 수 있습니다.

**그러므로 이 repo의 내용을 agent prompt로 다시 복사하지 마세요.** agent가 필요할 때 읽으러 옵니다.

## 사전 요구사항

- [Kiro IDE](https://kiro.dev/docs/getting-started/installation) 설치
- 리듬 게임 프로젝트, 또는 리듬 게임 설계 관련 질문

이상입니다. 이 Power에는 MCP 서버, Node 의존성, 빌드 단계가 없습니다. 도구가 아니라 지식입니다.

## 설치

Kiro 실행 → 왼쪽 패널의 Powers 아이콘 → "+" 클릭 → "Add Custom Power" 선택 → 이 프로젝트의 루트 디렉터리 선택.

소스에서 설치: `https://github.com/hoycdanny/kiro-rhythm-expert`

설치 후 `~/.kiro/powers/installed/kiro-rhythm-expert/`에 `POWER.md`와 `steering/`이 있는지 확인하세요.

### 선택: Steering-First hook 설치

이 Power의 가치는 "답하기 전에 해당 steering을 실제로 읽었는지"에 달려 있습니다. 함께 제공되는 hook이 매 턴 그것을 강제합니다.

```bash
mkdir -p .kiro/hooks
cp hooks/rhythm-steering-first.kiro.hook .kiro/hooks/
```

> 사용 중인 Kiro가 `.kiro/hooks/`의 `.json`만 읽는다면, 복사 후 `rhythm-steering-first.json`으로 이름을 바꾸면 됩니다. 내용은 같은 JSON입니다.
>
> **알려진 제한**: hook은 subagent 위임 안에서는 발동하지 않습니다. 멀티 agent 파이프라인으로 이 Power를 호출하는 경우 Steering-First는 `POWER.md`에 적힌 행동 규범에 따른 자율에 의존합니다. 우회해 감추기보다 명시하는 편이 정직하므로 그렇게 다룹니다.

### 설치 확인

정답을 내려면 steering을 읽어야 하는 질문을 던져 보세요.

```
제 리듬 게임이 곡 앞부분에서는 동기가 맞는데 곡 끝에서는 어긋납니다. 근본 원인이 무엇인가요?
```

올바른 응답은 누적 타이밍(또는 정수로 반올림한 BPM)이 구조적 원인임을 지적하고, 드리프트 양을 계산하며, offset은 상수이고 드리프트는 시간의 함수이므로 offset 캘리브레이션으로는 드리프트를 고칠 수 없다고 설명합니다. **offset을 조정하라고만 답한다면 steering을 읽지 않은 것입니다.**

## 사용법

자연어로 물어보세요. 어떤 steering을 적용할지는 Power가 판단합니다.

### 질문 예시

```
"모바일 터치 리듬 게임에서 Perfect 윈도우는 몇 ms로 해야 하나요?"
"제 채보가 곡 끝으로 갈수록 어긋나는 이유가 무엇인가요?"
"플레이어가 실제로 완주할 수 있는 offset 캘리브레이션 흐름은 어떻게 설계하나요?"
"눌렀는데 miss가 났다고 플레이어가 말합니다. 어디부터 확인해야 하나요?"
"4단계 판정이 Bluetooth 이어폰에서 공정한가요?"
"BPM을 바꿔도 채보를 다시 만들지 않도록 note 시각을 저장하는 방법은?"
"콤보 배율에 상한이 없습니다. 리더보드에 어떤 영향이 있나요?"
"캘리브레이션 표본은 몇 개면 결과를 신뢰할 수 있나요?"
```

이 대부분은 플랫폼과 입력 방식을 모르면 답이 나오지 않습니다. 되물어보는 것이 정상입니다.

### 좋은 답변의 형태

수치 질문에 대한 답변은 정해진 구조를 따릅니다. 유도식, 대입한 가정과 그 신뢰도, 결과와 유효 범위, 가장 취약한 가정, 그리고 검증 방법입니다. 예시:

```
목표: σ_p = 10 ms인 숙련 플레이어의 Perfect 비율 약 95%
식: W = z · σ_p, 95% 양측이면 z = 1.96
    W = 1.96 × 10 ms ≈ ±20 ms

가정: σ_p = 10 ms는 숙련 플레이어의 타격 표준편차 → UNVERIFIED, 대상층에서 실측 필요
      플레이어 오차가 정규분포에 근사 → MEDIUM(실제 분포는 늦은 쪽으로 치우치기 쉬움)

유효 조건: 해당 플랫폼 지터 σ_j ≤ 0.15 × 20 = 3 ms일 때만
           모바일은 보통 충족하지 못함 → 완화하거나 점수 노이즈를 수용

무효가 되는 조건: 대상층이 캐주얼(σ_p가 35 ms 이상일 수 있음)이면 ±20 ms에서
                 Perfect 비율이 2Φ(20/35)−1 ≈ 43%까지 떨어져 "판정이 너무 야박하다"로 받아들여짐

검증: verification-policy.md §1에 따라 엔드투엔드 지연과 지터를 측정한 뒤,
      σ_j가 위 식을 만족하는지 재확인
```

## Workshop

한 단계씩 진행하는 실습입니다. 각 단계는 그대로 복사·붙여넣기할 수 있는 prompt입니다.

| Workshop | 만드는 것 |
|---|---|
| [`workshop/01-timeline-and-calibration.md`](workshop/01-timeline-and-calibration.md) | 올바른 권위 타임라인을 만들고, 2단계 offset 캘리브레이션을 만들고, 마지막으로 자기 플랫폼용 판정 윈도우를 유도해 공정성을 검사 |
| [`workshop/02-diagnose-desync.md`](workshop/02-diagnose-desync.md) | 동기가 맞지 않는 리듬 게임 진단. 감으로 파라미터를 만지는 대신 고정된 진단 순서를 따름 |

## Templates

`templates/` 아래는 기입용 템플릿입니다. **지연 항목은 모두 의도적으로 비어 있습니다.** 지연 값을 채우는 것은 날조된 사양서를 만드는 것과 같기 때문입니다.

| 디렉터리 | 내용 | 대응 steering |
|---|---|---|
| `templates/latency-budgets/` | 플랫폼 구분별 예산표(데스크톱, Android, iOS, 콘솔, 브라우저, 아케이드). 항목은 측정 대기로 null | `platform-latency.md` §7 |
| `templates/timing-windows/` | 유도를 첨부한 윈도우 preset: 2단계 캐주얼, 3단계 표준, 4단계 경쟁, 터치 모바일 | `timing-windows.md` §2 |
| `templates/beatmap-schema/` | beat와 tempo map 기반 채보의 JSON Schema, 가변 템포 곡 포함 예시 | `beatmap-authoring.md` §1, §3 |
| `templates/calibration/` | 2단계 캘리브레이션 흐름 설정과 기기별 offset 프로필 schema | `audio-input-offset.md` §3, §5 |
| `templates/difficulty-tiers/` | NPS 대역과 보조 지표를 포함한 난이도 계단 | `difficulty-tiers.md` §3, §5 |
| `templates/verification/` | 지연 측정 체크리스트, 곡말 동기 검사 사양, UGC 검증 게이트 | `verification-policy.md` |

## 프로젝트 구조

```
kiro-rhythm-expert/
├── POWER.md                        # AI가 읽는 입구 문서
├── README.md                       # 이 파일(다른 4개 언어판 있음)
├── steering/                       # 도메인 지식 10개 파일
│   ├── advisory-engagement.md      # 입구: 답하기 전에 무엇을 물을지
│   ├── rhythm-general.md           # 타임라인 아키텍처(타이밍 질문은 먼저 이것)
│   ├── timing-windows.md           # 판정 윈도우 유도
│   ├── audio-input-offset.md       # 두 파라미터 offset 모델과 캘리브레이션
│   ├── beatmap-authoring.md        # beat + tempo map, 밀도, 가독성
│   ├── difficulty-tiers.md         # NPS와 NPS가 놓치는 지표
│   ├── scoring-and-combo.md        # 점수 분해, 콤보, 등급
│   ├── platform-latency.md         # 플랫폼별 지연의 구조적 발생원
│   ├── verification-policy.md      # 측정 방법, 출처 권위 순서, 진부화 관리
│   └── language-zh-tw.md           # 언어와 용어 관례
├── templates/                      # 기입용 템플릿
├── workshop/                       # 실습
├── hooks/                          # 선택적 Steering-First hook
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── LICENSE
```

## 능력 경계

Knowledge Base Power는 자신이 할 수 없는 것을 명시해야 합니다. 호출하는 agent가 그것을 그대로 사용자에게 전달하기 때문입니다.

- **엔진 구현은 하지 않음.** 타임라인 아키텍처, 판정 로직, offset 모델의 설계 사양을 제공하지만 Unity／Godot／Unreal／Cocos 코드는 생성하지 않습니다. 각 엔진의 오디오 API 동작은 **해당 엔진 공식 문서가 권위**이며 이 Power는 덮어쓰지 않습니다.
- **실기 측정을 대체할 수 없음.** 엔드투엔드 지연과 지터는 목표 하드웨어에서만 측정할 수 있습니다. 측정 방법, 필요한 분해능, 표본 수 유도는 제공하지만 **어떤 기기의 실제 지연 값도 제공하지 않습니다.** 전부 `UNVERIFIED`입니다.
- **채보가 재미있는지는 판단하지 않음.** 물리적으로 칠 수 있는지, 밀도가 난이도 대역에 맞는지, tempo map과 정합하는지는 검사할 수 있습니다. **"치는 느낌이 좋은지"는 사람의 플레이테스트가 필요합니다.** `kiro-usability-expert`를 참조하세요.
- **음악 자체는 다루지 않음.** 작곡, 믹스, 마스터링, 음색 선택, 악기 편성은 `audio-team`과 `kiro-ableton-accelerator`의 담당입니다. 경계선: **BPM과 tempo map은 이 Power**(채보의 시간 기준이므로), 편곡 판단은 아닙니다.
- **음악 라이선스 의견은 제공하지 않음.** 라이선스 범위, 각색권, 지역 간 음악 권리는 법률 문제입니다. `kiro-game-compliance-expert`를 참조하고 관할 지역 변호사와 상담하세요. 라이선스 없이 출시하는 것은 존속을 위협하는 법적 위험이며 이 Power의 범위를 벗어납니다.
- **onset detection 구현은 하지 않음.** 채보 자동 생성은 신호 처리를 수반합니다. 그 출력을 tempo map과 밀도 검증에 어떻게 연결할지는 설명할 수 있지만 알고리즘 자체는 범위 밖입니다.

## multi-agent studio에 통합하기

[kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio) 사용자용:

1. Power를 **설치**합니다(위 설치 참조)
2. **`.kiro/steering/global/powers-registry.md`** — "Agent ↔ Power 대조표"에 한 행 추가
3. **`rhythm-expert`의 `.md`** — "도메인 지식 출처" 절과 "작업 영역 → steering 파일" 대조표를 추가하고, 규범 충돌 시 우선순위를 명시: **실제 오류 메시지 > Power > 프로젝트 규약**
4. **이 Power가 대체하는, agent prompt 안의 손으로 베낀 지식을 삭제합니다.** 이 단계가 가장 자주 생략되지만, 삭제하지 않으면 낡아갈 두 번째 사본이 남아 통합의 의미가 사라집니다.

**확인 방법**: subagent로 해당 agent에 진단 작업을 위임하고 "어떤 steering을 읽었고 그 안의 구체적인 한 문장을 인용하라"고 요구하세요. **구체적으로 인용하지 못하면 실제로 읽지 않은 것입니다.**

## 문제 해결

| 증상 | 원인과 조치 |
|---|---|
| 플랫폼을 묻지 않고 판정 윈도우 숫자를 제시 | `advisory-engagement.md`를 읽지 않음. Steering-First hook을 설치하거나 "먼저 advisory-engagement.md를 읽어"라고 명시 |
| 지연 값을 사실처럼 인용 | 이 Power의 플랫폼 지연 값은 정책상 모두 `UNVERIFIED`. 측정 방법을 물어보세요. `verification-policy.md` §1 참조 |
| steering이 로드되지 않음 | `~/.kiro/powers/installed/kiro-rhythm-expert/steering/`이 존재하고 `.md`가 10개인지 확인 |
| hook이 발동하지 않음 | hook은 subagent 위임에서 발동하지 않습니다. 직접 대화인지, 파일이 `.kiro/hooks/`에 있고 사용 중인 Kiro가 읽는 확장자인지 확인 |
| 조언이 엔진 오디오 API와 충돌 | 엔진 공식 문서가 우선. 이 Power는 어떤 엔진의 실제 동작도 검증했다고 주장하지 않습니다. 출처 권위 순서는 `verification-policy.md` §0.1 |
| 너무 추상적이고 코드를 원함 | 의도된 것입니다. 능력 경계 참조. 구현은 해당 엔진의 accelerator Power로 |

## 관련

- 상위 프로젝트: [kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio)
- 참고 템플릿: [`kiro-slot-game-expert`](https://github.com/hoycdanny/kiro-slot-game-expert) — 유지보수가 갈라지지 않도록 구조를 의도적으로 맞췄습니다
- 구조 기준: [`kiro-unity-accelerator`](https://github.com/hoycdanny/kiro-unity-accelerator)

## 기여

[CONTRIBUTING.md](CONTRIBUTING.md)를 참조하세요. 이 repo에서 가장 중요한 규칙: **유도식도 신뢰도도 없는 숫자는 머지되지 않습니다.**

## 라이선스

MIT. [LICENSE](LICENSE)를 참조하세요.

# 복합 화면 규칙 체계

> 이 문서는 [Text → Game UI 아키텍처 헌법](text-to-game-ui-constitution.md)의 확장이다.
> 헌법은 **단일 패턴의 생성 파이프라인**을 다루며, 이 문서는 **여러 패턴이 하나의 화면에 공존**할 때의 조합 규칙을 정의한다.
> 단일 패턴 규칙(규칙 1, 2, 3)은 그대로 유지되며, 복합 화면 규칙은 그 위에 추가된다.

---

## 1. 핵심 전제

복합 화면의 복잡성은 개별 패턴 설계가 아니라 **패턴 간 관계**에서 발생한다. 구체적으로 세 가지 문제를 해결해야 한다:

- **공간 경합**: 유한한 화면에 여러 패턴이 공간을 나눠 써야 한다
- **주의 경합**: 플레이어의 주의력은 유한하며, 패턴 간 정보 우선순위가 있다
- **상태 간섭**: 한 패턴에서의 조작이 다른 패턴에 영향을 줄 수 있다

---

## 2. 화면 모드 분류

게임 화면은 패턴의 공존 방식에 따라 세 가지 모드로 나뉜다.

### 2.1 병렬 모드 (Parallel)

여러 패턴이 **동시에 표시**된다. 각 패턴은 화면의 지정된 영역을 점유한다.

```
예: 게임플레이 중 화면
┌────────────────────────────────┐
│  [HUD - 상단]                  │
│                                │
│         게임 세계               │
│                                │
│  [미니맵]          [알림/피드백] │
│  [채팅]            [퀘스트추적]  │
└────────────────────────────────┘
```

- 모든 패턴이 동시 활성
- 각 패턴은 독립적으로 업데이트
- 공간 경합이 주요 문제

### 2.2 전환 모드 (Switching)

한 번에 하나의 **주 패턴만 전체 화면**을 차지하며, 다른 패턴으로 전환한다. 전환 중 이전 패턴은 비활성.

```
예: 메뉴 화면
[메인 메뉴] → [설정] → [인벤토리] → [스킬 트리]
  (한 번에 하나만 활성)
```

- 공간 경합 없음 (전체 화면 사용)
- 전환 비용(접근성)이 주요 문제
- 상태 보존(전환 후 복귀 시)이 중요

### 2.3 오버레이 모드 (Overlay)

**배경 패턴 위에 전경 패턴**이 덮이는 방식. 배경은 일시정지되거나 부분 가려짐.

```
예: 인벤토리를 열었을 때
┌────────────────────────────────┐
│  ┌──────────────────────┐      │
│  │   인벤토리 (전경)     │      │
│  │                      │      │
│  │                      │  HUD │
│  └──────────────────────┘(일부) │
│         게임 세계 (배경/반투명)   │
└────────────────────────────────┘
```

- 전경은 전체/부분 화면
- 배경은 일시정지 또는 계속 진행
- 배경 패턴과의 시각적 분리가 주요 문제

---

## 3. 복합 화면 규칙

### 규칙 C1: 공간 할당 규칙

> 병렬 모드에서 패턴 간 화면 공간을 배분하는 방식을 정의한다.

#### 영역 유형

```yaml
screen_zones:
  fixed:          # 항상 고정 위치와 크기 (HUD 체력바, 미니맵)
    resize: false
    relocate: false
  elastic:        # 내용에 따라 크기 변동 (채팅, 알림)
    resize: true
    relocate: false
    max_size: "정의 필요"
  collapsible:    # 접기/펼치기 가능 (퀘스트 추적, 채팅)
    resize: true
    relocate: false
    states: ["expanded", "collapsed", "hidden"]
  floating:       # 위치 자유 이동 (커스텀 HUD 위젯)
    resize: true
    relocate: true
```

#### 배치 우선순위

병렬 모드에서 공간이 부족할 때, 다음 우선순위로 공간을 배분한다.

```yaml
priority_tiers:
  critical:       # 게임 진행에 필수. 항상 표시.
    examples: ["HUD 핵심 상태 (HP 등)", "크로스헤어"]
    behavior: "절대 숨기지 않음"

  important:      # 플레이 품질에 직접 영향. 가능한 한 표시.
    examples: ["미니맵", "핫바/퀵슬롯", "현재 퀘스트 추적"]
    behavior: "공간 부족 시 축소, 극단적 경우 접기"

  supplementary:  # 유용하지만 필수는 아님. 축소/접기 가능.
    examples: ["채팅", "알림 로그", "파티 목록"]
    behavior: "공간 부족 시 접기 또는 숨기기"

  on_demand:      # 요청 시에만 표시. 기본 숨김.
    examples: ["상세 스코어보드", "전체 맵"]
    behavior: "토글로 표시/숨김"
```

#### 위반 조건

- critical 패턴이 다른 패턴에 의해 가려지는 경우
- 동일 priority_tier의 패턴끼리 공간이 겹치는 경우 (해결되지 않은 경합)
- 화면 크기 변경 시 배치 규칙이 깨지는 경우

### 규칙 C2: 주의 관리 규칙

> 여러 패턴이 동시에 플레이어의 주의를 끌 때, 우선순위와 표시 방식을 정의한다.

#### 주의 수준 분류

```yaml
attention_levels:
  passive:        # 플레이어가 의식적으로 보지 않아도 인지 가능
    examples: ["HUD 체력바 (위치/색상으로 주변 인지)", "미니맵"]
    requirement: "항상 일관된 위치, 색상 변화로 상태 전달"

  glanceable:     # 한 눈에 핵심 정보 파악 가능
    examples: ["퀘스트 추적 (현재 목표)", "핫바 쿨다운"]
    requirement: "1초 이내 핵심 정보 파악, 상세는 별도 접근"

  focused:        # 의식적 주의를 요구
    examples: ["인벤토리 관리", "스킬 트리", "상점"]
    requirement: "오버레이/전환 모드에서 표시, 다른 focused 패턴과 동시 표시 금지"

  immersive:      # 전체 화면을 차지하며 몰입 요구
    examples: ["대화 시스템 (풀 연출)", "컷씬"]
    requirement: "다른 모든 패턴을 일시정지 또는 숨김"
```

#### 동시 표시 규칙

```yaml
concurrency_rules:
  - "passive 패턴은 몇 개든 동시 표시 가능"
  - "glanceable 패턴은 3개 이하 동시 표시 권장"
  - "focused 패턴은 동시에 1개만 활성"
  - "immersive 패턴은 단독 표시 (다른 모든 패턴 비활성)"
  - "focused + passive는 공존 가능 (오버레이 모드)"
  - "focused + focused는 금지 (전환 모드로 대체)"
```

#### 인터럽트 규칙

긴급 알림이 현재 활성 패턴을 방해할 때:

```yaml
interrupt_rules:
  - level: "critical_alert"
    description: "게임 진행 불가 수준의 긴급 이벤트"
    behavior: "현재 패턴 위에 강제 오버레이, 확인 전 닫히지 않음"
    examples: ["사망", "연결 끊김", "보스 등장 경고"]

  - level: "important_alert"
    description: "빠른 인지가 필요하지만 즉각 대응은 불필요"
    behavior: "화면 가장자리 토스트, 자동 소멸, 현재 패턴 방해 안 함"
    examples: ["퀘스트 완료", "아이템 획득", "파티 초대"]

  - level: "info_alert"
    description: "참고용 정보"
    behavior: "알림 로그에 추가, 화면 표시 안 함 (로그에서 확인)"
    examples: ["시스템 메시지", "다른 플레이어 접속"]
```

#### 위반 조건

- focused 패턴이 2개 이상 동시 활성인 경우
- immersive 패턴 활성 중 다른 패턴이 표시되는 경우
- critical_alert이 현재 패턴에 의해 차단되는 경우

### 규칙 C3: 상태 간섭 규칙

> 한 패턴에서의 조작이 다른 패턴에 영향을 줄 때의 처리 방식을 정의한다.

#### 간섭 유형

```yaml
interference_types:
  data_sync:       # 데이터 변경이 여러 패턴에 반영
    description: "인벤토리에서 아이템 사용 → HUD 핫바 업데이트"
    rule: "원본 데이터 변경 시 참조하는 모든 패턴이 자동 갱신"
    direction: "단방향 (원본 → 참조)"

  state_transition: # 한 패턴의 액션이 다른 패턴을 열기/닫기
    description: "퀘스트 로그에서 '맵에서 보기' → 월드맵 열기"
    rule: "전환 대상과 전환 맥락(어떤 상태로 열리는지)을 명시"
    direction: "명시적 트리거"

  resource_lock:    # 한 패턴이 입력/리소스를 독점
    description: "채팅 입력 중 → 게임 키보드 입력 비활성"
    rule: "입력 잠금 범위(전체/부분)와 해제 조건을 명시"
    direction: "잠금 → 해제"
```

#### 간섭 선언 형식

패턴 간 간섭이 존재하는 경우, 레지스트리에서 명시적으로 선언한다.

```yaml
# 인벤토리 패턴의 간섭 선언 예시
interference:
  emits:            # 이 패턴이 다른 패턴에 보내는 영향
    - type: "data_sync"
      target: "HUD"
      trigger: "아이템 장착/해제/사용"
      effect: "핫바/장비 슬롯 갱신"

    - type: "state_transition"
      target: "상점"
      trigger: "상점 NPC 인터랙션"
      effect: "상점 패턴을 오버레이 모드로 열기"

  receives:         # 다른 패턴에서 이 패턴으로 오는 영향
    - type: "data_sync"
      source: "제작/조합"
      trigger: "제작 완료"
      effect: "인벤토리에 아이템 추가"

  locks:            # 이 패턴이 활성일 때 잠기는 리소스
    - resource: "게임 조작"
      scope: "full"                # full | partial
      condition: "인벤토리가 전체 화면/오버레이로 열려 있을 때"
      release: "인벤토리 닫기"
```

#### 위반 조건

- data_sync가 선언되지 않은 채 패턴 간 데이터 불일치가 발생하는 경우
- state_transition의 대상 패턴이 레지스트리에 존재하지 않는 경우
- resource_lock의 해제 조건이 명시되지 않은 경우
- 순환 잠금 (A가 B를 잠그고, B가 A를 잠그는 교착)

---

## 4. 복합 화면 정의 형식

복합 화면을 정의할 때, 다음 형식으로 패턴 조합을 명시한다.

```yaml
composite_screen:
  name: "RPG 게임플레이 화면"
  mode: "parallel"                  # parallel | switching | overlay | mixed

  patterns:
    - pattern: "HUD"
      zone: "fixed"
      priority: "critical"
      attention: "passive"

    - pattern: "미니맵/월드맵"
      zone: "fixed"
      priority: "important"
      attention: "passive"

    - pattern: "퀘스트 로그"
      zone: "collapsible"
      priority: "important"
      attention: "glanceable"
      default_state: "collapsed"    # 접힌 상태로 시작

    - pattern: "알림/피드백"
      zone: "elastic"
      priority: "supplementary"
      attention: "glanceable"

    - pattern: "채팅"
      zone: "collapsible"
      priority: "supplementary"
      attention: "glanceable"
      default_state: "collapsed"

  overlays:                         # 토글로 열리는 오버레이 패턴
    - pattern: "인벤토리"
      attention: "focused"
      trigger: "I 키 / 메뉴 버튼"
      background_behavior: "pause"  # pause | dim | continue

    - pattern: "스킬/어빌리티 트리"
      attention: "focused"
      trigger: "K 키 / 메뉴 버튼"
      background_behavior: "pause"

    - pattern: "상점"
      attention: "focused"
      trigger: "NPC 인터랙션"
      background_behavior: "pause"

  transitions:                      # 전환 관계
    - from: "인벤토리"
      to: "캐릭터 스탯"
      method: "탭 전환"             # 같은 오버레이 내 탭

  interference:
    - type: "data_sync"
      from: "인벤토리"
      to: "HUD"
      trigger: "장비 변경"
    - type: "data_sync"
      from: "상점"
      to: "인벤토리"
      trigger: "구매/판매"
```

---

## 5. 헌법과의 관계

### 5.1 단일 패턴 규칙의 유지

복합 화면 규칙(C1, C2, C3)은 헌법의 규칙 1, 2, 3 **위에** 추가된다. 개별 패턴의 생성은 여전히 헌법의 파이프라인(Intent → Structure → Component → Style)을 따른다. 복합 화면 규칙은 생성된 패턴들을 **조합하는 방법**만 다룬다.

```
헌법 규칙 1, 2, 3  →  개별 패턴 생성
복합 규칙 C1, C2, C3  →  생성된 패턴들의 조합
```

### 5.2 Intent의 확장

복합 화면을 생성할 때, Intent에 `composite` 필드가 추가된다.

```yaml
intent:
  target_pattern: "composite"       # 복합 화면임을 명시
  composite:
    screen_name: "RPG 게임플레이 화면"
    patterns: ["HUD", "미니맵/월드맵", "인벤토리", ...]
    mode: "mixed"                   # parallel + overlay
  context: { ... }                  # 기존 필드 동일
```

각 개별 패턴은 동일한 `context`를 공유하되, 패턴별 오버라이드가 필요한 경우 명시할 수 있다.

### 5.3 Style의 일관성

복합 화면 내 모든 패턴은 **동일한 Style 프리셋**을 사용해야 한다. 패턴별 토큰 오버라이드는 허용하되, 프리셋 자체를 패턴마다 다르게 적용하는 것은 금지한다. (시각적 일관성 보장)

---

## 6. 검증 체크리스트

복합 화면 정의 시:

- [ ] 모든 패턴이 레지스트리에 존재하는가?
- [ ] 각 패턴의 zone, priority, attention이 명시되어 있는가? (C1)
- [ ] focused 패턴이 2개 이상 동시 활성이 아닌가? (C2)
- [ ] 패턴 간 간섭(interference)이 모두 선언되어 있는가? (C3)
- [ ] 순환 잠금이 존재하지 않는가? (C3)
- [ ] 모든 패턴이 동일한 Style 프리셋을 사용하는가? (5.3)
- [ ] 각 개별 패턴이 헌법의 규칙 1, 2, 3을 준수하는가?

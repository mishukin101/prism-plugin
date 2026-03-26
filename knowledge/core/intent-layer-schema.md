# Intent Layer 스키마

> 이 문서는 [Text → Game UI 아키텍처 헌법](text-to-game-ui-constitution.md)의 원칙에 따라 작성되었다.
> Intent Layer는 파이프라인의 **진입점**이며, 사용자의 자연어 입력을 정규화된 스키마로 변환한다.

---

## 1. 역할

자연어 입력(예: "모바일 로그라이크 인벤토리, 아이템 20개, 픽셀아트") → **정규화된 Intent 객체** → 규칙 1에 의해 하위 레이어로 전파.

Intent Layer가 해결하는 문제:
- 자연어의 모호성을 제거한다
- 제약 조건을 1차/2차/3차로 분류한다
- 하위 레이어에 결정적(deterministic) 입력을 제공한다

---

## 2. Intent 스키마

### 2.1 전체 구조

```yaml
intent:
  # 필수 필드
  target_pattern: ""              # 생성할 UI 패턴 (레지스트리 패턴명)

  # 1차 제약 추출용 필드
  context:
    device: ""                    # enum: mobile-portrait | mobile-landscape | mobile-adaptive | pc | console | cross-platform
    session_pattern: ""           # enum: short(<10min) | medium(10-60min) | long(60min+)
    data_scale: ""                # enum: small(<20) | medium(20-100) | large(100+)
    interaction_frequency: ""     # enum: rare | occasional | frequent | constant

  # 제약 분류 판별용 필드
  genre:
    primary: ""                   # 주 장르
    sub: ""                       # 세부 장르 (선택)

  # 2차 제약 추출용 필드
  features: []                    # 요구 기능 리스트 (비교, 검색, 정렬, 거래 등)

  # 3차 제약 추출용 필드
  style_hint: ""                  # 시각 스타일 키워드 (픽셀아트, SF, 판타지 등)
  input_method: ""                # enum: touch | mouse | gamepad | hybrid
  theme: ""                       # 테마 키워드 (다크, 밝은, 판타지, 현대 등)

  # 규칙 3 필드 (선택)
  identity_anchor: null           # null | "style" | "component" | ["style", "component"]
  anchor_description: null        # string | { style: "", component: "" }
  anchor_priority: null           # "style" | "component" (복수 앵커 충돌 시)

  # 복합 화면 필드 (선택 — target_pattern이 "composite"일 때 필수)
  composite: null                 # 단일 패턴이면 null
  # composite:
  #   screen_name: ""             # 복합 화면 이름
  #   patterns: []                # 포함할 패턴 목록
  #   mode: ""                    # parallel | switching | overlay | mixed
  #   pattern_overrides: {}       # 패턴별 context 오버라이드 (선택)
```

### 2.2 필드 상세

#### target_pattern (필수)

생성할 UI 패턴. [Structure Pattern Registry](structure-pattern-registry.md)에 등록된 패턴명과 일치해야 한다.

```yaml
# 허용값 (레지스트리 기반)
target_pattern: "enum[
  HUD,
  미니맵/월드맵,
  툴팁,
  알림/피드백,
  인벤토리,
  캐릭터 스탯,
  스킬/어빌리티 트리,
  퀘스트 로그,
  대화 시스템,
  저널/코덱스,
  상점,
  제작/조합,
  스코어보드/리더보드,
  채팅,
  메뉴/설정,
  가차/소환,
  강화/인챈트,
  카드 핸드/보드,
  composite
]"
```

#### context (1차 제약 후보)

```yaml
context:
  device:
    type: "enum"
    values: ["mobile-portrait", "mobile-landscape", "mobile-adaptive", "pc", "console", "cross-platform"]
    constraint_tier: "1차 (판별 질문 통과 시)"
    rationale: "디바이스+방향이 바뀌면 레이아웃, 입력 방식, 화면 비율이 근본적으로 달라짐"
    notes:
      mobile-portrait: "세로 고정. 한 손 조작, 좁고 긴 화면. (예: 캐주얼, 방치형)"
      mobile-landscape: "가로 고정. 양손 조작, 넓고 짧은 화면. (예: MOBA, 횡스크롤)"
      mobile-adaptive: "가로/세로 적응형. 양쪽 Structure를 모두 산출하되, 규칙 2의 고정 요소(기능 요건)는 동일. 달라지는 것은 개방 영역(배치, 레이아웃)만. (예: 마비노기 모바일)"
      cross-platform: "PC+모바일+콘솔 등 여러 디바이스를 동시 지원. 가장 제한적인 디바이스(mobile-portrait)를 기준으로 기본 Structure를 산출하고, 디바이스별 변형을 추가 산출. mobile-adaptive와 유사하게 여러 Structure를 병렬 관리하되, 규칙 2 고정 요소는 모든 디바이스에서 동일."

  session_pattern:
    type: "enum"
    values: ["short", "medium", "long"]
    constraint_tier: "1차 (판별 질문 통과 시)"
    rationale: "세션 길이가 바뀌면 정보 접근 속도, 관리 깊이가 근본적으로 달라짐"

  data_scale:
    type: "enum"
    values: ["small", "medium", "large"]
    constraint_tier: "1차 (판별 질문 통과 시)"
    rationale: "데이터 규모가 바뀌면 표시 방식(단일화면/스크롤/탭분류)이 근본적으로 달라짐"

  interaction_frequency:
    type: "enum"
    values: ["rare", "occasional", "frequent", "constant"]
    constraint_tier: "1차 (판별 질문 통과 시)"
    rationale: "접근 빈도가 바뀌면 간소화/상세화 수준이 근본적으로 달라짐"
```

#### genre (1차 또는 2차 — 판별 질문으로 결정)

```yaml
genre:
  primary:
    type: "string"
    examples: ["FPS", "RPG", "전략", "로그라이크", "시뮬레이션", "퍼즐", "플랫포머"]
    constraint_tier: "판별 질문으로 결정"
    classification_rule: |
      판별 질문: "이 장르가 바뀌면 [target_pattern]의 근본 구조가 달라지는가?"
      - Yes → 1차 제약 (예: FPS→RPG는 인벤토리 구조 자체가 변경)
      - No → 2차 제약 (예: 로그라이크→오픈월드는 인벤토리 변형 수준)

  sub:
    type: "string | null"
    examples: ["로그라이크", "오픈월드", "턴제", "실시간", "소울라이크"]
    constraint_tier: "2차"
    rationale: "세부 장르는 대부분 변형 선택에 영향 (부가 기능, 세부 배치)"
```

#### features (2차 제약)

```yaml
features:
  type: "string[]"
  examples:
    - "아이템 비교"
    - "검색/필터"
    - "정렬"
    - "거래 연동"
    - "세트 관리"
    - "무게/용량 제한"
    - "즐겨찾기"
    - "퀵슬롯 지정"
    - "대량 처리"
  constraint_tier: "2차"
  rationale: "기능 추가/제거는 근본 구조가 아닌 변형 수준의 변경"
```

#### style_hint, input_method, theme (3차 제약)

```yaml
style_hint:
  type: "string"
  examples: ["픽셀아트", "SF", "판타지", "미니멀", "수채화", "리얼리스틱"]
  constraint_tier: "3차"
  maps_to: "Style Layer 프리셋 선택"

input_method:
  type: "enum"
  values: ["touch", "mouse", "gamepad", "hybrid"]
  constraint_tier: "3차"
  maps_to: "Component Layer 인터랙션 변형"

theme:
  type: "string"
  examples: ["다크", "밝은", "판타지", "사이버펑크", "중세", "현대"]
  constraint_tier: "3차"
  maps_to: "Style Layer 토큰 오버라이드"
```

#### identity_anchor (규칙 3, 선택)

```yaml
identity_anchor:
  type: "null | string | string[]"
  values: [null, "style", "component", ["style", "component"]]
  default: null
  constraint_tier: "메타 (규칙 3 활성화 조건)"

anchor_description:
  type: "null | string | { style: string, component: string }"
  default: null
  required_when: "identity_anchor가 null이 아닐 때"

anchor_priority:
  type: "null | string"
  values: [null, "style", "component"]
  default: null
  required_when: "identity_anchor가 배열일 때"
```

---

## 3. 자연어 → Intent 변환 프로세스

### 3.1 변환 단계

```
[사용자 자연어 입력]
        │
        ▼
[1단계: target_pattern 식별]
  "인벤토리 만들어줘" → target_pattern: "인벤토리"
        │
        ▼
[2단계: context 필드 추출]
  명시된 정보 추출 + 미명시 필드 추론/질문
        │
        ▼
[3단계: genre 분류 판별]
  판별 질문 적용 → 1차 또는 2차로 분류
        │
        ▼
[4단계: features 추출]
  명시된 기능 요구 + 장르에서 암묵적으로 기대되는 기능
        │
        ▼
[5단계: 3차 제약 추출]
  style_hint, input_method, theme
        │
        ▼
[6단계: identity_anchor 확인]
  명시적 선언이 있는 경우에만 설정
        │
        ▼
[7단계: 미명시 필드 처리]
  필수 필드 중 미명시 → 기본값 적용 또는 사용자에게 질문
        │
        ▼
[Intent 객체 출력]
```

### 3.2 미명시 필드 처리 규칙

```yaml
defaults:
  # 1차 제약 필드 — 미명시 시 사용자에게 질문 (구조를 결정하므로 추론 금지)
  device: "MUST_ASK"
  session_pattern: "MUST_ASK"
  data_scale: "MUST_ASK"
  interaction_frequency: "CAN_INFER"  # 장르+패턴에서 추론 가능

  # 2차 제약 필드 — 미명시 시 빈 배열 (기본 변형 적용)
  features: "[]"

  # 3차 제약 필드 — 미명시 시 기본값 또는 추론
  style_hint: "CAN_INFER"   # 장르에서 추론 가능
  input_method: "CAN_INFER"  # device에서 추론 (mobile→touch, pc→mouse)
  theme: "CAN_INFER"         # style_hint에서 추론 가능

  # 규칙 3 필드 — 미명시 시 null (순방향만 적용)
  identity_anchor: null
  anchor_description: null
  anchor_priority: null
```

처리 우선순위:
1. **MUST_ASK**: 1차 제약 중 미명시 필드 → 사용자에게 명시적으로 질문
2. **CAN_INFER**: 다른 필드에서 추론 가능 → 추론 결과를 사용자에게 확인
3. **기본값**: 2차/3차 제약 중 미명시 → 기본값 적용 (질문 불필요)

### 3.3 추론 규칙

```yaml
inference_rules:
  - from: "device: mobile-portrait | mobile-landscape | mobile-adaptive"
    infer: "input_method: touch"
    confidence: "high"

  - from: "device: pc"
    infer: "input_method: mouse"
    confidence: "high"

  - from: "device: console"
    infer: "input_method: gamepad"
    confidence: "high"

  - from: "사용자가 '모바일'이라고만 언급"
    infer: "device 후보: mobile-portrait | mobile-landscape | mobile-adaptive"
    confidence: "MUST_ASK"
    ask: "화면 방향을 알려주세요 (세로 고정 / 가로 고정 / 적응형)"

  - from: "genre.primary: FPS"
    infer: "interaction_frequency: rare (인벤토리 기준)"
    confidence: "medium"

  - from: "genre.primary: RPG + genre.sub: 로그라이크"
    infer: "session_pattern: short"
    confidence: "medium"

  - from: "genre.primary: MMO"
    infer: "session_pattern: long, data_scale: large"
    confidence: "high"

  - from: "style_hint: 픽셀아트"
    infer: "theme: 레트로"
    confidence: "medium"
```

confidence가 "medium"인 추론은 사용자 확인을 거쳐야 한다. "high"인 추론은 자동 적용 후 Intent 출력에 표시한다.

---

## 4. 변환 예시

### 예시 1: 명시적 입력

```
입력: "모바일 로그라이크 인벤토리, 아이템 20개 이하, 픽셀아트, 아이템 비교 기능 필요"

변환 결과:
intent:
  target_pattern: "인벤토리"
  context:
    device: "mobile-portrait"                  # 명시 (사용자가 "세로 모바일"이라고 답한 후)
    session_pattern: "short"                  # 추론 (로그라이크→short, confidence: medium → 확인 필요)
    data_scale: "small"                       # 명시 (20개 이하)
    interaction_frequency: "frequent"         # 추론 (RPG 인벤토리→frequent)
  genre:
    primary: "RPG"                            # 추론 (로그라이크→RPG)
    sub: "로그라이크"                          # 명시
  features: ["아이템 비교"]                    # 명시
  style_hint: "픽셀아트"                       # 명시
  input_method: "touch"                       # 추론 (mobile→touch, high)
  theme: "레트로"                              # 추론 (픽셀아트→레트로, medium → 확인 필요)
  identity_anchor: null
  anchor_description: null
  anchor_priority: null

제약 분류:
  1차: device=mobile-portrait, session_pattern=short, data_scale=small, interaction_frequency=frequent
       genre.primary=RPG → 판별: "RPG→FPS로 바뀌면 인벤토리 구조가 달라지는가?" → Yes → 1차
  2차: genre.sub=로그라이크 → 판별: "근본 구조 유지, 비교 기능 추가" → 2차
       features=["아이템 비교"] → 2차
  3차: style_hint=픽셀아트, input_method=touch, theme=레트로
```

### 예시 2: 불완전 입력

```
입력: "MMO 인벤토리 만들어줘"

1단계: target_pattern: "인벤토리"
2단계: context 추출 시도
  - device: 미명시 → MUST_ASK
  - session_pattern: 추론 (MMO→long, high) → 자동 적용
  - data_scale: 추론 (MMO→large, high) → 자동 적용
  - interaction_frequency: 추론 (MMO 인벤토리→frequent) → 자동 적용

사용자 질문:
  "디바이스를 알려주세요 (PC / 모바일-세로 / 모바일-가로 / 모바일-적응형 / 콘솔 / 크로스플랫폼)"

사용자 응답: "PC"

최종 Intent:
intent:
  target_pattern: "인벤토리"
  context:
    device: "pc"
    session_pattern: "long"
    data_scale: "large"
    interaction_frequency: "frequent"
  genre:
    primary: "MMO"
    sub: null
  features: []
  style_hint: null                            # 미명시, 추론 불가 → 프리셋 미지정
  input_method: "mouse"
  theme: null
  identity_anchor: null
```

### 예시 3: 역방향 영향 포함

```
입력: "Papers Please 같은 서류 검사 UI. 핵심은 서류를 드래그해서 비교하는 인터랙션이야."

변환 결과:
intent:
  target_pattern: "인벤토리"                   # 서류 관리 → 인벤토리 패턴 응용
  context:
    device: "pc"                              # 추론 (Papers Please→PC)
    session_pattern: "medium"
    data_scale: "small"                       # 서류 수 제한
    interaction_frequency: "constant"         # 핵심 루프
  genre:
    primary: "시뮬레이션"
    sub: "서류 검사"
  features: ["드래그 비교", "다중 문서 동시 열람"]
  style_hint: null
  input_method: "mouse"
  theme: null
  identity_anchor: "component"                # "핵심은 인터랙션" → component 앵커
  anchor_description: "서류를 드래그해서 물리적으로 비교하는 인터랙션"
  anchor_priority: null
```

### 예시 4: 모바일 적응형 (마비노기 모바일 사례)

```
입력: "마비노기 모바일처럼 가로/세로 모두 지원하는 MMO 인벤토리"

변환 결과:
intent:
  target_pattern: "인벤토리"
  context:
    device: "mobile-adaptive"                 # 명시 (가로/세로 모두)
    session_pattern: "long"                   # 추론 (MMO→long, high)
    data_scale: "large"                       # 추론 (MMO→large, high)
    interaction_frequency: "frequent"         # 추론 (MMO 인벤토리→frequent)
  genre:
    primary: "MMO"
    sub: null
  features: []
  style_hint: null
  input_method: "touch"                       # 추론 (mobile-adaptive→touch, high)
  theme: null
  identity_anchor: null

mobile-adaptive 처리:
  파이프라인이 두 번 실행된다:
    1차 실행: device를 "mobile-portrait"로 치환 → portrait용 Structure 산출
    2차 실행: device를 "mobile-landscape"로 치환 → landscape용 Structure 산출

  검증:
    - 양쪽 Structure의 규칙 2 고정 요소(기능 요건)가 동일한가? → 반드시 동일
    - 차이는 개방 영역(배치, 레이아웃)에만 존재하는가? → 반드시 그래야 함

  산출 결과:
    portrait: "탭 분류 리스트형" (세로로 긴 리스트 + 상세는 전체 화면 전환)
    landscape: "다중 탭 그리드형" (좌측 그리드 + 우측 상세 병렬)
    공통 고정: "아이템 목록 표시, 선택, 상세 정보 접근" (규칙 2 충족)
```

---

## 5. 검증 체크리스트

Intent 변환 시:

- [ ] target_pattern이 레지스트리에 존재하는가?
- [ ] 1차 제약 필드(device, session_pattern, data_scale)가 모두 채워졌는가? (MUST_ASK 필드 확인)
- [ ] genre의 제약 단계가 판별 질문으로 결정되었는가? (임의 분류 금지)
- [ ] confidence: medium인 추론이 사용자에게 확인되었는가?
- [ ] identity_anchor가 있을 때 anchor_description이 함께 제공되었는가?
- [ ] 복수 앵커일 때 anchor_priority가 지정되었는가?

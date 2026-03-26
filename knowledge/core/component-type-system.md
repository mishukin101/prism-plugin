# Component Layer 타입 시스템

> 이 문서는 [Text → Game UI 아키텍처 헌법](text-to-game-ui-constitution.md)의 원칙에 따라 작성되었다.
> 컴포넌트 타입은 규칙 2의 **인터페이스 계약**을 정의하며, 변형(variant)은 **개방 영역**에 해당한다.

---

## 1. 설계 원칙

### 1.1 타입 추출 방법

[Structure Pattern Registry](structure-pattern-registry.md)의 18패턴에서 정의된 컴포넌트를 분석하여, 동일한 인터페이스 계약을 공유하는 컴포넌트를 하나의 **원자 타입(Atomic Type)**으로 추상화했다.

분류 기준: "이 컴포넌트가 수용하는 데이터의 형태와 표현해야 하는 상태가 같은가?"

### 1.2 타입 시스템 구조

```
원자 타입 (Atomic Type)     — 더 이상 분해할 수 없는 최소 컴포넌트
복합 타입 (Composite Type)  — 원자 타입의 조합으로 정의되는 상위 컴포넌트
```

각 타입은 다음을 명시한다:
- **인터페이스 계약 (고정)**: 어떤 변형이든 반드시 보장해야 할 최소 입출력
- **변형 목록 (개방)**: 인터페이스 계약을 충족하는 한 자유로운 시각적/구조적 변형
- **Props 스키마**: 고정 props(항상 필요)과 선택 props(변형에 따라 추가)

---

## 2. 원자 타입 (Atomic Types)

### AT-01. 데이터 슬롯 (Data Slot)

단일 데이터 항목을 담고, 상태를 표현하는 최소 단위.

```yaml
type: "data-slot"

contract:
  input: "단일 데이터 객체 (또는 빈 상태)"
  output:
    - "데이터 내용의 시각적 표현"
    - "현재 상태(선택/비선택/비활성/빈) 표현"

props:
  fixed:
    - data: "any | null"          # 담고 있는 데이터
    - state: "enum[idle, selected, disabled, empty]"
  optional:
    - quantity: "number"          # 수량 표시
    - cooldown: "number(0-1)"    # 쿨다운 비율
    - locked: "boolean"          # 잠금 상태
    - level: "number"            # 강화 단계
    - rarity: "string"           # 등급/희귀도
    - cost: "number"             # 사용 비용 (카드 코스트 등)
    - effect_text: "string"      # 효과 설명 (카드 효과 등)

variants:
  - "icon-slot"      # 아이콘 중심 표시 (인벤토리 그리드)
  - "text-slot"      # 텍스트 중심 표시 (리스트형 인벤토리)
  - "combined-slot"  # 아이콘+텍스트 혼합
  - "radial-slot"    # 원형 배치 (휠 메뉴)
  - "card"           # 카드형 (비용+효과+이미지, 카드 게임)
  - "enhancement"    # 강화 슬롯 (대상 아이템+강화 단계)

used_by:
  - "인벤토리 > 아이템 슬롯"
  - "HUD > 액션 슬롯"
  - "제작 > 레시피/조합 슬롯"
  - "가차/소환 > 결과 카드"
  - "강화/인챈트 > 강화 슬롯"
  - "카드 핸드/보드 > 카드"
  - "카드 핸드/보드 > 보드 슬롯"
```

### AT-02. 리스트 항목 (List Item)

목록 내 단일 행으로, 핵심 정보를 요약 표시하고 선택 가능.

```yaml
type: "list-item"

contract:
  input: "항목 데이터 (제목 + 최소 1개 부가 정보)"
  output:
    - "항목 제목과 요약 정보의 시각적 표현"
    - "선택/포커스 상태 표현"
    - "항목 상태(진행중/완료/잠금 등) 표현"

props:
  fixed:
    - title: "string"
    - state: "enum[default, selected, focused, completed, locked]"
  optional:
    - subtitle: "string"
    - icon: "image"
    - badge: "string | number"    # 알림 배지, 수량 등
    - progress: "number(0-1)"
    - metadata: "key-value[]"     # 가격, 수치 등 부가 정보

variants:
  - "simple"         # 제목만 (메뉴 항목)
  - "descriptive"    # 제목+설명 (퀘스트)
  - "multi-column"   # 다중 열 (스코어보드, 스탯)
  - "expandable"     # 펼침/접힘 (하위 목표)

used_by:
  - "퀘스트 로그 > 퀘스트 항목"
  - "상점 > 상품 항목"
  - "메뉴 > 메뉴 항목"
  - "스코어보드 > 랭킹 행"
  - "캐릭터 스탯 > 스탯 항목"
  - "저널 > 항목 목록"
```

### AT-03. 상태 표시기 (Status Indicator)

실시간으로 변하는 수치 또는 상태를 지속적으로 표시.

```yaml
type: "status-indicator"

contract:
  input: "수치 데이터 (현재값, 최대값) 또는 상태 열거값"
  output:
    - "현재값/최대값 비율의 시각적 표현"
    - "위험/정상/버프 등 상태 구간 표현"

props:
  fixed:
    - current_value: "number"
    - max_value: "number"
    - status_tier: "enum[normal, warning, critical, buffed]"
  optional:
    - label: "string"
    - secondary_value: "number"   # 쉴드, 임시 HP 등
    - change_rate: "number"       # 초당 변화량 (재생 등)

variants:
  - "bar"          # 가로/세로 바
  - "radial"       # 원형 게이지
  - "numeric"      # 숫자만 표시
  - "icon-state"   # 아이콘 변화로 상태 표현
  - "segmented"    # 분할 하트/칸 (젤다식)

used_by:
  - "HUD > 상태 표시기 (HP, MP, 스태미나)"
  - "HUD > 경험치 바"
  - "캐릭터 스탯 > 능력치 게이지"
  - "강화/인챈트 > 성공 확률 게이지"
  - "가차/소환 > 천장 게이지"
```

### AT-04. 텍스트 블록 (Text Block)

텍스트 콘텐츠를 발신자/맥락과 함께 표시하는 단위.

```yaml
type: "text-block"

contract:
  input: "텍스트 내용 + 발신자/출처 정보"
  output:
    - "텍스트 내용을 가독성 있게 표시"
    - "발신자/출처를 식별 가능하게 표시"

props:
  fixed:
    - content: "string"
    - source: "string | null"     # 화자명, 시스템명 등
  optional:
    - portrait: "image"           # 화자 초상화
    - timestamp: "datetime"
    - type: "enum[dialogue, system, player, narrator]"
    - emphasis: "enum[normal, important, whisper]"

variants:
  - "dialogue-box"    # 전통적 대화 박스
  - "speech-bubble"   # 말풍선
  - "message-bubble"  # 채팅 메시지
  - "toast"           # 일시적 알림
  - "log-entry"       # 로그 스타일

used_by:
  - "대화 시스템 > 대화 박스"
  - "채팅 > 메시지 버블"
  - "알림 > 알림 메시지"
  - "저널 > 상세 뷰 (본문)"
```

### AT-05. 입력 컨트롤 (Input Control)

사용자의 입력을 수용하고 현재 값을 표시.

```yaml
type: "input-control"

contract:
  input: "현재 값 + 허용 범위/옵션"
  output:
    - "현재 값을 표시"
    - "값 변경 인터랙션을 제공"

props:
  fixed:
    - value: "any"
    - editable: "boolean"
  optional:
    - label: "string"
    - range: "{min, max, step}"   # 숫자 범위
    - options: "string[]"          # 선택지 목록
    - placeholder: "string"

variants:
  - "text-input"    # 텍스트 입력 필드
  - "selector"      # 드롭다운/선택 목록
  - "slider"        # 슬라이더
  - "toggle"        # 온/오프 토글
  - "stepper"       # 증감 버튼 (+/-)
  - "choice-list"   # 대화 선택지
  - "action-button" # 실행 버튼 (뽑기, 강화 등)

used_by:
  - "채팅 > 입력 필드"
  - "대화 시스템 > 선택지 목록"
  - "메뉴 > 설정 컨트롤"
  - "캐릭터 스탯 > 포인트 분배"
  - "상점 > 수량 선택"
  - "가차/소환 > 뽑기 버튼"
```

### AT-06. 그래프 노드 (Graph Node)

연결 관계를 가진 네트워크 내의 단일 지점.

```yaml
type: "graph-node"

contract:
  input: "노드 데이터 + 연결 관계 정보"
  output:
    - "노드 내용(아이콘/텍스트)을 표시"
    - "노드 상태(해금/미해금/활성/비활성) 표현"
    - "연결된 노드와의 관계를 시각적으로 표현"

props:
  fixed:
    - data: "any"
    - state: "enum[locked, unlockable, unlocked, active]"
    - connections: "node_id[]"
  optional:
    - cost: "number"              # 해금 비용
    - level: "number"             # 강화 단계
    - prerequisites: "node_id[]"

variants:
  - "skill-node"     # 스킬 트리 노드
  - "tech-node"      # 기술 연구 노드
  - "map-node"       # 맵 위 관심 지점

used_by:
  - "스킬 트리 > 스킬 노드"
  - "미니맵 > 마커/아이콘 (맵 노드 변형)"
```

### AT-07. 커넥터 (Connector)

두 요소 간의 관계를 시각적으로 연결.

```yaml
type: "connector"

contract:
  input: "시작점 + 끝점 + 관계 유형"
  output:
    - "두 요소 사이의 시각적 연결"
    - "관계 상태(활성/비활성/조건부) 표현"

props:
  fixed:
    - from: "element_ref"
    - to: "element_ref"
    - state: "enum[active, inactive, conditional]"
  optional:
    - direction: "enum[one-way, two-way, none]"
    - label: "string"

variants:
  - "line"         # 직선
  - "arrow"        # 방향 화살표
  - "curve"        # 곡선
  - "dashed"       # 점선 (조건부)

used_by:
  - "스킬 트리 > 연결선"
  - "저널 > 관계도 연결"
```

### AT-08. 뷰어 (Viewer)

공간적/계층적 콘텐츠를 렌더링하는 캔버스 영역.

```yaml
type: "viewer"

contract:
  input: "렌더링할 콘텐츠 데이터 + 뷰 상태(위치, 줌)"
  output:
    - "콘텐츠를 지정된 뷰 상태에 맞게 렌더링"
    - "뷰 조작(패닝, 줌) 인터랙션 제공"

props:
  fixed:
    - content_data: "any"
    - view_position: "{x, y}"
    - zoom_level: "number"
  optional:
    - bounds: "{min, max}"        # 이동 제한
    - zoom_range: "{min, max}"
    - overlay_layers: "layer[]"   # 오버레이 레이어

variants:
  - "map-view"       # 지도 뷰 (미니맵, 월드맵)
  - "tree-view"      # 트리/그래프 뷰 (스킬 트리)
  - "grid-view"      # 그리드 뷰 (인벤토리, 제작)

used_by:
  - "미니맵 > 맵 뷰어"
  - "스킬 트리 > 트리 캔버스"
  - "인벤토리 > 그리드 컨테이너 (대규모)"
```

---

## 3. 복합 타입 (Composite Types)

원자 타입을 조합하여 정의되는 상위 컴포넌트. 조합 규칙을 명시한다.

### CT-01. 정보 패널 (Info Panel)

상세 정보를 구조화하여 표시하는 복합 영역.

```yaml
type: "info-panel"
composed_of:
  required:
    - "text-block (x1+)"          # 최소 1개의 텍스트 영역
  optional:
    - "list-item (x0+)"           # 속성/스탯 리스트
    - "data-slot (x0+)"           # 아이콘/이미지 슬롯
    - "status-indicator (x0+)"    # 수치 게이지
    - "input-control (x0+)"       # 액션 버튼

contract:
  input: "대상 엔티티의 상세 데이터"
  output:
    - "대상의 속성/설명을 구조화하여 표시"
    - "가능한 액션을 노출"

variants:
  - "tooltip"        # 일시적 오버레이 (호버/탭 트리거)
  - "sidebar"        # 고정 사이드 패널
  - "modal"          # 전체/부분 화면 모달
  - "inline"         # 리스트 내 인라인 확장
  - "comparison"     # 병렬 비교 (두 엔티티)

used_by:
  - "인벤토리 > 상세 패널"
  - "툴팁 > 정보 패널"
  - "상점 > 거래 확인"
  - "제작 > 결과 미리보기"
  - "저널 > 상세 뷰"
  - "강화/인챈트 > 결과 표시 (comparison 변형)"
```

### CT-02. 스크롤 목록 (Scroll List)

필터링/정렬 가능한 항목 목록.

```yaml
type: "scroll-list"
composed_of:
  required:
    - "list-item (x1+)"
  optional:
    - "input-control (x0-2)"      # 검색/필터/정렬 컨트롤

contract:
  input: "항목 데이터 배열 + 필터/정렬 상태"
  output:
    - "필터/정렬된 항목을 순서대로 표시"
    - "스크롤/페이지 이동 인터랙션 제공"

variants:
  - "flat-list"       # 단순 리스트
  - "grouped-list"    # 카테고리 그룹핑
  - "tabbed-list"     # 탭으로 카테고리 전환
  - "virtual-list"    # 대량 데이터 가상 스크롤

used_by:
  - "인벤토리 > 아이템 목록 (리스트형)"
  - "퀘스트 로그 > 퀘스트 목록"
  - "퀘스트 로그 > 목표 리스트 (하위 목표 나열)"
  - "상점 > 상품 목록"
  - "저널 > 항목 목록"
  - "채팅 > 메시지 스트림"
  - "스코어보드 > 랭킹 목록"
```

### CT-03. 슬롯 그리드 (Slot Grid)

데이터 슬롯을 격자로 배열한 컨테이너.

```yaml
type: "slot-grid"
composed_of:
  required:
    - "data-slot (x1+)"
  optional:
    - "input-control (x0-2)"      # 정렬/필터

contract:
  input: "슬롯 데이터 배열 + 그리드 크기"
  output:
    - "데이터 슬롯을 격자로 배열하여 표시"
    - "슬롯 선택/드래그 인터랙션 제공"

variants:
  - "fixed-grid"      # 고정 크기 격자
  - "responsive-grid"  # 화면 크기 반응형
  - "expandable-grid"  # 확장 가능 (가방 확장)
  - "shaped-grid"      # 테트리스형 공간 (Resident Evil식)

used_by:
  - "인벤토리 > 그리드형 아이템 배치"
  - "제작 > 재료 슬롯 그리드"
  - "HUD > 핫바/퀵슬롯"
```

### CT-04. 노드 그래프 (Node Graph)

그래프 노드와 커넥터를 뷰어 위에 배치한 시스템.

```yaml
type: "node-graph"
composed_of:
  required:
    - "viewer (x1)"
    - "graph-node (x1+)"
    - "connector (x0+)"
  optional:
    - "info-panel (x0-1)"         # 선택한 노드 상세

contract:
  input: "노드+연결 데이터 + 뷰 상태"
  output:
    - "노드와 연결을 뷰어 위에 렌더링"
    - "노드 선택/해금 인터랙션 제공"
    - "뷰 조작(패닝, 줌) 제공"

variants:
  - "tree-layout"     # 계층형 트리
  - "constellation"   # 별자리형 (자유 배치)
  - "grid-layout"     # 격자 기반 노드 배치

used_by:
  - "스킬 트리 > 트리 전체"
  - "미니맵 > 맵 뷰 + 마커 (뷰어+노드 조합)"
```

---

## 4. 타입 간 관계 맵

```
                        [복합 타입]
                            │
        ┌───────────┬───────┼───────┬──────────┐
        │           │       │       │          │
   info-panel  scroll-list slot-grid node-graph │
        │           │       │       │          │
        ├───────────┼───────┼───────┼──────────┘
        │           │       │       │
        ▼           ▼       ▼       ▼
                    [원자 타입]
   ┌─────────┬────────────┬─────────────┬──────────┐
   │         │            │             │          │
data-slot list-item status-indicator text-block  input-control
                                                     │
                                        graph-node  connector  viewer
```

모든 복합 타입은 원자 타입만으로 구성된다. 복합 타입이 다른 복합 타입을 포함하는 것은 허용하되, 순환 참조는 금지한다.

---

## 5. Props 시스템

### 5.1 고정 Props vs 선택 Props

- **고정 Props**: 인터페이스 계약의 일부. 모든 변형에서 반드시 수용해야 하는 데이터.
- **선택 Props**: 특정 변형이나 맥락에서만 필요한 데이터. 미제공 시 기본값 또는 비표시.

### 5.2 생성(Generated) Props

AI가 창의적으로 결정하는 Props. 고정/선택이 아닌 값으로, Style Layer와의 접점.

```yaml
generated_props:  # 예시: data-slot
  - visual_shape: "결정됨 by Style Layer"
  - animation: "결정됨 by Style Layer"
  - sound_feedback: "결정됨 by Style Layer"
```

생성 Props는 규칙 2의 개방 영역에 해당하며, 별도로 열거하지 않는다.

### 5.3 데이터 타입

```
string          문자열
number          숫자
number(0-1)     0~1 범위 비율
boolean         참/거짓
enum[a,b,c]     열거형
image           이미지 참조
datetime        날짜시간
any             임의 데이터
element_ref     다른 컴포넌트 참조
key-value[]     키-값 쌍 배열
node_id[]       노드 ID 배열
layer[]         레이어 배열
{...}           객체 (내부 필드 명시)
```

---

## 6. 컴포넌트 간 데이터 동기화

복합 화면(composite-screen-rules.md)에서 동일 데이터를 여러 패턴이 다른 컴포넌트로 표시하는 경우(예: 아이템 데이터를 인벤토리에서는 data-slot으로, HUD 핫바에서는 또 다른 data-slot으로), 컴포넌트 간 데이터 동기화가 필요하다.

### 6.1 동기화 원칙

- **단일 데이터 원본(Single Source of Truth)**: 동일 데이터를 표시하는 모든 컴포넌트는 동일한 데이터 원본을 참조한다. 컴포넌트가 데이터를 복제하지 않는다.
- **반응형 갱신**: 데이터 원본이 변경되면, 해당 데이터를 참조하는 모든 컴포넌트 인스턴스가 자동 갱신된다.
- **패턴 간 동기화는 C3(interference)에서 선언**: 어떤 패턴이 데이터를 변경(emits)하고 어떤 패턴이 영향을 받는지(receives)는 레지스트리의 interference 필드에서 정의한다.
- **컴포넌트 간 동기화는 데이터 레이어에서 처리**: 컴포넌트가 직접 다른 컴포넌트에 데이터를 전달하지 않는다. 데이터 원본 → 컴포넌트 방향의 단방향 흐름만 허용한다.

### 6.2 동기화 흐름

```
[데이터 원본] ─── 참조 ──→ [패턴 A > 컴포넌트 A 인스턴스]
      │
      └─── 참조 ──→ [패턴 B > 컴포넌트 B 인스턴스]

사용자가 패턴 A에서 데이터 변경
  → 데이터 원본 갱신
  → 패턴 B의 컴포넌트 B 인스턴스 자동 갱신
  → (C3 interference의 data_sync로 선언됨)
```

---

## 7. 검증 체크리스트

새로운 컴포넌트 타입을 추가할 때:

- [ ] 인터페이스 계약(contract)이 input/output으로 명시되어 있는가? (규칙 2)
- [ ] 고정 Props와 선택 Props가 구분되어 있는가? (규칙 2)
- [ ] 변형(variants)이 인터페이스 계약을 모두 충족하는가? (규칙 2)
- [ ] 기존 원자 타입으로 표현 가능한데 새 타입을 만들지 않았는가? (중복 방지)
- [ ] 복합 타입인 경우 구성 요소(composed_of)가 명시되어 있는가?
- [ ] used_by에 최소 1개 이상의 패턴이 연결되어 있는가? (사용처 없는 타입 금지)

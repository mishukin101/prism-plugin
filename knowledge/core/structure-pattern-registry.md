# Structure Layer 패턴 레지스트리

> 이 문서는 [Text → Game UI 아키텍처 헌법](text-to-game-ui-constitution.md)의 원칙에 따라 작성되었다.
> 모든 패턴은 등록 템플릿을 충족하며, 세 가지 관계 규칙의 검증 체크리스트를 통과해야 한다.

---

## Device 매핑 테이블

레지스트리의 모든 `"디바이스: 모바일"` 조건은 아래 매핑에 따라 해석한다.

```yaml
device_mapping:
  "디바이스: 모바일":
    mobile-portrait: "세로 기준 레이아웃 적용. 한 손 조작, 좁고 긴 화면."
    mobile-landscape: "가로 기준 레이아웃 적용. 양손 조작, 넓고 짧은 화면. PC/콘솔과 유사한 배치 가능."
    mobile-adaptive: "portrait + landscape 양쪽 Structure를 모두 산출. 규칙 2 고정 요소는 동일, 개방 영역(배치/레이아웃)만 다름."

  "디바이스: PC/콘솔":
    pc: "마우스+키보드, 큰 화면, 호버 가능."
    console: "게임패드, TV 크기 화면, 포커스 기반."

  "cross-platform":
    처리: "가장 제한적인 디바이스(mobile-portrait)를 기준으로 기본 Structure를 산출하고, 디바이스별 변형을 추가 산출. mobile-adaptive와 유사하게 여러 Structure를 병렬 관리하되, 규칙 2 고정 요소는 모든 디바이스에서 동일."
```

---

## 등록 템플릿

```yaml
pattern:
  name: ""
  category: ""
  description: ""

  constraint_mapping:
    primary:                  # 1차 제약 → 이 패턴이 후보군에 포함되는 조건
      - condition: ""
        implies: ""
    variants:                 # 2차 제약 → 후보군 내 변형
      - name: ""
        trigger: ""
        adds: ""
        level: ""             # structural | functional | layout (변형 수준)

  fixed:
    structure: [""]           # 기능 요건 (Functional Requirement)
    component:                # 인터페이스 계약 (Interface Contract)
      - name: ""
        contract: ""
    style:
      universal: [""]         # 보편 고정 (Quality Floor)
      conditional:            # 조건부 고정
        - condition: ""
          requirement: ""

  reverse_influence:
    style_compatible: true
    component_compatible: true

  # 복합 화면 관련 (composite-screen-rules.md 연동)
  default_attention: ""       # passive | glanceable | focused | immersive
  attention_conditions:       # 맥락에 따른 attention 변동 (선택)
    - condition: ""
      attention: ""

  interference:               # 패턴 간 간섭 선언 (composite-screen-rules.md C3)
    emits: []                 # 이 패턴이 다른 패턴에 보내는 영향
    receives: []              # 다른 패턴에서 이 패턴으로 오는 영향
    locks: []                 # 이 패턴이 활성일 때 잠기는 리소스

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

### variant level 분류

```yaml
variant_levels:
  structural: "레이아웃/배치 방식이 변경됨 (예: 병렬→순차, 탭 추가)"
  functional: "기능이 추가/제거됨 (예: 비교 패널, 검색 필터)"
  layout: "동일 구조 내 세부 배치만 변경 (예: 좌우→상하)"
```

규칙 3의 Component 앵커가 변형을 강제 선택할 때, structural/functional 수준의 변형만 대상이 된다. layout 수준은 개방 영역에 해당하므로 강제 선택 대상이 아니다.

---

## 카테고리 A: 정보 표시

### A1. HUD (Head-Up Display)

```yaml
pattern:
  name: "HUD"
  category: "정보 표시"
  description: "게임 플레이 중 지속적으로 표시되는 핵심 상태 정보 오버레이"

  constraint_mapping:
    primary:
      - condition: "실시간 상태 모니터링이 필요한 게임"
        implies: "게임플레이 화면 위에 상시 표시되는 정보 레이어"
      - condition: "디바이스: 모바일 → 화면 점유율 최소화"
        implies: "축약형, 아이콘 중심, 엄지 영역 회피"
      - condition: "디바이스: PC/콘솔 → 화면 여유"
        implies: "가장자리 배치, 텍스트+아이콘 혼합 가능"
      - condition: "장르: FPS/TPS → 조준 중심"
        implies: "중앙 크로스헤어 + 하단 탄약/체력"
      - condition: "장르: RPG/MMORPG → 다수 리소스"
        implies: "다중 바, 핫바, 파티 상태"
      - condition: "장르: 전략/시뮬 → 자원 + 미니맵"
        implies: "상단 자원 바 + 코너 미니맵"
    variants:
      - name: "미니멀 HUD"
        trigger: "몰입감 우선, 정보 최소화 요구"
        adds: "상황에 따라 나타났다 사라지는 동적 표시"
        level: "structural"
      - name: "커스터마이즈 HUD"
        trigger: "PC MMO, 사용자 배치 요구"
        adds: "드래그 가능한 위젯, 크기/위치 조정"
        level: "functional"
      - name: "다이제틱 HUD"
        trigger: "게임 세계 내 정보 표시 (예: 데드 스페이스)"
        adds: "캐릭터/환경에 통합된 UI 요소"
        level: "structural"

  fixed:
    structure:
      - "게임 플레이 화면 위에 레이어로 표시된다"
      - "핵심 게임 상태(최소 1개 이상)를 실시간 반영한다"
      - "게임플레이 조작을 방해하지 않는다"
    component:
      - name: "상태 표시기"
        contract: "수치 데이터를 수용하고, 현재값/최대값 비율을 시각적으로 표현"
      - name: "액션 슬롯"
        contract: "할당된 능력/아이템을 표시하고, 쿨다운/사용가능 상태를 표현"
    style:
      universal:
        - "게임 화면 위에서 가독성이 보장된다 (배경과 충분한 대비)"
        - "위험/긴급 상태가 정상 상태와 시각적으로 구분 가능하다"
      conditional:
        - condition: "파티/팀 시스템이 존재할 때"
          requirement: "자신의 상태와 파티원 상태가 구분 가능하다"

  reverse_influence:
    style_compatible: true
    component_compatible: true

  default_attention: "passive"
  attention_conditions: []

  interference:
    emits: []
    receives:
      - type: "data_sync"
        source: "인벤토리"
        trigger: "장비 변경, 아이템 사용"
        effect: "핫바/장비 슬롯 갱신"
      - type: "data_sync"
        source: "스킬/어빌리티 트리"
        trigger: "스킬 해금/변경"
        effect: "액션 슬롯 갱신"
    locks: []

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

### A2. 미니맵 / 월드맵

```yaml
pattern:
  name: "미니맵/월드맵"
  category: "정보 표시"
  description: "게임 세계의 공간 정보를 축약 또는 전체 표시하는 지도 시스템"

  constraint_mapping:
    primary:
      - condition: "탐색 가능한 공간이 존재하는 게임"
        implies: "플레이어 위치와 주변/전체 지형 정보 표시"
      - condition: "디바이스: 모바일 → 화면 제한"
        implies: "토글식 전체 맵 또는 소형 코너 미니맵"
      - condition: "디바이스: PC/콘솔 → 상시 미니맵 가능"
        implies: "코너 미니맵 + 전체 맵 전환"
      - condition: "세계 규모: 소규모 (방 단위)"
        implies: "미니맵 불필요 또는 층 표시 정도"
      - condition: "세계 규모: 대규모 (오픈월드)"
        implies: "줌/패닝 가능한 다층 맵 필수"
    variants:
      - name: "안개 탐사형"
        trigger: "미탐색 영역 개념이 존재"
        adds: "탐색/미탐색 영역 구분, 점진적 해금"
        level: "functional"
      - name: "핀/마커형"
        trigger: "사용자 마킹 또는 퀘스트 마커 필요"
        adds: "마커 배치/제거, 마커 유형 필터링"
        level: "functional"
      - name: "실시간 추적형"
        trigger: "멀티플레이어 또는 동적 이벤트"
        adds: "다른 플레이어/이벤트 실시간 위치 표시"
        level: "functional"

  fixed:
    structure:
      - "플레이어의 현재 위치를 표시한다"
      - "공간의 상대적 방향/거리를 인지할 수 있다"
    component:
      - name: "맵 뷰어"
        contract: "지형 데이터를 수용하고, 플레이어 위치를 표시하며, 확대/축소가 가능"
      - name: "마커/아이콘"
        contract: "위치 데이터를 수용하고, 유형별 시각 구분을 표현"
    style:
      universal:
        - "플레이어 위치가 주변 요소와 명확히 구분된다"
        - "방향 정보(북쪽 등)가 인지 가능하다"
      conditional:
        - condition: "미탐색 영역이 존재할 때"
          requirement: "탐색 영역과 미탐색 영역이 시각적으로 구분된다"

  reverse_influence:
    style_compatible: true
    component_compatible: true

  default_attention: "passive"
  attention_conditions:
    - condition: "전체 맵 모드로 전환 시"
      attention: "focused"

  interference:
    emits:
      - type: "state_transition"
        target: "퀘스트 로그"
        trigger: "퀘스트 마커 클릭"
        effect: "해당 퀘스트 상세 열기"
    receives:
      - type: "data_sync"
        source: "퀘스트 로그"
        trigger: "퀘스트 추적 설정"
        effect: "퀘스트 목표 마커 표시/갱신"
    locks:
      - resource: "게임 조작"
        scope: "full"
        condition: "전체 맵 모드 활성 시"
        release: "전체 맵 닫기"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

### A3. 툴팁

```yaml
pattern:
  name: "툴팁"
  category: "정보 표시"
  description: "특정 요소에 대한 상세 정보를 일시적으로 표시하는 오버레이"

  constraint_mapping:
    primary:
      - condition: "디바이스: PC → 마우스 호버 가능"
        implies: "호버 트리거, 커서 근처 표시"
      - condition: "디바이스: 모바일 → 호버 불가"
        implies: "롱프레스/탭 트리거, 화면 중앙 또는 요소 근처 표시"
      - condition: "디바이스: 콘솔 → 포커스 기반"
        implies: "선택/포커스 트리거, 고정 위치 표시"
      - condition: "정보 밀도: 높음 (RPG 아이템 스탯)"
        implies: "다중 섹션 구조, 비교 기능 가능"
      - condition: "정보 밀도: 낮음 (이름+설명 정도)"
        implies: "단일 박스, 간결한 표시"
    variants:
      - name: "비교 툴팁"
        trigger: "장비/아이템 비교 요구"
        adds: "현재 장착 아이템과 나란히 비교 표시"
        level: "functional"
      - name: "확장형 툴팁"
        trigger: "추가 키 입력으로 상세 확장"
        adds: "기본 → 상세 2단계 표시"
        level: "structural"

  fixed:
    structure:
      - "특정 요소의 상세 정보를 표시한다"
      - "트리거 해제 시 사라진다"
      - "게임플레이 화면 위에 오버레이로 표시된다"
    component:
      - name: "정보 패널"
        contract: "대상 데이터를 수용하고, 항목명/수치/설명을 구조화하여 표시"
    style:
      universal:
        - "배경과 충분한 대비로 가독성이 보장된다"
        - "표시 대상 요소와의 관계(어떤 요소의 툴팁인지)가 인지 가능하다"
      conditional:
        - condition: "수치 비교가 존재할 때"
          requirement: "증가/감소가 시각적으로 구분 가능하다 (색상 등)"

  reverse_influence:
    style_compatible: true
    component_compatible: false

  default_attention: "glanceable"
  attention_conditions: []

  interference:
    emits: []
    receives: []
    locks: []

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

### A4. 알림 / 피드백

```yaml
pattern:
  name: "알림/피드백"
  category: "정보 표시"
  description: "이벤트 발생 시 일시적으로 표시되는 상태 변화 및 알림 메시지"

  constraint_mapping:
    primary:
      - condition: "게임 내 이벤트/상태 변화 알림이 필요"
        implies: "일시적 표시 후 자동 사라짐"
      - condition: "전투 중심 게임"
        implies: "데미지 넘버, 상태 효과, 콤보 표시"
      - condition: "진행/수집 중심 게임"
        implies: "획득 알림, 업적, 레벨업 표시"
    variants:
      - name: "전투 피드백형"
        trigger: "실시간 전투 시스템"
        adds: "데미지 넘버, 크리티컬 표시, 상태 이상 아이콘"
        level: "functional"
      - name: "토스트형"
        trigger: "비전투 이벤트 알림"
        adds: "화면 가장자리 슬라이드 인/아웃"
        level: "structural"
      - name: "누적 로그형"
        trigger: "알림 히스토리 필요"
        adds: "알림 로그 패널, 스크롤 가능"
        level: "structural"

  fixed:
    structure:
      - "이벤트 발생과 연동하여 표시된다"
      - "일정 시간 후 자동으로 사라지거나 축소된다"
      - "게임플레이 조작을 차단하지 않는다"
    component:
      - name: "알림 메시지"
        contract: "이벤트 데이터를 수용하고, 유형/중요도를 시각적으로 구분하여 표시"
    style:
      universal:
        - "중요도가 다른 알림이 시각적으로 구분 가능하다"
        - "게임 화면 위에서 가독성이 보장된다"
      conditional:
        - condition: "전투 피드백이 존재할 때"
          requirement: "긍정적 피드백(회복 등)과 부정적 피드백(데미지 등)이 구분 가능하다"

  reverse_influence:
    style_compatible: true
    component_compatible: false

  default_attention: "glanceable"
  attention_conditions: []

  interference:
    emits: []
    receives:
      - type: "data_sync"
        source: "모든 패턴"
        trigger: "이벤트 발생 (아이템 획득, 퀘스트 완료 등)"
        effect: "알림 메시지 생성"
    locks: []

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

---

## 카테고리 B: 자원 관리

### B1. 인벤토리

```yaml
pattern:
  name: "인벤토리"
  category: "자원 관리"
  description: "플레이어가 소유한 아이템의 열람, 선택, 관리를 위한 시스템"

  constraint_mapping:
    primary:
      - condition: "디바이스: 모바일 + 아이템 소규모(~20개)"
        implies: "단일 화면 리스트형 또는 단일 화면 그리드형"
      - condition: "디바이스: 모바일 + 아이템 중규모(20~50개)"
        implies: "탭 분류 리스트형 또는 스크롤 그리드형"
      - condition: "디바이스: PC/콘솔 + 아이템 중규모(20~100개)"
        implies: "단일 탭 그리드형 또는 리스트+상세 패널형"
      - condition: "디바이스: PC/콘솔 + 아이템 대규모(100개+)"
        implies: "다중 탭 그리드형 또는 가방 시뮬레이션형"
      - condition: "장르: FPS → 인벤토리 접근 빈도 낮음"
        implies: "간소화된 무기/장비 슬롯형"
      - condition: "장르: RPG/MMO → 인벤토리 접근 빈도 높음"
        implies: "상세 관리 기능, 정렬/검색/필터 필수"
    variants:
      - name: "비교 패널 변형"
        trigger: "아이템 비교가 빈번 (로그라이크, RPG)"
        adds: "장착 아이템과 선택 아이템 병렬 비교"
        level: "functional"
      - name: "거래 연동 변형"
        trigger: "MMO 거래/우편 시스템"
        adds: "아이템 선택 → 거래 전송 흐름"
        level: "functional"
      - name: "세트 관리 변형"
        trigger: "장비 세트/프리셋 시스템"
        adds: "세트 저장/로드/전환"
        level: "functional"
      - name: "무게/용량 변형"
        trigger: "소지 무게/용량 제한"
        adds: "현재 무게/용량 표시, 초과 경고"
        level: "functional"

  fixed:
    structure:
      - "소유 아이템 목록을 표시한다"
      - "아이템을 선택할 수 있다"
      - "선택된 아이템의 상세 정보에 접근할 수 있다"
    component:
      - name: "아이템 슬롯"
        contract: "아이템 데이터 수용, 선택/비선택 상태 표현, 빈 슬롯 상태 표현"
      - name: "상세 패널"
        contract: "아이템 속성 표시, 액션(장착/사용/버리기) 노출"
    style:
      universal:
        - "선택 상태와 비선택 상태가 시각적으로 구분 가능"
        - "빈 슬롯과 채워진 슬롯이 구분 가능"
      conditional:
        - condition: "등급 시스템이 존재할 때"
          requirement: "등급/희귀도 차이가 인지 가능"
        - condition: "장착 시스템이 존재할 때"
          requirement: "장착 중인 아이템이 미장착과 구분 가능"

  reverse_influence:
    style_compatible: true
    component_compatible: true

  default_attention: "focused"
  attention_conditions: []

  interference:
    emits:
      - type: "data_sync"
        target: "HUD"
        trigger: "아이템 장착/해제/사용"
        effect: "핫바/장비 슬롯 갱신"
      - type: "state_transition"
        target: "상점"
        trigger: "상점 NPC 인터랙션"
        effect: "상점 패턴을 오버레이 모드로 열기"
    receives:
      - type: "data_sync"
        source: "제작/조합"
        trigger: "제작 완료"
        effect: "인벤토리에 아이템 추가"
      - type: "data_sync"
        source: "상점"
        trigger: "구매/판매"
        effect: "인벤토리 아이템 추가/제거"
    locks:
      - resource: "게임 조작"
        scope: "full"
        condition: "인벤토리가 전체 화면/오버레이로 열려 있을 때"
        release: "인벤토리 닫기"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

### B2. 캐릭터 스탯

```yaml
pattern:
  name: "캐릭터 스탯"
  category: "자원 관리"
  description: "캐릭터의 능력치, 레벨, 경험치 등 성장 상태를 열람/관리하는 시스템"

  constraint_mapping:
    primary:
      - condition: "스탯 수: 소규모(~5개)"
        implies: "단일 화면 요약형"
      - condition: "스탯 수: 중규모(5~15개)"
        implies: "카테고리 분류 리스트형"
      - condition: "스탯 수: 대규모(15개+, 파생 스탯 포함)"
        implies: "다중 탭 상세형 또는 시트형"
      - condition: "스탯 직접 분배 가능"
        implies: "포인트 할당 인터랙션 필수"
      - condition: "스탯 조회 전용"
        implies: "읽기 전용 표시"
    variants:
      - name: "포인트 분배형"
        trigger: "레벨업 시 스탯 포인트 직접 분배"
        adds: "증감 버튼, 확인/취소, 미리보기"
        level: "functional"
      - name: "장비 영향 표시형"
        trigger: "장비에 의한 스탯 변동이 존재"
        adds: "기본값/보너스값 구분 표시"
        level: "functional"
      - name: "비교형"
        trigger: "멀티플레이어에서 다른 캐릭터와 비교"
        adds: "병렬 비교 레이아웃"
        level: "structural"

  fixed:
    structure:
      - "캐릭터의 현재 능력치를 수치로 표시한다"
      - "각 능력치의 명칭과 값을 쌍으로 표시한다"
    component:
      - name: "스탯 항목"
        contract: "능력치명과 수치를 수용하고, 기본값과 변동값을 표현"
    style:
      universal:
        - "능력치명과 수치가 쌍으로 인지 가능하다"
      conditional:
        - condition: "스탯 변동(버프/디버프)이 존재할 때"
          requirement: "증가/감소/기본 상태가 시각적으로 구분 가능하다"
        - condition: "포인트 분배가 가능할 때"
          requirement: "분배 가능/불가 상태가 구분 가능하다"

  reverse_influence:
    style_compatible: true
    component_compatible: false

  default_attention: "focused"
  attention_conditions: []

  interference:
    emits:
      - type: "data_sync"
        target: "HUD"
        trigger: "스탯 변동"
        effect: "HUD 상태 표시기 갱신"
    receives:
      - type: "data_sync"
        source: "인벤토리"
        trigger: "장비 장착/해제"
        effect: "장비 보너스 스탯 갱신"
    locks:
      - resource: "게임 조작"
        scope: "full"
        condition: "캐릭터 스탯 화면 활성 시"
        release: "스탯 화면 닫기"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

### B3. 스킬 / 어빌리티 트리

```yaml
pattern:
  name: "스킬/어빌리티 트리"
  category: "자원 관리"
  description: "캐릭터의 능력을 해금/강화하는 성장 경로 시스템"

  constraint_mapping:
    primary:
      - condition: "스킬 수: 소규모(~10개), 선형 진행"
        implies: "리스트형 또는 단일 경로형"
      - condition: "스킬 수: 중규모(10~30개), 분기 존재"
        implies: "트리형 (노드+연결선)"
      - condition: "스킬 수: 대규모(30개+), 자유 배치"
        implies: "별자리/그리드형 (Path of Exile식)"
      - condition: "디바이스: 모바일"
        implies: "세로 스크롤 가능, 핀치 줌"
      - condition: "디바이스: PC"
        implies: "패닝+줌, 마우스 오버 상세"
    variants:
      - name: "리스펙 가능형"
        trigger: "스킬 초기화/재분배 가능"
        adds: "초기화 버튼, 비용 표시"
        level: "functional"
      - name: "다중 트리형"
        trigger: "클래스/직업별 별도 트리"
        adds: "트리 전환 탭/선택"
        level: "structural"
      - name: "프리뷰형"
        trigger: "스킬 효과 미리보기 요구"
        adds: "선택 시 효과 프리뷰 영역"
        level: "functional"

  fixed:
    structure:
      - "사용 가능한 스킬 목록과 해금 관계를 표시한다"
      - "해금된 스킬과 미해금 스킬을 구분한다"
      - "스킬을 선택하여 해금/강화할 수 있다"
    component:
      - name: "스킬 노드"
        contract: "스킬 데이터 수용, 해금/미해금/선행조건미충족 상태 표현"
      - name: "연결선"
        contract: "노드 간 선행 관계를 시각적으로 표현"
    style:
      universal:
        - "해금 가능, 해금 완료, 선행조건 미충족 상태가 시각적으로 구분 가능"
        - "노드 간 연결 관계가 인지 가능하다"
      conditional:
        - condition: "스킬 포인트 시스템이 존재할 때"
          requirement: "현재 보유 포인트와 필요 포인트가 인지 가능하다"

  reverse_influence:
    style_compatible: true
    component_compatible: true

  default_attention: "focused"
  attention_conditions: []

  interference:
    emits:
      - type: "data_sync"
        target: "HUD"
        trigger: "스킬 해금/변경"
        effect: "핫바 액션 슬롯 갱신"
    receives: []
    locks:
      - resource: "게임 조작"
        scope: "full"
        condition: "스킬 트리 화면 활성 시"
        release: "스킬 트리 닫기"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

---

## 카테고리 C: 진행 / 서사

### C1. 퀘스트 로그

```yaml
pattern:
  name: "퀘스트 로그"
  category: "진행/서사"
  description: "수락한 퀘스트/미션의 진행 상태를 추적하고 관리하는 시스템"

  constraint_mapping:
    primary:
      - condition: "퀘스트 수: 소규모(~5개 동시)"
        implies: "단일 리스트형"
      - condition: "퀘스트 수: 중/대규모(5개+ 동시)"
        implies: "카테고리 분류(메인/서브/일일) + 리스트형"
      - condition: "디바이스: 모바일"
        implies: "HUD에 현재 추적 퀘스트 1개 요약 + 전체 로그 전환"
      - condition: "디바이스: PC/콘솔"
        implies: "리스트 + 상세 패널 병렬 배치 가능"
    variants:
      - name: "맵 연동형"
        trigger: "퀘스트 목표가 특정 위치에 존재"
        adds: "선택 시 맵에 목표 위치 표시"
        level: "functional"
      - name: "추적 전환형"
        trigger: "다수 퀘스트 중 HUD 추적 대상 선택"
        adds: "추적/해제 토글"
        level: "functional"
      - name: "분기 표시형"
        trigger: "퀘스트 내 선택지/분기"
        adds: "선택 히스토리 표시"
        level: "functional"

  fixed:
    structure:
      - "수락된 퀘스트 목록을 표시한다"
      - "각 퀘스트의 현재 목표/진행도를 확인할 수 있다"
      - "완료/미완료 상태를 구분한다"
    component:
      - name: "퀘스트 항목"
        contract: "퀘스트 데이터(제목, 목표, 진행도) 수용, 진행/완료/실패 상태 표현"
      - name: "목표 리스트"
        contract: "하위 목표를 나열하고, 각 목표의 완료 여부를 표현"
    style:
      universal:
        - "진행 중/완료/실패 상태가 시각적으로 구분 가능하다"
        - "개별 하위 목표의 완료 여부가 인지 가능하다"
      conditional:
        - condition: "메인/서브/일일 등 퀘스트 유형이 존재할 때"
          requirement: "퀘스트 유형 간 시각적 구분이 가능하다"

  reverse_influence:
    style_compatible: true
    component_compatible: false

  default_attention: "focused"
  attention_conditions:
    - condition: "HUD 추적 위젯으로 요약 표시 시"
      attention: "glanceable"

  interference:
    emits:
      - type: "data_sync"
        target: "미니맵/월드맵"
        trigger: "퀘스트 추적 설정"
        effect: "맵에 퀘스트 목표 마커 표시"
      - type: "data_sync"
        target: "HUD"
        trigger: "추적 퀘스트 변경"
        effect: "HUD 퀘스트 추적 위젯 갱신"
    receives: []
    locks:
      - resource: "게임 조작"
        scope: "full"
        condition: "퀘스트 로그 전체 화면 활성 시"
        release: "퀘스트 로그 닫기"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

### C2. 대화 시스템

```yaml
pattern:
  name: "대화 시스템"
  category: "진행/서사"
  description: "NPC 또는 다른 캐릭터와의 대화를 표시하고 선택지를 제공하는 시스템"

  constraint_mapping:
    primary:
      - condition: "대화 유형: 선형 (선택지 없음)"
        implies: "텍스트 박스 순차 표시"
      - condition: "대화 유형: 분기 (선택지 존재)"
        implies: "텍스트 박스 + 선택지 목록"
      - condition: "화면 배치: 하단 고정"
        implies: "전통적 대화 박스 (JRPG/비주얼 노벨)"
      - condition: "화면 배치: 캐릭터 근처"
        implies: "말풍선 형태 (오픈월드/탑뷰)"
      - condition: "연출 수준: 높음 (풀 보이스/연출)"
        implies: "전체 화면 대화 씬, 캐릭터 일러스트"
      - condition: "연출 수준: 낮음"
        implies: "게임플레이 위 오버레이"
    variants:
      - name: "호감도 표시형"
        trigger: "NPC 관계/호감도 시스템"
        adds: "선택지에 호감도 영향 표시 또는 NPC 반응 힌트"
        level: "functional"
      - name: "스킬 체크형"
        trigger: "대화 내 능력치 판정 (CRPG)"
        adds: "선택지에 필요 스탯/성공 확률 표시"
        level: "functional"
      - name: "타이머형"
        trigger: "응답 시간 제한"
        adds: "선택 시간 제한 표시"
        level: "functional"

  fixed:
    structure:
      - "화자의 대사를 텍스트로 표시한다"
      - "화자가 누구인지 식별할 수 있다"
    component:
      - name: "대화 박스"
        contract: "화자 정보와 대사 텍스트를 수용하고 표시"
      - name: "선택지 목록"
        contract: "선택 가능한 응답을 나열하고, 선택/미선택 상태를 표현"
    style:
      universal:
        - "대사 텍스트의 가독성이 보장된다"
        - "화자 식별이 가능하다 (이름, 초상화 등 방식은 개방)"
      conditional:
        - condition: "선택지가 존재할 때"
          requirement: "선택 가능 항목과 현재 포커스가 구분 가능하다"
        - condition: "다중 화자가 존재할 때"
          requirement: "각 화자의 대사가 서로 구분 가능하다"

  reverse_influence:
    style_compatible: true
    component_compatible: true

  default_attention: "focused"
  attention_conditions:
    - condition: "풀 연출 대화 씬"
      attention: "immersive"
    - condition: "말풍선 형태 간단 대화"
      attention: "glanceable"

  interference:
    emits:
      - type: "state_transition"
        target: "상점"
        trigger: "대화 내 상점 열기 선택"
        effect: "상점 패턴 열기"
    receives: []
    locks:
      - resource: "게임 조작"
        scope: "full"
        condition: "대화 활성 시 (focused/immersive)"
        release: "대화 종료"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

### C3. 저널 / 코덱스

```yaml
pattern:
  name: "저널/코덱스"
  category: "진행/서사"
  description: "게임 세계의 배경, 인물, 항목 정보를 수집/열람하는 백과사전형 시스템"

  constraint_mapping:
    primary:
      - condition: "항목 수: 소규모(~20개)"
        implies: "단일 리스트형"
      - condition: "항목 수: 중/대규모(20개+)"
        implies: "카테고리 분류(인물/장소/아이템/이벤트) + 리스트형"
      - condition: "디바이스: 모바일"
        implies: "리스트 → 상세 전환 (전체 화면)"
      - condition: "디바이스: PC/콘솔"
        implies: "리스트 + 상세 병렬 배치"
    variants:
      - name: "점진 해금형"
        trigger: "게임 진행에 따라 항목이 추가됨"
        adds: "새 항목 알림, 미해금 항목 실루엣"
        level: "functional"
      - name: "관계도형"
        trigger: "항목 간 관계가 중요 (인물 관계)"
        adds: "항목 간 링크, 관계도 시각화"
        level: "structural"

  fixed:
    structure:
      - "수집된 정보 항목을 목록으로 표시한다"
      - "항목을 선택하여 상세 내용을 열람할 수 있다"
    component:
      - name: "항목 목록"
        contract: "항목 데이터(제목, 카테고리) 수용, 읽음/안읽음 상태 표현"
      - name: "상세 뷰"
        contract: "항목의 전체 내용(텍스트, 이미지)을 표시"
    style:
      universal:
        - "읽은 항목과 새 항목이 구분 가능하다"
      conditional:
        - condition: "미해금 항목이 존재할 때"
          requirement: "해금 항목과 미해금 항목이 구분 가능하다"

  reverse_influence:
    style_compatible: true
    component_compatible: false

  default_attention: "focused"
  attention_conditions: []

  interference:
    emits: []
    receives:
      - type: "data_sync"
        source: "퀘스트 로그"
        trigger: "퀘스트 진행으로 새 정보 해금"
        effect: "저널 항목 추가"
    locks:
      - resource: "게임 조작"
        scope: "full"
        condition: "저널 화면 활성 시"
        release: "저널 닫기"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

---

## 카테고리 D: 거래 / 생산

### D1. 상점

```yaml
pattern:
  name: "상점"
  category: "거래/생산"
  description: "아이템의 구매/판매를 수행하는 거래 시스템"

  constraint_mapping:
    primary:
      - condition: "상품 수: 소규모(~10개)"
        implies: "단일 리스트형"
      - condition: "상품 수: 중/대규모(10개+)"
        implies: "카테고리 탭 + 리스트/그리드형"
      - condition: "거래 방향: 구매만"
        implies: "상품 목록 + 구매 확인"
      - condition: "거래 방향: 구매 + 판매"
        implies: "구매/판매 탭 전환 또는 병렬 패널"
      - condition: "디바이스: 모바일"
        implies: "전체 화면 전환, 세로 스크롤"
      - condition: "디바이스: PC/콘솔"
        implies: "상품 + 인벤토리 병렬 표시 가능"
    variants:
      - name: "흥정형"
        trigger: "가격 협상 시스템"
        adds: "가격 조정 인터랙션"
        level: "functional"
      - name: "재고 한정형"
        trigger: "상점 재고가 유한"
        adds: "재고 수량 표시, 품절 상태"
        level: "functional"
      - name: "화폐 다중형"
        trigger: "2종 이상의 화폐/재화"
        adds: "다중 화폐 표시, 화폐 선택"
        level: "functional"

  fixed:
    structure:
      - "판매 가능한 상품 목록을 표시한다"
      - "상품을 선택하여 거래(구매/판매)를 수행할 수 있다"
      - "현재 보유 재화를 표시한다"
    component:
      - name: "상품 항목"
        contract: "상품 데이터(이름, 가격, 설명) 수용, 구매가능/불가 상태 표현"
      - name: "거래 확인"
        contract: "거래 내용(상품, 수량, 총 비용) 표시, 확인/취소 액션 노출"
    style:
      universal:
        - "구매 가능/불가(재화 부족) 상태가 시각적으로 구분 가능"
        - "가격 정보가 명확히 인지 가능하다"
      conditional:
        - condition: "할인/세일이 존재할 때"
          requirement: "정가와 할인가가 구분 가능하다"

  reverse_influence:
    style_compatible: true
    component_compatible: false

  default_attention: "focused"
  attention_conditions: []

  interference:
    emits:
      - type: "data_sync"
        target: "인벤토리"
        trigger: "구매/판매"
        effect: "인벤토리 아이템 추가/제거"
    receives: []
    locks:
      - resource: "게임 조작"
        scope: "full"
        condition: "상점 화면 활성 시"
        release: "상점 닫기"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

### D2. 제작 / 조합

```yaml
pattern:
  name: "제작/조합"
  category: "거래/생산"
  description: "재료를 조합하여 새로운 아이템을 생성하는 시스템"

  constraint_mapping:
    primary:
      - condition: "레시피 방식: 고정 레시피"
        implies: "레시피 목록 + 재료 확인 + 제작 실행"
      - condition: "레시피 방식: 자유 조합 (실험)"
        implies: "재료 슬롯 + 결과 미리보기/발견"
      - condition: "레시피 수: 소규모(~15개)"
        implies: "단일 리스트형"
      - condition: "레시피 수: 대규모(15개+)"
        implies: "카테고리 분류 + 검색/필터"
    variants:
      - name: "대량 제작형"
        trigger: "같은 아이템 다수 제작 필요"
        adds: "수량 선택, 전체 재료 비용 표시"
        level: "functional"
      - name: "성공률형"
        trigger: "제작 성공/실패 확률 존재"
        adds: "성공률 표시, 강화 단계 표시"
        level: "functional"
      - name: "해금형"
        trigger: "레시피 점진 발견/해금"
        adds: "해금/미해금 구분, 해금 조건 표시"
        level: "functional"

  fixed:
    structure:
      - "제작 가능한 항목(또는 재료 투입 슬롯)을 표시한다"
      - "필요 재료와 현재 보유량을 확인할 수 있다"
      - "제작을 실행할 수 있다"
    component:
      - name: "레시피/조합 슬롯"
        contract: "재료 데이터(필요량/보유량) 수용, 충족/미충족 상태 표현"
      - name: "결과 미리보기"
        contract: "제작 결과물 정보를 표시"
    style:
      universal:
        - "재료 충족/미충족이 시각적으로 구분 가능"
        - "제작 실행 가능/불가 상태가 인지 가능"
      conditional:
        - condition: "성공률 시스템이 존재할 때"
          requirement: "성공률 수치가 명확히 인지 가능하다"

  reverse_influence:
    style_compatible: true
    component_compatible: true

  default_attention: "focused"
  attention_conditions: []

  interference:
    emits:
      - type: "data_sync"
        target: "인벤토리"
        trigger: "제작 완료"
        effect: "인벤토리에 아이템 추가, 재료 차감"
    receives:
      - type: "data_sync"
        source: "인벤토리"
        trigger: "재료 아이템 변동"
        effect: "재료 보유량 갱신"
    locks:
      - resource: "게임 조작"
        scope: "full"
        condition: "제작 화면 활성 시"
        release: "제작 화면 닫기"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

---

## 카테고리 E: 소셜 / 경쟁

### E1. 스코어보드 / 리더보드

```yaml
pattern:
  name: "스코어보드/리더보드"
  category: "소셜/경쟁"
  description: "플레이어 간 성적/순위를 비교하는 랭킹 시스템"

  constraint_mapping:
    primary:
      - condition: "표시 범위: 매치 내 (라운드 결과)"
        implies: "전체 화면 테이블, 매치 종료 시 표시"
      - condition: "표시 범위: 글로벌 (시즌/전체)"
        implies: "스크롤 가능 랭킹 리스트 + 내 순위 하이라이트"
      - condition: "비교 축: 단일(점수만)"
        implies: "단일 열 랭킹"
      - condition: "비교 축: 다중(킬/데스/어시스트 등)"
        implies: "다중 열 테이블"
    variants:
      - name: "팀 구분형"
        trigger: "팀 기반 게임"
        adds: "팀별 그룹핑, 팀 총점"
        level: "structural"
      - name: "시즌형"
        trigger: "시즌/리그 시스템"
        adds: "시즌 필터, 티어/등급 표시"
        level: "functional"

  fixed:
    structure:
      - "플레이어 목록을 순위 기준으로 정렬하여 표시한다"
      - "각 플레이어의 성적 수치를 표시한다"
    component:
      - name: "랭킹 행"
        contract: "순위, 플레이어 정보, 성적 수치를 수용하여 표시"
    style:
      universal:
        - "자신의 위치가 다른 플레이어와 구분 가능하다"
        - "순위 순서가 명확히 인지 가능하다"
      conditional:
        - condition: "팀 시스템이 존재할 때"
          requirement: "소속 팀이 시각적으로 구분 가능하다"

  reverse_influence:
    style_compatible: true
    component_compatible: false

  default_attention: "focused"
  attention_conditions:
    - condition: "TAB 키 누르는 동안만 표시 (인게임)"
      attention: "glanceable"

  interference:
    emits: []
    receives: []
    locks: []

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

### E2. 채팅

```yaml
pattern:
  name: "채팅"
  category: "소셜/경쟁"
  description: "플레이어 간 실시간 텍스트 커뮤니케이션 시스템"

  constraint_mapping:
    primary:
      - condition: "채팅 채널: 단일"
        implies: "단일 메시지 스트림"
      - condition: "채팅 채널: 다중 (전체/파티/귓말 등)"
        implies: "채널 탭 전환 또는 색상 구분 통합 스트림"
      - condition: "디바이스: 모바일"
        implies: "전체 화면 전환 또는 최소 오버레이"
      - condition: "디바이스: PC"
        implies: "게임 화면 코너 상시 표시, 입력 토글"
    variants:
      - name: "이모지/스티커형"
        trigger: "비텍스트 표현 수단 필요"
        adds: "이모지/스티커 선택 패널"
        level: "functional"
      - name: "음성 채팅 연동형"
        trigger: "보이스 채팅 시스템"
        adds: "음성 상태 표시, 음소거 제어"
        level: "functional"

  fixed:
    structure:
      - "메시지를 시간순으로 표시한다"
      - "메시지를 입력하여 전송할 수 있다"
      - "메시지 발신자를 식별할 수 있다"
    component:
      - name: "메시지 버블"
        contract: "발신자, 메시지 내용, 타임스탬프를 수용하여 표시"
      - name: "입력 필드"
        contract: "텍스트 입력 수용, 전송 액션 노출"
    style:
      universal:
        - "자신의 메시지와 타인의 메시지가 구분 가능하다"
        - "메시지 텍스트의 가독성이 보장된다"
      conditional:
        - condition: "다중 채널이 존재할 때"
          requirement: "채널별 메시지가 구분 가능하다"

  reverse_influence:
    style_compatible: true
    component_compatible: false

  default_attention: "glanceable"
  attention_conditions:
    - condition: "채팅 입력 모드 활성 시"
      attention: "focused"

  interference:
    emits: []
    receives: []
    locks:
      - resource: "키보드 입력"
        scope: "partial"
        condition: "채팅 입력 모드 활성 시"
        release: "Enter 또는 Esc"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

---

## 카테고리 F: 시스템

### F1. 메뉴 / 설정

```yaml
pattern:
  name: "메뉴/설정"
  category: "시스템"
  description: "게임 시작, 옵션 조정, 저장/불러오기 등 시스템 수준 조작을 위한 인터페이스"

  constraint_mapping:
    primary:
      - condition: "용도: 메인 메뉴 (타이틀)"
        implies: "전체 화면, 선형 메뉴 항목 (새 게임/계속/설정/종료)"
      - condition: "용도: 인게임 일시정지 메뉴"
        implies: "오버레이, 게임 일시정지, 빠른 접근"
      - condition: "용도: 설정 화면"
        implies: "카테고리(그래픽/오디오/조작/접근성) + 설정 항목 리스트"
      - condition: "디바이스: 모바일"
        implies: "전체 화면 전환, 세로 스크롤"
      - condition: "디바이스: PC/콘솔"
        implies: "카테고리 탭 + 옵션 리스트"
    variants:
      - name: "프로필 표시형"
        trigger: "플레이어 프로필/통계 표시"
        adds: "플레이 시간, 업적 요약"
        level: "functional"
      - name: "접근성 강화형"
        trigger: "접근성 옵션 필수"
        adds: "글자 크기, 색맹 모드, 자막 옵션 카테고리"
        level: "functional"

  fixed:
    structure:
      - "메뉴 항목을 목록으로 표시한다"
      - "항목을 선택하여 해당 기능을 실행하거나 하위 메뉴로 이동한다"
    component:
      - name: "메뉴 항목"
        contract: "항목명 표시, 선택/포커스 상태 표현"
      - name: "설정 컨트롤"
        contract: "설정값 수용, 현재값 표시, 값 변경 인터랙션 제공"
    style:
      universal:
        - "현재 포커스/선택 항목이 구분 가능하다"
        - "설정 변경 전/후 상태가 인지 가능하다"
      conditional: []

  reverse_influence:
    style_compatible: true
    component_compatible: false

  default_attention: "focused"
  attention_conditions:
    - condition: "메인 메뉴 (타이틀)"
      attention: "immersive"

  interference:
    emits: []
    receives: []
    locks:
      - resource: "게임 조작"
        scope: "full"
        condition: "메뉴 활성 시"
        release: "메뉴 닫기"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

---

## 카테고리 G: 수집 / 강화

### G1. 가차 / 소환 시스템

```yaml
pattern:
  name: "가차/소환"
  category: "수집/강화"
  description: "랜덤 결과로 캐릭터/아이템을 획득하는 뽑기 시스템. 확률 표시, 천장 시스템, 결과 연출을 포함"

  constraint_mapping:
    primary:
      - condition: "디바이스: 모바일 → 터치 기반 연출"
        implies: "전체 화면 연출, 터치/탭으로 결과 확인"
      - condition: "디바이스: PC → 클릭 기반"
        implies: "전체 화면 또는 오버레이 연출"
      - condition: "뽑기 유형: 단일 뽑기"
        implies: "1회 연출 + 결과 표시"
      - condition: "뽑기 유형: 다중 뽑기 (10연차 등)"
        implies: "연속 연출 또는 일괄 결과 표시"
    variants:
      - name: "천장 표시형"
        trigger: "확정 획득까지 남은 횟수 시스템"
        adds: "천장 카운터, 확정 게이지"
        level: "functional"
      - name: "배너 전환형"
        trigger: "기간 한정 픽업 배너 (원신, FGO 등)"
        adds: "배너 선택 탭, 픽업 캐릭터 표시, 잔여 기간"
        level: "structural"
      - name: "스킵형"
        trigger: "연출 스킵 요구 (반복 플레이어)"
        adds: "연출 스킵 버튼, 즉시 결과 표시"
        level: "functional"

  fixed:
    structure:
      - "뽑기를 실행할 수 있다"
      - "결과(획득 아이템/캐릭터)를 표시한다"
      - "뽑기에 필요한 재화와 현재 보유량을 표시한다"
    component:
      - name: "뽑기 버튼"
        contract: "뽑기 유형(단일/다중)과 소모 재화를 표시하고, 실행 가능/불가 상태를 표현"
      - name: "결과 카드"
        contract: "획득한 아이템/캐릭터의 정보와 등급을 표시"
    style:
      universal:
        - "등급별 결과가 시각적으로 구분 가능하다 (최고 등급 강조)"
        - "뽑기 실행 가능/불가가 인지 가능하다"
      conditional:
        - condition: "확률 표시가 법적으로 요구될 때"
          requirement: "개별 확률 수치가 접근 가능하다"
        - condition: "천장 시스템이 존재할 때"
          requirement: "천장까지 남은 횟수가 인지 가능하다"

  reverse_influence:
    style_compatible: true
    component_compatible: true

  default_attention: "immersive"
  attention_conditions:
    - condition: "결과 확인 후 목록 보기"
      attention: "focused"

  interference:
    emits:
      - type: "data_sync"
        target: "인벤토리"
        trigger: "뽑기 완료"
        effect: "획득 아이템/캐릭터 추가"
    receives: []
    locks:
      - resource: "게임 조작"
        scope: "full"
        condition: "뽑기 연출 중"
        release: "결과 확인 완료"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

### G2. 강화 / 인챈트

```yaml
pattern:
  name: "강화/인챈트"
  category: "수집/강화"
  description: "기존 아이템/장비의 성능을 확률적 또는 확정적으로 업그레이드하는 시스템"

  constraint_mapping:
    primary:
      - condition: "강화 방식: 확률 기반 (리니지W, 메이플 등)"
        implies: "성공/실패 결과 + 확률 표시 + 파괴/하락 경고"
      - condition: "강화 방식: 확정 기반 (재료 소모로 확정 강화)"
        implies: "재료 확인 + 결과 미리보기 + 실행"
      - condition: "강화 단계: 단순 (1~3단계)"
        implies: "단일 화면 강화 슬롯"
      - condition: "강화 단계: 복잡 (10단계+, 돌파 등)"
        implies: "단계 표시 + 재료 분기 + 돌파 조건"
    variants:
      - name: "보호 아이템형"
        trigger: "강화 실패 방지/완화 아이템 존재"
        adds: "보호 아이템 슬롯, 적용 효과 미리보기"
        level: "functional"
      - name: "일괄 강화형"
        trigger: "여러 아이템 연속 강화"
        adds: "대상 선택 + 일괄 실행 + 결과 요약"
        level: "structural"
      - name: "속성 선택형"
        trigger: "강화 시 속성/옵션 선택 (원신 성유물 등)"
        adds: "속성 목록 + 선택 + 결과 비교"
        level: "functional"

  fixed:
    structure:
      - "강화 대상 아이템을 선택/배치한다"
      - "강화에 필요한 재료/비용을 표시한다"
      - "강화를 실행할 수 있다"
      - "강화 결과(성공/실패/변화량)를 표시한다"
    component:
      - name: "강화 슬롯"
        contract: "대상 아이템 데이터 수용, 현재 강화 단계 표시"
      - name: "결과 표시"
        contract: "강화 전후 스탯 비교, 성공/실패 상태 표현"
    style:
      universal:
        - "강화 성공과 실패가 시각적으로 명확히 구분된다"
        - "강화 전후 스탯 변화가 인지 가능하다"
      conditional:
        - condition: "확률 기반 강화일 때"
          requirement: "성공 확률이 명확히 표시된다"
        - condition: "파괴/하락 위험이 존재할 때"
          requirement: "위험 경고가 시각적으로 강조된다"

  reverse_influence:
    style_compatible: true
    component_compatible: false

  default_attention: "focused"
  attention_conditions:
    - condition: "강화 연출 재생 시"
      attention: "immersive"

  interference:
    emits:
      - type: "data_sync"
        target: "인벤토리"
        trigger: "강화 완료"
        effect: "아이템 스탯 갱신, 재료 차감"
      - type: "data_sync"
        target: "캐릭터 스탯"
        trigger: "장비 강화 완료"
        effect: "캐릭터 전투력 갱신"
    receives:
      - type: "data_sync"
        source: "인벤토리"
        trigger: "재료 아이템 변동"
        effect: "강화 재료 보유량 갱신"
    locks:
      - resource: "게임 조작"
        scope: "full"
        condition: "강화 화면 활성 시"
        release: "강화 화면 닫기"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

---

## 카테고리 H: 카드 / 전략 배치

### H1. 카드 핸드 / 보드

```yaml
pattern:
  name: "카드 핸드/보드"
  category: "카드/전략 배치"
  description: "손패의 카드를 관리하고 보드에 배치하여 플레이하는 시스템"

  constraint_mapping:
    primary:
      - condition: "디바이스: 모바일 → 손패 하단 부채형"
        implies: "하단 부채형 손패, 드래그로 보드에 배치"
      - condition: "디바이스: PC → 손패 하단 나열"
        implies: "하단 나열 손패, 드래그 또는 클릭으로 배치"
      - condition: "보드 유형: 그리드 기반 (하스스톤)"
        implies: "아군/적군 영역 분리, 카드 배치 슬롯"
      - condition: "보드 유형: 레인 기반 (LoR, 아티팩트)"
        implies: "복수 레인에 카드 배치"
      - condition: "보드 유형: 맵 기반 (Slay the Spire)"
        implies: "카드 사용 → 대상 선택"
    variants:
      - name: "마나/코스트 표시형"
        trigger: "카드 사용 비용 시스템"
        adds: "현재 마나/코스트 표시, 사용 가능/불가 구분"
        level: "functional"
      - name: "덱 빌딩형"
        trigger: "카드 수집/덱 구성 (로그라이크 덱빌더)"
        adds: "카드 선택/교체, 덱 미리보기"
        level: "structural"
      - name: "핸드 사이즈 제한형"
        trigger: "손패 상한 존재"
        adds: "현재/최대 손패 수 표시, 버리기 인터랙션"
        level: "functional"

  fixed:
    structure:
      - "현재 손패의 카드를 표시한다"
      - "카드를 선택하여 사용/배치할 수 있다"
      - "보드/필드의 현재 상태를 표시한다"
    component:
      - name: "카드"
        contract: "카드 데이터(이름, 비용, 효과, 이미지) 수용, 사용가능/불가 상태 표현"
      - name: "보드 슬롯"
        contract: "배치된 카드/유닛을 표시, 빈/점유 상태 표현"
    style:
      universal:
        - "사용 가능한 카드와 불가한 카드가 시각적으로 구분된다"
        - "카드의 비용/효과 텍스트가 가독성 있게 표시된다"
      conditional:
        - condition: "카드 등급/희귀도가 존재할 때"
          requirement: "등급별 시각 구분이 가능하다"

  reverse_influence:
    style_compatible: true
    component_compatible: true

  default_attention: "focused"
  attention_conditions:
    - condition: "실시간 전투 중 (카드 선택)"
      attention: "glanceable"

  interference:
    emits: []
    receives: []
    locks:
      - resource: "게임 조작"
        scope: "partial"
        condition: "카드 선택/배치 중"
        release: "턴 종료 또는 카드 사용"

  validation:
    rule_1: true
    rule_2: true
    rule_3: true
```

---

## 기존 패턴 변형 추가 부록

> 아래 변형들은 기존 패턴(A1~F1)에 추가되는 것이며, 각 패턴의 `variants` 배열에 병합한다.

### 상점 (D1) 추가 변형

```yaml
# 기존 variants에 추가
  - name: "빌드 트리형"
    trigger: "아이템 조합 경로 존재 (LoL, Dota2)"
    adds: "하위→상위 아이템 트리 시각화, 조합 경로 표시"
    level: "structural"
  - name: "라운드 구매형"
    trigger: "라운드 사이 구매 시간 제한 (발로란트, CS2)"
    adds: "구매 타이머, 라운드 시작 전 전용 화면"
    level: "structural"
  - name: "경매장/마켓형"
    trigger: "플레이어 간 거래 (WoW, FF14, 리니지W)"
    adds: "검색/필터, 가격 정렬, 등록/입찰, 거래 내역"
    level: "structural"
```

### 제작/조합 (D2) 추가 변형

```yaml
# 기존 variants에 추가
  - name: "다중 모드형"
    trigger: "합성 타입 분기 (원신 합성대: 일반/특성/변환)"
    adds: "모드 선택 탭, 모드별 레시피 분리"
    level: "structural"
  - name: "자유 배치 건설형"
    trigger: "3D 공간에 구조물 배치 (마크, Valheim)"
    adds: "3D 프리뷰, 배치 가능/불가 피드백, 회전/그리드 스냅"
    level: "structural"
```

### HUD (A1) 추가 변형

```yaml
# 기존 variants에 추가
  - name: "배틀로얄형"
    trigger: "배틀로얄 장르 (PUBG, 포트나이트, Apex)"
    adds: "존 축소 타이머, 생존자 수, 킬로그, 팀원 상태"
    level: "structural"
  - name: "오토전투형"
    trigger: "자동 전투 시스템 (리니지W, 쿠키런)"
    adds: "오토 온/오프 토글, 배속 선택, 자원 모니터링, 전투 로그 요약"
    level: "structural"
  - name: "리듬게임형"
    trigger: "리듬/음악 게임 (프세카, 오스)"
    adds: "노트 레인, 판정 표시(Perfect/Great/Miss), 콤보 카운터, 정확도 게이지"
    level: "structural"
  - name: "레이싱형"
    trigger: "레이싱/스포츠 게임 (카트라이더, FC온라인)"
    adds: "속도계, 랩/순위, 부스트 게이지, 미니 트랙맵"
    level: "structural"
  - name: "HUD 프리셋 전환형"
    trigger: "상황별 HUD 레이아웃 전환 (리니지W: 기본형/파티형/전투형/채팅형)"
    adds: "프리셋 선택/전환, 프리셋별 위젯 구성 차이"
    level: "structural"
```

### 미니맵/월드맵 (A2) 추가 변형

```yaml
# 기존 variants에 추가
  - name: "존 축소형"
    trigger: "배틀로얄 안전지대 (PUBG, 포트나이트)"
    adds: "현재/다음 안전지대 표시, 축소 타이머, 이동 경로 표시"
    level: "functional"
  - name: "트랙형"
    trigger: "레이싱 서킷 진행 표시 (카트라이더)"
    adds: "트랙 전체 형태 + 참가자 위치 + 순위"
    level: "structural"
```

### 알림/피드백 (A4) 추가 변형

```yaml
# 기존 variants에 추가
  - name: "핑형"
    trigger: "맵 위 소통 마커 (LoL, Apex, 발로란트)"
    adds: "핑 유형 선택 휠, 맵/화면 위 핑 표시, 자동 소멸"
    level: "functional"
```

### 인벤토리 (B1) 추가 변형

```yaml
# 기존 variants에 추가
  - name: "루팅 박스형"
    trigger: "전리품 상자 열기 (배틀로얄, 디아블로)"
    adds: "상자 내용 미리보기, 빠른 줍기/전체 줍기"
    level: "structural"
```

### 스코어보드/리더보드 (E1) 추가 변형

```yaml
# 기존 variants에 추가
  - name: "실시간 전투형"
    trigger: "배틀로얄 킬피드/생존자 수 (PUBG, Apex)"
    adds: "실시간 킬 피드, 잔여 생존자/팀 수"
    level: "functional"
```

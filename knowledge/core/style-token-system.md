# Style Layer 토큰 시스템

> 이 문서는 [Text → Game UI 아키텍처 헌법](text-to-game-ui-constitution.md)의 원칙에 따라 작성되었다.
> Style Layer는 Structure/Component Layer와 **완전히 분리**되어 있으며, 규칙 2의 **품질 하한(Quality Floor)**을 보장하면서 나머지는 개방한다.

---

## 1. 설계 원칙

### 1.1 분리 원칙

Style Layer는 Structure와 Component의 **어떤 선택에도 독립적으로 적용 가능**해야 한다. 같은 "단일 화면 그리드형 인벤토리"에 "픽셀아트 레트로" 스타일이든 "미니멀 플랫" 스타일이든 적용할 수 있어야 한다.

### 1.2 토큰 기반

구체적 CSS 값이나 엔진별 수치가 아닌, **의미적 토큰(semantic token)**으로 정의한다. 토큰은 최종 구현에서 엔진/플랫폼별 구체 값으로 변환된다.

### 1.3 프리셋 + 오버라이드

전체 토큰을 하나하나 지정하는 것이 아니라, **프리셋으로 기본값을 일괄 설정**하고 필요한 토큰만 개별 오버라이드한다. 이것이 일관성(프리셋)과 유연함(오버라이드)의 균형점이다.

---

## 2. 토큰 카테고리

### 2.1 색상 (Color)

```yaml
color:
  # 시맨틱 역할별 토큰
  primary: ""           # 주요 강조색
  secondary: ""         # 보조 강조색
  background: ""        # 기본 배경
  surface: ""           # 카드/패널 배경
  text_primary: ""      # 주요 텍스트
  text_secondary: ""    # 보조 텍스트
  border: ""            # 테두리/구분선

  # 상태 색상
  state_positive: ""    # 긍정 (회복, 성공, 버프)
  state_negative: ""    # 부정 (데미지, 실패, 디버프)
  state_warning: ""     # 경고 (위험, 잔여량 적음)
  state_neutral: ""     # 중립 (정보, 기본)
  state_disabled: ""    # 비활성

  # 인터랙션 색상
  interactive: ""       # 상호작용 가능 요소
  interactive_hover: "" # 호버/포커스 상태
  interactive_active: "" # 눌림/활성 상태
  selected: ""          # 선택됨

  # 등급 색상 (조건부: 등급 시스템 존재 시)
  rarity:
    common: ""
    uncommon: ""
    rare: ""
    epic: ""
    legendary: ""
```

### 2.2 타이포그래피 (Typography)

```yaml
typography:
  # 폰트 패밀리
  font_primary: ""       # 본문용
  font_heading: ""       # 제목용
  font_mono: ""          # 숫자/코드용 (고정폭)

  # 크기 스케일 (상대적 단계)
  size_xs: ""            # 캡션, 보조 정보
  size_sm: ""            # 본문 작은 글씨
  size_md: ""            # 본문 기본
  size_lg: ""            # 소제목
  size_xl: ""            # 제목
  size_xxl: ""           # 대형 제목, 데미지 넘버 등

  # 굵기
  weight_normal: ""
  weight_bold: ""

  # 행간
  line_height_tight: ""  # 컴팩트 리스트
  line_height_normal: "" # 본문
  line_height_loose: ""  # 대화 텍스트
```

### 2.3 공간 (Spacing)

```yaml
spacing:
  # 공간 스케일 (상대적 단계)
  unit: ""               # 기본 단위 (모든 공간의 배수)
  xs: ""                 # 최소 간격
  sm: ""                 # 작은 간격
  md: ""                 # 기본 간격
  lg: ""                 # 넓은 간격
  xl: ""                 # 최대 간격

  # 컴포넌트 내부 여백
  padding_compact: ""    # 조밀한 요소 (슬롯, 배지)
  padding_normal: ""     # 일반 요소 (리스트 항목, 버튼)
  padding_spacious: ""   # 여유있는 요소 (패널, 대화 박스)
```

### 2.4 형태 (Shape)

```yaml
shape:
  # 모서리 둥글기
  radius_none: ""        # 직각
  radius_sm: ""          # 약간 둥글게
  radius_md: ""          # 보통 둥글게
  radius_lg: ""          # 많이 둥글게
  radius_full: ""        # 완전 원형

  # 테두리
  border_width_thin: ""
  border_width_normal: ""
  border_width_thick: ""

  # 그림자/깊이
  elevation_none: ""     # 평면
  elevation_low: ""      # 약한 깊이감
  elevation_mid: ""      # 중간 깊이감
  elevation_high: ""     # 강한 깊이감 (모달, 팝업)
```

### 2.5 모션 (Motion)

```yaml
motion:
  # 지속 시간
  duration_instant: ""   # 즉시 (상태 전환)
  duration_fast: ""      # 빠른 (호버, 토글)
  duration_normal: ""    # 보통 (패널 열기)
  duration_slow: ""      # 느린 (화면 전환)

  # 이징 함수
  easing_default: ""     # 기본 감속
  easing_enter: ""       # 등장 애니메이션
  easing_exit: ""        # 퇴장 애니메이션
  easing_bounce: ""      # 바운스 (강조)

  # 모션 강도
  intensity: "enum[none, subtle, moderate, expressive]"
```

### 2.6 밀도 (Density)

```yaml
density:
  level: "enum[compact, comfortable, spacious]"
  # compact: 정보 밀도 최대 (PC MMO, 전략)
  # comfortable: 균형 (대부분의 게임)
  # spacious: 여유 (모바일, 캐주얼)
```

### 2.7 아이코노그래피 (Iconography)

```yaml
iconography:
  style: "enum[pixel, line, filled, glyph, realistic]"
  size_sm: ""
  size_md: ""
  size_lg: ""
  stroke_width: ""       # line 스타일에서만 적용
```

---

## 3. 프리셋 시스템

### 3.1 프리셋 정의

프리셋은 **모든 토큰에 대한 기본값 세트**이다. 프리셋을 선택하면 전체 토큰이 일괄 설정된다.

```yaml
preset:
  name: ""
  description: ""
  tokens:
    color: { ... }
    typography: { ... }
    spacing: { ... }
    shape: { ... }
    motion: { ... }
    density: { ... }
    iconography: { ... }
```

### 3.2 Source of Truth

이 문서의 프리셋 목록은 **프리셋의 의도와 특성**을 정의한다 (name, description, key_traits, density, iconography_style). 프리셋의 **구체적 토큰 값** (색상 hex, 폰트명, 수치)은 구현 파일(프로토타입 .jsx 등)에서 정의되며, 이 문서의 프리셋 정의와 일치해야 한다.

새로운 프리셋을 추가하거나 기존 프리셋을 수정할 때:
1. 이 문서에서 의도/특성을 먼저 정의한다
2. 구현 파일에서 구체 토큰 값을 정의한다
3. 구현의 토큰 값이 이 문서의 key_traits와 일치하는지 검증한다

### 3.3 기본 프리셋 목록

```yaml
presets:
  - name: "fantasy-rich"
    description: "화려한 판타지 RPG. 장식적 테두리, 풍부한 색상, 골드/보석 톤"
    density: "comfortable"
    iconography_style: "filled"
    key_traits: "장식적 프레임, 그라데이션, 따뜻한 톤"

  - name: "sci-fi-clean"
    description: "미래적 SF. 차가운 색조, 기하학적 형태, 글로우 효과"
    density: "comfortable"
    iconography_style: "line"
    key_traits: "네온 액센트, 반투명 패널, 직선적"

  - name: "pixel-retro"
    description: "픽셀아트 레트로. 낮은 해상도 에뮬레이션, 제한된 팔레트"
    density: "compact"
    iconography_style: "pixel"
    key_traits: "직각 모서리, 비트맵 폰트, 제한 색상"

  - name: "minimal-flat"
    description: "극도로 절제된 미니멀. 단색, 넓은 여백, 타이포 중심"
    density: "spacious"
    iconography_style: "line"
    key_traits: "단색, 그림자 없음, 넓은 여백"

  - name: "hand-drawn"
    description: "수작업 스케치 느낌. 불규칙한 선, 수채화 텍스처"
    density: "comfortable"
    iconography_style: "glyph"
    key_traits: "불규칙 테두리, 텍스처 배경, 유기적 형태"

  - name: "dark-tactical"
    description: "밀리터리/택티컬. 어두운 톤, 정보 밀도 높음, HUD 중심"
    density: "compact"
    iconography_style: "filled"
    key_traits: "다크 배경, 고대비 텍스트, 각진 형태"

  - name: "cute-casual"
    description: "밝고 친근한 캐주얼. 둥근 형태, 파스텔, 큰 터치 타겟"
    density: "spacious"
    iconography_style: "filled"
    key_traits: "파스텔 톤, 큰 둥근 모서리, 바운스 모션"

  - name: "realistic-grounded"
    description: "현실적/사실적. 다이제틱 UI 경향, 채도 낮은 색상"
    density: "comfortable"
    iconography_style: "realistic"
    key_traits: "낮은 채도, 미세한 질감, 다이제틱 요소"

  - name: "neon-pop"
    description: "네온+팝 스타일. 고채도 색상, 글로우 효과, 에너제틱한 모션. 리듬게임, 파티게임에 적합"
    density: "comfortable"
    iconography_style: "filled"
    key_traits: "고채도 네온, 강한 글로우, 다이나믹 모션, 다크 배경 위 비비드 컬러"
```

### 3.3 오버라이드 규칙

```yaml
style:
  preset: "fantasy-rich"
  overrides:
    color:
      primary: "#8B0000"           # 다크 레드로 변경
      rarity:
        legendary: "#FF4500"       # 전설 등급 색상 커스텀
    shape:
      radius_md: "0"              # 둥글기 제거 (각진 판타지)
    motion:
      intensity: "expressive"     # 모션 강화
```

오버라이드 규칙:
- 프리셋의 **어떤 토큰이든** 개별 오버라이드 가능
- 오버라이드되지 않은 토큰은 프리셋 기본값 유지
- 오버라이드는 **해당 토큰만** 영향 (다른 토큰의 자동 연쇄 변경 없음)

---

## 4. 품질 하한 (Quality Floor) 보장

규칙 2의 Style 고정은 **품질 하한**이다. 프리셋이나 오버라이드가 어떻든, 다음이 보장되어야 한다.

### 4.1 검증 규칙

```yaml
quality_floor:
  contrast:
    - "text_primary와 background 간 대비율 ≥ 4.5:1"
    - "text_primary와 surface 간 대비율 ≥ 4.5:1"
    - "interactive 요소와 배경 간 대비율 ≥ 3:1"

  state_distinction:
    - "state_positive, state_negative, state_warning은 서로 다른 색조(hue)"
    - "selected와 interactive는 시각적으로 구분 가능"
    - "state_disabled는 다른 상태와 명도/채도 차이 ≥ 30%"

  readability:
    - "size_md 이상의 텍스트는 본문 가독성 보장"
    - "size_xs 텍스트도 최소 가독 크기 이상"

  touch_target:
    - "모바일: 인터랙티브 요소 최소 터치 영역 44x44 논리 픽셀"
    - "PC: 클릭 영역 최소 24x24 논리 픽셀"
```

### 4.2 품질 하한과 프리셋의 관계

모든 프리셋은 품질 하한을 충족해야 한다. 오버라이드가 품질 하한을 위반하는 경우:

1. 시스템이 경고를 생성한다
2. 사용자가 명시적으로 승인하지 않으면 오버라이드가 거부된다
3. 품질 하한은 규칙 2의 고정이므로, 규칙 3(역방향 영향)으로도 삭제할 수 없다

---

## 5. 규칙 1과의 관계: 3차 제약 수용

규칙 1의 3차 제약(속성 조정자)이 Style Layer에 전달된다. 이 전달은 다음 방식으로 작동한다.

```
3차 제약 "시각 스타일: 픽셀아트"  →  preset: "pixel-retro" 선택
3차 제약 "테마: 어두운"           →  overrides: { color: { background: dark } }
3차 제약 "밀도: 조밀"             →  overrides: { density: { level: "compact" } }
```

3차 제약은 프리셋 선택 또는 특정 토큰 오버라이드로 변환된다. 변환 결과가 품질 하한을 위반하면 4.2의 절차를 따른다.

---

## 6. 규칙 3과의 관계: Style 앵커

`identity_anchor: "style"`이 선언된 경우, Style Layer의 원칙이 Structure 후보군을 필터링한다.

Style 앵커의 영향은 토큰 값이 아닌 **프리셋의 key_traits 또는 density**에서 발생한다.

```
Style 앵커 "극단적 미니멀"
  → key_traits 에서 "넓은 여백, 최소 요소" 추출
  → Structure 후보군에서 정보 밀도가 높은 패턴 제외
  → (규칙 3의 감산만 허용 원칙 준수)
```

---

## 7. 검증 체크리스트

새로운 프리셋을 추가하거나 스타일을 적용할 때:

- [ ] 모든 토큰 카테고리에 기본값이 정의되어 있는가?
- [ ] 품질 하한(대비율, 상태 구분, 가독성, 터치 타겟)을 충족하는가?
- [ ] 3차 제약에서 전달된 요구사항이 반영되어 있는가?
- [ ] Style 앵커가 있는 경우, 앵커의 영향이 Structure에 정확히 전파되었는가?
- [ ] 오버라이드가 프리셋의 의도를 크게 훼손하지 않는가? (훼손 시 별도 프리셋 생성 검토)

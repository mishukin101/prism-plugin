---
name: generate
description: 텍스트에서 Prism DSL 생성 (Figma 실행 없음). 게임 UI 설명을 받아 Intent → Structure → Component → DSL 변환.
argument-hint: [UI 설명]
allowed-tools: Read, Glob, Grep, Write
---

텍스트 설명에서 Prism DSL을 생성한다. Figma에 직접 실행하지 않으며, 결과를 `.prism` 파일로 저장한다.

**사용자의 입력 언어를 감지하여, 모든 응답·질문·프롬프트를 동일한 언어로 작성한다.**

## 작업 요청

$ARGUMENTS

---

## Phase 1: 컨텍스트 로딩 (최소 맥락으로 추론)

이 Phase에서는 아키텍처 원칙과 디자인 철학만으로 판단한다. 규칙/체크리스트는 읽지 않는다.

### 1-1. 아키텍처 원칙
1. `${CLAUDE_SKILL_DIR}/../../knowledge/core/text-to-game-ui-constitution.md`를 읽는다.
   - 4-Layer 구조 (Intent → Structure → Component → Style)
   - 3 관계 규칙 (제약 전파, 고정/개방 경계, 역방향 영향)
2. `${CLAUDE_SKILL_DIR}/../../knowledge/design/design-philosophy.md`를 읽는다.
   - 5원칙: 감정 맥락, 시각 계층, 공간 리듬, 비주얼 언어 계승, 인터랙션 구조

### 1-2. 프로젝트 정보 추출
사용자 입력에서 다음을 추출한다. 부족하면 질문한다:
- **플랫폼**: 모바일 세로/가로, PC, 태블릿
- **해상도**: 1920×1080, 1280×720 등
- **장르**: RPG, FPS, SaaS 등
- **디자인 톤**: dark-fantasy, minimal 등

---

## Phase 2: Intent 추출

### 2-1. Intent 구조화
`${CLAUDE_SKILL_DIR}/../../knowledge/core/intent-layer-schema.md`에 따라 Intent 객체를 구성한다:
- `target_pattern`: 어떤 UI 패턴인가?
- `context.device`, `context.data_scale`, `context.interaction_frequency`
- `genre`, `features`, `style_hint`

### 2-2. 감정 의도
`${CLAUDE_SKILL_DIR}/../../knowledge/design/ui-pattern-intents.csv`에서 해당 패턴 1행을 찾아:
- coreFantasy, emotionSequence, atmosphereRatio, decisionWeight 확인

### 2-3. 스타일 태그
`${CLAUDE_SKILL_DIR}/../../knowledge/design/game-style-tags.csv`에서 장르/톤에 맞는 태그 3~5개 선택

### 2-4. 제약 분류
- **1차 제약** (구조 결정): device, session_pattern, data_scale → 동일 조합 = 동일 Structure 후보
- **2차 제약** (변형 선택): genre 세부, 기능 차이 → 후보 내 변형 선택
- **3차 제약** (속성 조정): style_hint, theme → Component/Style Layer 조정

---

## Phase 3: Structure 매핑

### 3-1. 패턴 후보 결정
`${CLAUDE_SKILL_DIR}/../../knowledge/core/structure-pattern-registry.md`에서:
1. 1차 제약으로 패턴 후보군 결정
2. 2차 제약으로 구조 변형 선택
3. `fixed.structure`(필수 구조 요소)와 `open`(자유 영역) 식별

### 3-2. 복합 화면 처리 (해당 시)
`${CLAUDE_SKILL_DIR}/../../knowledge/core/composite-screen-rules.md` 참조:
- 화면 모드: Parallel / Switching / Overlay
- 공간 배분, 주의 관리 규칙

### 3-3. 구조 스켈레톤 출력
섹션, 계층, 정보 구조를 트리 형태로 정리한다.

---

## Phase 4: 컴포넌트 선택 (LLM 추론)

Figma MCP 없이 컴포넌트 레지스트리 YAML을 직접 읽어 추론한다.

### 4-1. 컴포넌트 탐색
구조 스켈레톤의 각 역할에 맞는 컴포넌트를 찾는다:
1. `${CLAUDE_SKILL_DIR}/../../knowledge/components/` 하위 카테고리별 YAML 읽기
2. 각 YAML의 `usage` 필드에서 MUST/MUST_NOT/PREFER 규칙을 Intent 조건에 대입

### 4-2. 글로벌 제약 확인
`${CLAUDE_SKILL_DIR}/../../knowledge/components/_globals.yaml` 읽기:
- COLUMN_ALIGNMENT, SPACING_DIFFERENTIATION, SIZE_SYMMETRY 등

### 4-3. DSL 참조 수집
각 선택된 컴포넌트 YAML의 `dsl` / `dslFallback` 필드를 few-shot 예시로 수집

### 4-4. 컴포넌트 타입 시스템 참조 (필요 시)
`${CLAUDE_SKILL_DIR}/../../knowledge/core/component-type-system.md`에서 Atomic/Composite 타입 확인

---

## Phase 5: DSL 생성

### 5-1. 속성 검증
`${CLAUDE_SKILL_DIR}/../../knowledge/dsl/dsl-properties.csv`로 각 노드 타입의 유효 속성 확인

### 5-2. 변수 바인딩
`${CLAUDE_SKILL_DIR}/../../knowledge/dsl/variable-scopes.csv`로 토큰 바인딩 문법 확인:
- `fill:"$variableName"` 형식

### 5-3. 토큰 체계
`${CLAUDE_SKILL_DIR}/../../knowledge/core/style-token-system.md`로 색상/타이포/간격 토큰 카테고리 참조

### 5-4. DSL 작성 규칙
- 루트 프레임을 먼저 생성, 모든 하위 노드는 루트의 자식으로만 생성
- 기존 컴포넌트가 있으면 `ref:`로 인스턴스 사용
- 모든 프레임에 `fill:` 명시 (생략 금지)
- `fill:"transparent"` 사용 (`fill:"#00000000"` 금지)
- `content:` 사용 (`text:` 아님)
- 배치당 최대 25개 커맨드

---

## Phase 6: 검증 + 파일 저장

### 6-1. 구조적 검증
1. MUST 규칙 전부 충족되었는가?
2. MUST_NOT 규칙 위반 없는가?
3. 글로벌 제약 준수:
   - TOUCH_TARGET: 인터랙티브 요소 ≥44px
   - SPACING_DIFFERENTIATION: 섹션 간격 ≥ 1.5× 내부 간격
   - SIZE_SYMMETRY: 동일 역할 요소 동일 크기

### 6-2. 체크리스트 검증
`${CLAUDE_SKILL_DIR}/../../knowledge/design/design-checklist.md` 읽고:
- 콘텐츠 완전성: 요청의 모든 데이터/기능 포함?
- 컴포넌트 사용: 올바른 컴포넌트가 올바른 맥락에서?
- 결과 분기 (crafting/enhancement/gacha): `outcome-display-rules.csv` 준수?

### 6-3. 파일 저장
생성된 DSL을 `${CLAUDE_SKILL_DIR}/../../output/[패턴명]-[timestamp].prism` 파일로 저장한다.

파일 포맷:
```
# Intent
# Pattern: [패턴명]
# Core Fantasy: [핵심 판타지]
# Emotion: [감정 흐름]
# Style: [태그 목록]
# Device: [플랫폼] / Resolution: [해상도]

# Structure
# Root: [루트 프레임] (WxH)
#   [섹션 1]: [역할]
#   [섹션 2]: [역할]

# Components
# | Role | Component | Variant |

# DSL
[실제 Prism DSL 커맨드들]

# Validation
# [OK/WARN] [검증 항목]: [결과]
```

---

## 규칙

- Phase 1에서 규칙/체크리스트 파일을 읽지 않는다 — 추론에 집중한다.
- Phase 6의 검증을 생략하지 않는다.
- 생성된 DSL은 Prism `prism_batch`에 그대로 사용 가능해야 한다.
- 사용자가 Figma 내 컴포넌트 목록을 제공하면 `ref:` 경로에 반영한다. 미제공 시 레지스트리 YAML의 `dsl` 기본값 사용.

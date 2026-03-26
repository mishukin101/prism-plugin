# prism-plugin

텍스트에서 게임 UI Prism DSL을 생성하는 Claude Code 플러그인.

Figma MCP 서버 없이 동작하며, 컴포넌트 레지스트리와 아키텍처 문서를 기반으로 유효한 Prism DSL을 출력한다.

## 사용법

```bash
# 플러그인 로드
claude --plugin-dir /path/to/prism-plugin

# DSL 생성
/prism-plugin:generate 모바일 RPG 인벤토리 화면
```

## 구조

```
prism-plugin/
├── .claude-plugin/plugin.json    # 플러그인 매니페스트
├── skills/generate/SKILL.md      # 메인 스킬
├── knowledge/                    # Prism에서 복사한 지식 파일
│   ├── core/                     # 아키텍처 문서 (constitution, patterns 등)
│   ├── design/                   # 디자인 가이드 (philosophy, intents 등)
│   ├── dsl/                      # DSL 속성 레퍼런스
│   └── components/               # 컴포넌트 레지스트리 (YAML)
└── output/                       # 생성된 .prism 파일
```

## 워크플로우

1. **Intent 추출** — 사용자 입력에서 플랫폼/장르/패턴/감정 의도 파싱
2. **Structure 매핑** — 패턴 레지스트리에서 구조 후보 결정
3. **Component 선택** — YAML 레지스트리에서 LLM 추론으로 컴포넌트 매칭
4. **DSL 생성** — 유효 속성 + 토큰 바인딩으로 Prism DSL 텍스트 생성
5. **검증** — MUST/MUST_NOT 규칙, 글로벌 제약, 체크리스트 검증
6. **파일 저장** — `output/[패턴명]-[timestamp].prism`

## 출력 활용

생성된 `.prism` 파일의 DSL 섹션을 Prism 프로젝트의 `prism_batch`에 그대로 전달하여 Figma에 실행할 수 있다.

## 지식 파일 업데이트

`knowledge/` 디렉터리의 파일은 Prism 프로젝트에서 복사한 것이다. Prism의 컴포넌트 레지스트리나 아키텍처 문서가 변경되면 해당 파일을 다시 복사해야 한다.

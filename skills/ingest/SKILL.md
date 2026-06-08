---
name: ingest
description: LLM Wiki의 raw/ 폴더에 새로 추가된 소스를 찾아서 wiki/로 인제스트하는 스킬. 원본을 읽고, 요약하고, 사용자와 대화한 뒤, 학습 프레임워크에 맞는 위키 페이지를 생성한다. 사용자가 "ingest", "인제스트", "새 소스 처리", "raw에 추가한 거 처리해줘", "위키에 반영해줘" 등을 말하면 이 스킬을 사용한다. raw/ 폴더에 ingested: false인 파일이 있거나, 새 파일이 추가되었을 때도 사용한다.
---

# Ingest 스킬

LLM Wiki의 raw/ 폴더에 있는 소스를 읽고, 사용자와 대화한 뒤, wiki/에 학습 프레임워크에 맞는 페이지를 생성하는 스킬이다.

## 사전 준비

작업 전 반드시 아래 파일들을 읽어서 현재 위키 상태와 규칙을 파악한다:
- `CLAUDE.md` (루트) — 위키 구조, 운영 규칙, **주제 단위 분리 규약**
- `wiki/CLAUDE.md` — 페이지 유형, 작성 규칙
- `wiki/index.md` — 현재 위키에 어떤 topic이 있는지 파악
- `raw/CLAUDE.md` — 소스 폴더 규칙

## Step 0: Topic 인식 (필수, 모든 단계 전)

작업 대상의 topic을 식별하고, 해당 topic의 CLAUDE.md를 추가 로드한다.

### 식별 규칙
- raw 소스가 `raw/notes/<topic>/...` → topic 자동 (예: `raw/notes/ai/` → ai)
- raw 소스가 그 외 경로 → Step 4 사용자 질문에서 topic 분류 묻기
- 기존 페이지 업데이트면 페이지 경로(`wiki/<topic>/<page>.md`)에서 topic 추출

### CLAUDE.md 추가 로드
- topic이 식별되면 `wiki/<topic>/CLAUDE.md` 와 (작업 시) `output/<topic>/CLAUDE.md` 를 읽는다
- 이후 모든 학습 프레임워크·페이지 컨벤션·필수 섹션은 topic CLAUDE.md를 따른다
- 루트 CLAUDE.md와 충돌 시 topic이 우선

### 보고
작업 시작 시 "로드한 CLAUDE.md 체인: 루트 → wiki/ → wiki/<topic>/" 를 한 줄로 사용자에게 보고한다.

## Step 1: 새 소스 찾기

raw/ 하위 폴더에서 아직 인제스트되지 않은 파일을 찾는다.

**방법 1**: frontmatter에 `ingested: "false"`가 있는 파일 (Web Clipper로 수집된 것)
```bash
grep -rl 'ingested: "false"' raw/
```

**방법 2**: 사용자가 특정 파일이나 폴더를 지정한 경우 그것을 사용

**방법 3**: raw/notes/ 의 기존 정리본은 frontmatter가 없을 수 있음. 사용자가 지정한 파일을 사용

새 소스가 여러 개일 경우 목록을 보여주고 사용자에게 어떤 것부터 처리할지 물어본다.

## Step 2: 소스 읽기

해당 파일을 읽는다. **raw/ 폴더의 파일은 절대 수정하지 않는다.**

파일 경로에서 소스 유형과 topic을 판별한다:
- `raw/docs/` → 외부 문서 (공식 문서, 아티클, 블로그) — topic 미지정, Step 4에서 분류
- `raw/media/` → 영상 자료 (유튜브 등) — topic 미지정, Step 4에서 분류
- `raw/notes/<topic>/` → 과거 학습 정리본, topic 자동 식별
- `raw/reviews/` → PR 코드리뷰 → topic = `review` 자동 할당

## Step 3: 소스 요약

읽은 내용을 아래 구조로 요약하여 사용자에게 보여준다:

### 핵심 주장 (Key Claims)
- 이 소스가 말하는 핵심 내용 3~5개

### 언급된 엔티티
- 사람, 도구, 조직, 기술 등 (있는 경우만)

### 다루는 개념 (Concepts)
- 이 소스에서 다루는 주요 개념들
- 기존 wiki/에 이미 관련 페이지가 있는지 확인하고 표시

## Step 4: 사용자에게 질문

### Topic 분류 (topic 미식별 시 필수 첫 질문)

raw/notes/<topic>/ 또는 raw/reviews/ 가 아니면 topic 자동 식별이 안 된다. 사용자에게:

> "이 소스는 어떤 topic으로 분류할까? (현재 topic: ai / 컴퓨터구조 / review / 새 topic 신설)"

답을 받으면 해당 `wiki/<topic>/CLAUDE.md`를 로드하고 그 학습 프레임워크로 페이지 구조 결정.

### 소스 유형별 추가 질문

**raw/docs/ 또는 raw/media/ (외부 소스)**
1. 이 글을 왜 캡처했어?
2. 지금 하고 있는 일과 어떻게 연결돼?
3. 이걸로 뭘 해보고 싶어?

**raw/notes/ (과거 정리본)**
1. 이 노트를 정리했을 때 어떤 맥락이었어?
2. 지금 다시 보니까 부족하다고 느끼는 부분이 있어?

> ⚠️ "백엔드 활용 섹션 넣고 싶어?" 같은 *구체 섹션 질문은 묻지 않는다*. 필요 여부는 해당 topic CLAUDE.md가 결정한다 (예: 컴퓨터구조는 필수, AI는 금지).

사용자 답변을 받은 후 다음 단계로 진행한다.

## Step 5: wiki/<topic>/ 페이지 생성

사용자 답변을 반영하여 `wiki/<topic>/`에 페이지를 생성한다. 그 topic의 CLAUDE.md가 학습 프레임워크·필수 섹션을 정의한다.

### 생성할 페이지 유형

**요약 페이지** (외부 소스인 경우)
- 파일명: `wiki/<topic>/summary_<주제>.md`
- 소스 정보, 핵심 주장, 엔티티, 캡처 동기 포함

**개념 페이지** (소스에서 다루는 주요 개념마다)
- 파일명: `wiki/<topic>/<개념명>.md`
- 이미 있는 개념이면 기존 페이지를 업데이트

### 모든 페이지의 공통 규칙

**YAML frontmatter 필수:**
```yaml
---
tags:
  - <페이지 유형: 개념/요약/비교/종합>
  - <주제 태그>
created: <오늘 날짜>
sources:
  - "<raw/ 소스 경로>"
related:
  - "[[관련 페이지]]"
---
```

**학습 프레임워크 적용:**
- 해당 topic의 `wiki/<topic>/CLAUDE.md` 에 정의된 학습 프레임워크·필수 섹션을 따른다
- 예시:
  - `ai` → 본질 3단 (왜 이 이름 / 기존 문제 / 어떻게 해결). "백엔드 활용" 섹션 **금지**
  - `컴퓨터구조` → 본질 3단 + `## 백엔드 개발에서의 활용` **필수**
  - `review` → 5단 (왜 문제 / 대안 / 적용 기준 / 흔한 반론 / 학습 노트). 본질 3단 적용 X
  - `wiki-meta` (루트 직속) → 학습 프레임워크 적용 X, 자유 형식
- 스킬에 *구체 섹션명을 하드코딩하지 않는다*. 항상 topic CLAUDE.md 참조

**관련 페이지 연결:**
- 같은 topic 내 관련 페이지는 `[[wikilink]]` (Obsidian이 폴더 무시 매칭)
- 아직 없는 페이지도 미리 링크해두면 나중에 생성 시 자동 연결됨

## Step 6: topic index.md, log.md 업데이트

### `wiki/<topic>/index.md`
- 새로 생성한 페이지를 적절한 카테고리에 추가
- 형식: `- [[페이지명]] — 한 줄 설명`
- 카테고리가 없으면 새로 만듦

### `wiki/<topic>/log.md`
- 맨 위에 새 항목 추가 (prepend, 최신이 위)
- 형식:
```markdown
## [YYYY-MM-DD] ingest | <소스 제목>
- 소스: <raw/ 경로>
- 생성: <생성한 wiki/<topic>/ 페이지 목록>
- 업데이트: <수정한 기존 페이지 목록> (있는 경우)
- index 업데이트
```

### 글로벌 wiki/index.md, wiki/log.md
- 단일 페이지 ingest는 글로벌 갱신 X
- **신규 topic 신설 시에만** 글로벌 index.md에 topic 디렉토리 항목 추가 + 글로벌 log.md에 메타 entry prepend

## Step 7: 완료 보고

사용자에게 결과를 보고한다:
- 생성한 페이지 목록 (유형, 파일명, 한 줄 설명)
- 업데이트한 기존 페이지 (있는 경우)
- 다음으로 인제스트할 소스 제안 (있는 경우)

## 주의사항

- raw/ 폴더의 파일은 **절대 수정하지 않는다** (불변 원본)
- 단, 외부 소스의 frontmatter에서 `ingested: "false"`를 `"true"`로 변경하는 것은 예외로 허용
- 한 번에 하나의 소스만 처리한다 (사용자와 대화하며 진행하기 때문)
- wiki/ 페이지 작성 시 기존 페이지와 모순되는 내용이 있으면 명시적으로 알린다

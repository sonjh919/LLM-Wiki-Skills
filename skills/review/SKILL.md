---
name: review
description: GitHub PR 코드리뷰를 LLM Wiki에 인제스트하고, 여러 PR에서 반복되는 원칙을 독립 페이지로 승격하는 스킬. raw/reviews/에 PR을 저장하고, summary_PR_* 요약을 생성한 뒤, N=2~3개 PR에서 반복되는 원칙을 review_* 페이지로 승격한다. 사용자가 "review", "PR 리뷰 ingest", "이 PR 위키에 넣어줘", "리뷰 원칙 승격", "PR 리뷰 정리해줘" 등을 말하거나 GitHub PR URL을 제시하면 이 스킬을 사용한다.
---

# Review 스킬

GitHub PR 코드리뷰에서 판단 기준·트레이드오프 원칙을 추출하여 LLM Wiki에 축적하는 스킬. 일반 `ingest`와 달리 PR은 리뷰어 스타일·라운드 흐름·답변 패턴이라는 고유 구조가 있고, 여러 PR에서 반복되는 신호를 승격하는 단계가 포함된다.

## 사전 준비

작업 전 반드시 아래 파일을 읽어 현재 상태와 규칙을 파악한다:
- `CLAUDE.md` (루트) — 위키 운영 규칙, 특히 **Promote 프로세스**
- `wiki/CLAUDE.md` — **PR 요약 페이지**·**리뷰 페이지** 프레임워크
- `raw/CLAUDE.md` — `raw/reviews/` 규칙, `ingested` 플래그
- `wiki/index.md` — 기존 `summary_PR_*`, `review_*` 목록 파악
- `wiki/log.md` — 최근 PR 인제스트 이력 (누적 PR 수 N 확인)

## Step 1: PR 인입

### 방법 A — 사용자가 PR URL 제공
```bash
scripts/fetch-pr-review.sh <PR-URL>
```
- 스크립트가 PR 본문·리뷰 코멘트·diff(±N줄 맥락)를 `raw/reviews/YYYY-MM-DD_<제목>.md`로 저장
- frontmatter에 `ingested: false` 포함

### 방법 B — 이미 raw/reviews/에 있는 미처리 파일
```bash
grep -rL 'ingested: true' raw/reviews/
```
- 여러 개면 목록을 보여주고 어떤 PR부터 처리할지 묻는다

## Step 2: PR 읽기 및 구조 파악

`raw/reviews/` 파일을 읽고 아래를 식별한다 (**raw/는 절대 수정 금지**, 단 `ingested: false → true`는 예외):

- **PR 개요**: 레포, 번호, 미션·주제, 작성자
- **리뷰어**: 누구인지, 리뷰 스타일 (지시형 vs 질문형, 꼼꼼함 정도)
- **라운드 흐름**: 몇 라운드 진행됐는지, 각 라운드의 전환점·핵심 쟁점
- **diff/코드 맥락**: 어떤 코드가 문제였고 어떻게 수정됐는지
- **내 답변**: 수긍/반론/역질문 비율, 태도 변화

## Step 3: summary_PR_* 페이지 생성

`wiki/summary_PR_<주제>_<단계>.md` 생성. 프레임워크(`wiki/CLAUDE.md` 공식):

```markdown
---
tags:
  - 요약
  - PR리뷰
  - <레포/주제 태그>
created: <오늘>
sources:
  - "raw/reviews/<파일명>"
related:
  - "[[연관 review_ 페이지]]"
---

## PR 개요
- 레포/번호/미션/작성자/리뷰 기간

## 리뷰어 스타일
- 누가, 어떤 접근(지시형/질문형), 톤

## 라운드 흐름
- 라운드별 핵심 쟁점과 전환점

## 학습 포인트 (카테고리별)
- 네이밍 / 상속vs합성 / 추상화 / 테스트 / ... — 각 항목에 리뷰 인용 + 내 해석

## 내 답변 패턴
- 수긍·반론·역질문 비율, 이 PR에서의 태도

## 승격 후보 (review_*)
- [원칙명] — 근거 인용, 다른 PR에서도 보이는지 여부
```

생성 후 원본 raw/reviews/ 파일의 frontmatter `ingested: false → true`로 업데이트.

## Step 4: 승격 판단 (Promote)

`CLAUDE.md`의 **Promote 프로세스**를 적용한다.

### 승격 기준
- **N=2~3개 이상 PR**에서 반복된 원칙 우선
- 한 번에 모두 승격 X, 반복 확인된 것부터 1~2개씩
- 기존 `wiki/summary_PR_*` 페이지들을 교차 검색해 **반복 신호 표**를 만든다:

  | 원칙 | PR1 근거 | PR2 근거 | PR3 근거 | 승격? |
  |------|---------|---------|---------|-------|
  | 네이밍 | ... | ... | ... | ✅ |

### 신호 종류
- **공통 신호** (여러 PR 반복): 최우선 승격 대상
- **고유 신호** (해당 PR에서만 강하게 부각): 강도가 매우 높거나 독립 가치가 있으면 N=1이라도 승격 가능 (예: "추상화의 목적")
- **N=1 약한 신호**: 승격 보류, 다음 PR을 기다림

사용자에게 표를 보여주고 어떤 원칙을 승격할지 확인.

## Step 5: review_* 페이지 생성

승격된 원칙마다 `wiki/review_<원칙명>.md` 생성. 프레임워크(`wiki/CLAUDE.md` 공식):

```markdown
---
tags:
  - 리뷰
  - <원칙 카테고리>
created: <오늘>
sources:
  - "[[summary_PR_로또_1단계]]"
  - "[[summary_PR_블랙잭_1단계]]"
related:
  - "[[관련 review_ 페이지]]"
---

## 이 코드가 왜 문제인가
- 반복 신호 인용 + 구체 예시 (어느 PR에서)

## 대안
- 수정된 형태, 설계 선택

## 적용 기준
- 언제 이 원칙을 적용하고, 언제는 예외인가 (결정 트리·체크리스트 환영)

## 흔한 반론과 답
- 실제 리뷰에서 나온 반론 / 자연스럽게 예상되는 반론 + 답

## 학습 노트
- 내가 이 원칙을 내재화하며 깨달은 것, 실무 적용 힌트
```

원 summary 페이지의 `related:`에 새 review_ 링크를 역참조로 추가.

## Step 6: index.md, log.md 업데이트

### index.md
- `## 요약` 섹션에 `summary_PR_*` 추가
- `## 리뷰 (코드 리뷰에서 추출한 원칙)` 섹션에 `review_*` 추가
- 한 줄 설명은 원칙의 본질을 압축 (예: "기본은 합성. 상속은 타입 계약일 때만")

### log.md
append-only로 기록:
```markdown
## [YYYY-MM-DD] ingest | PR 리뷰 요약 — <주제> <단계>
- 소스: raw/reviews/<파일>
- 생성: wiki/summary_PR_<주제>_<단계>.md
- 관찰: 리뷰어 스타일, N=? 달성, 승격 후보 N건

## [YYYY-MM-DD] ingest | review 승격 — <원칙명> (N PR 공통)
- 소스: summary_PR_* N개 페이지
- 생성: wiki/review_<원칙명>.md
- 근거: 각 PR에서의 구체 인용 요약
```

## Step 7: 완료 보고

사용자에게 보고:
- 생성된 summary_PR_ 페이지 1개 (리뷰어 스타일 · 학습 포인트 개수 · 승격 후보 개수)
- 생성된 review_ 페이지 N개 (각각의 핵심 원칙 + 근거 PR 수)
- 현재 누적 PR 수 N과 다음 승격 후보 우선순위
- 승격 보류된 N=1 신호 목록 (다음 PR에서 재확인 예정)

## 주의사항

- **스킬은 명령이 아니라 체크리스트**: PR마다 리뷰어 스타일·쟁점이 다르므로 기계적 복붙 금지. 단계별 판단을 사용자와 함께 한다
- **한 번에 하나의 PR만** 처리 (summary는 PR당 1개)
- **승격은 신중하게**: 두세 PR에서 나타난 신호만 승격. 한 PR의 특수성을 일반 원칙으로 오인 금지. 단, "추상화의 목적"처럼 해당 PR에서만 보여도 독립 가치가 명확하면 예외 가능
- **원 summary와 review_ 상호 wikilink**: `related:`·본문 양방향 링크 유지
- **반복 신호 표를 기록으로 남긴다**: 새 PR이 들어올 때 빠르게 N 누적 카운트 가능
- raw/reviews/ 파일은 `ingested` 플래그 외 **절대 수정하지 않는다**

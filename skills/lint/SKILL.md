---
name: lint
description: LLM Wiki의 위키 전체를 점검하고 정리하는 스킬. 깨진 링크, 고아 페이지, 모순된 내용, 누락된 연결, 오래된 정보, index.md 불일치 등을 찾아서 보고하고 수정한다. 사용자가 "lint", "점검", "위키 정리", "헬스체크", "깨진 링크 찾아줘", "위키 상태 어때?", "정리 좀 해줘" 등을 말하면 이 스킬을 사용한다.
---

# Lint 스킬

LLM Wiki의 위키 전체를 점검하여 문제를 찾고, 사용자 확인 후 수정하는 도서관 정리 스킬이다.

## 사전 준비

작업 전 반드시 아래 파일들을 읽는다:
- `CLAUDE.md` (루트) — 위키 구조, **주제 단위 분리 규약**
- `wiki/CLAUDE.md` — 페이지 유형, 작성 규칙
- 글로벌 `wiki/index.md` — topic 디렉토리
- 글로벌 `wiki/log.md` — cross-topic 메타 이력

그리고 wiki/ 폴더의 모든 md 파일 목록을 수집한다.

## Step 0: 모든 topic CLAUDE.md 로드 (필수)

각 topic의 검증 룰은 그 topic의 CLAUDE.md가 정의한다. 따라서 모든 topic에 대해:
- `wiki/<topic>/CLAUDE.md` — 필수 섹션 / 금지 섹션 / 페이지 컨벤션
- `wiki/<topic>/index.md` — 그 topic 페이지 목록 (불일치 검출)

현재 topic: `ai`, `컴퓨터구조`, `review`, 그리고 `wiki-meta` (루트 직속, 학습 프레임워크 검증 *제외*).

신규 topic은 글로벌 index.md에서 자동 감지.

## 점검 항목

아래 7가지 항목을 순서대로 점검한다.

### 1. 깨진 링크

wiki/ 전체 (모든 topic 폴더 포함) 의 `[[wikilink]]`를 검사하여 실제 파일이 존재하지 않는 링크를 찾는다.

```bash
# wiki/ 재귀 — 모든 topic 폴더 자동 포함
grep -roh '\[\[[^]]*\]\]' wiki/ | sort -u > /tmp/wikilinks.txt
find wiki -name '*.md' -type f -exec basename {} .md \; | sort -u > /tmp/files.txt
```

Obsidian은 폴더 무시하고 파일명으로 매칭하므로 wikilink 본문은 폴더 prefix 없이 매칭. 깨진 링크는 파일명 기준.

- 대상 페이지가 wiki/ 어디에도 없으면 "깨진 링크"로 보고
- 의도적으로 미래에 만들 페이지인지, 실수인지 사용자에게 확인

### 2. 고아 페이지

어떤 페이지에서도 링크되지 않는 페이지를 찾는다.

- index.md에는 있지만 다른 페이지에서 `[[wikilink]]`로 참조되지 않는 페이지
- 고아 페이지는 연결이 필요한지, 삭제해도 되는지 사용자에게 확인

### 3. index.md 불일치 (3중 대조)

- **글로벌** `wiki/index.md` ↔ 실제 topic 폴더 (topic 디렉토리 항목 누락 검출)
- **각 topic** `wiki/<topic>/index.md` ↔ 그 topic의 실제 파일 목록 (페이지 누락·삭제 검출)
- topic 사이 페이지가 잘못된 topic index에 등록된 경우 검출

### 4. frontmatter 점검

모든 wiki/ 페이지의 YAML frontmatter를 검사한다.

- `tags`, `created`, `sources`, `related` 필드가 있는지
- `related`에 나열된 페이지가 실제로 존재하는지
- `sources`에 나열된 raw/ 파일이 실제로 존재하는지

### 5. 학습 프레임워크 누락 (topic별 검증)

각 페이지의 topic을 식별하고, 해당 topic CLAUDE.md가 정의한 **필수 섹션 / 금지 섹션 / 권장 섹션** 목록을 기준으로 검증한다.

- 페이지 경로 `wiki/<topic>/<page>.md` → topic 식별 → 그 topic CLAUDE.md 룰 적용
- `wiki/<page>.md` (루트 직속, wiki-meta) → **학습 프레임워크 검증 건너뜀**

예시:
- `wiki/ai/Tool.md` → `wiki/ai/CLAUDE.md` 룰: 본질 3단 필수, "## 백엔드 개발에서의 활용" *존재하면 결함*
- `wiki/컴퓨터구조/CPU.md` → `wiki/컴퓨터구조/CLAUDE.md` 룰: 본질 3단 + "## 백엔드 개발에서의 활용" 필수
- `wiki/review/review_*.md` → `wiki/review/CLAUDE.md` 룰: 5단 (왜 문제·대안·적용 기준·흔한 반론·학습 노트). 본질 3단 *존재하면 결함*
- `wiki/하네스 엔지니어링.md` (wiki-meta) → 학습 프레임워크 검증 X

스킬에 *구체 섹션명을 하드코딩하지 않는다*. 항상 topic CLAUDE.md 참조.

### 6. 내용 모순

관련 페이지들 사이에 모순되는 설명이 없는지 확인한다.

- `related`로 연결된 페이지들의 내용을 교차 확인
- 같은 개념을 다르게 설명하는 곳이 있으면 보고

### 7. 보강 제안 (topic별로 분리)

위키의 빈틈을 찾아 topic별로 제안한다:

- 자주 언급되지만 자체 페이지가 없는 개념 (topic 추정 포함)
- 비교 페이지가 있으면 좋을 관련 개념 쌍
- 종합(overview) 페이지가 필요한 상위 주제
- raw/에 있지만 아직 인제스트되지 않은 소스 (topic 추정해서 분류)

## 보고 형식 (topic별 섹션으로 재구조화)

점검이 끝나면 아래 형식으로 보고한다:

```markdown
# 위키 점검 보고

## 요약
- 전체 페이지: N개 (ai N / 컴퓨터구조 N / review N / wiki-meta N)
- 문제 발견: N건
- 보강 제안: N건

## Cross-topic 문제 (글로벌 영향)

### 깨진 링크 (N건)
- [[없는페이지]] ← 참조 위치: wiki/<topic>/<page>.md

### 글로벌 index 불일치 (N건)
- topic 디렉토리 누락 / 추가된 topic 미반영

## Topic별 문제

### ai (N개 페이지)
- 프레임워크 결함: "## 백엔드 개발에서의 활용" 존재 (ai topic 금지): N건
- 본질 3단 누락: N건
- topic index 누락: N건

### 컴퓨터구조 (N개 페이지)
- 프레임워크 누락: "## 백엔드 개발에서의 활용" 섹션 부재 (필수): N건
- 본질 3단 누락: N건

### review (N개 페이지)
- 5단 누락 ("흔한 반론과 답" 등): N건
- 본질 3단 잘못 적용 (review는 5단): N건

### wiki-meta (N개 페이지)
- 프레임워크 검증 건너뜀
- 구조 점검만 (frontmatter / 깨진 링크)

## 보강 제안 (topic별)
- ai: "Token" 페이지 신설 (3개 페이지에서 언급)
- 컴퓨터구조: "인터럽트" — 3개 페이지 언급, 자체 페이지 없음
- review: summary_PR_* N=3에서 반복되는 원칙 → review_* 승격 후보
```

## 수정 프로세스

보고 후 사용자에게 확인을 받고 수정한다.

1. 보고서를 보여준다
2. 사용자에게 "어떤 것부터 수정할까요?" 물어본다
3. 사용자가 선택한 항목을 수정한다
4. 수정 후 log.md에 기록한다

글로벌 `wiki/log.md`에 cross-topic 메타로 기록 (단일 topic 수정은 해당 `wiki/<topic>/log.md`에):
```markdown
## [YYYY-MM-DD] lint | 위키 점검
- 점검 결과: topic별 페이지 수 (ai N / 컴퓨터구조 N / review N), 문제 N건
- 수정: <수정한 내용 목록 + topic>
- index 업데이트
```

## 주의사항

- 수정은 반드시 사용자 확인 후 진행한다 (자동 수정하지 않음)
- 내용 모순 발견 시 어느 쪽이 맞는지 판단하지 말고 양쪽을 보여준다
- raw/ 폴더는 절대 수정하지 않는다

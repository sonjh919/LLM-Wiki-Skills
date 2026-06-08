# LLM Wiki Skills

[LLM Wiki](https://github.com/sonjh919/LLM-WIKI)를 기반으로 한 개인 지식 베이스 운영 스킬 모음.

AI가 위키를 읽고, 쓰고, 점검하고, 개선하는 핵심 워크플로우를 Claude Code 스킬로 구현했습니다.

## 설치

### Plugin으로 설치 (권장)

Claude Code에서 다음 명령어를 실행합니다:

```
/plugin marketplace add sonjh919/LLM-Wiki-Skills
```

원하는 스킬을 설치합니다:

```
/plugin install ingest@LLM-Wiki-Skills
/plugin install query@LLM-Wiki-Skills
/plugin install lint@LLM-Wiki-Skills
/plugin install improve@LLM-Wiki-Skills
/plugin install review@LLM-Wiki-Skills
```

### 수동 설치

프로젝트의 `.claude/skills/` 디렉토리에 직접 복사합니다:

```bash
# ingest 스킬
mkdir -p .claude/skills/ingest
curl -o .claude/skills/ingest/SKILL.md \
  https://raw.githubusercontent.com/sonjh919/LLM-Wiki-Skills/main/skills/ingest/SKILL.md

# query 스킬
mkdir -p .claude/skills/query
curl -o .claude/skills/query/SKILL.md \
  https://raw.githubusercontent.com/sonjh919/LLM-Wiki-Skills/main/skills/query/SKILL.md

# lint 스킬
mkdir -p .claude/skills/lint
curl -o .claude/skills/lint/SKILL.md \
  https://raw.githubusercontent.com/sonjh919/LLM-Wiki-Skills/main/skills/lint/SKILL.md

# improve 스킬
mkdir -p .claude/skills/improve
curl -o .claude/skills/improve/SKILL.md \
  https://raw.githubusercontent.com/sonjh919/LLM-Wiki-Skills/main/skills/improve/SKILL.md

# review 스킬
mkdir -p .claude/skills/review
curl -o .claude/skills/review/SKILL.md \
  https://raw.githubusercontent.com/sonjh919/LLM-Wiki-Skills/main/skills/review/SKILL.md
```

## 스킬 목록

| 스킬 | 명령어 | 설명 |
|------|--------|------|
| **Ingest** | `/ingest` | raw/ 소스를 읽고 → 요약 → 대화 → wiki/<topic>/ 페이지 생성 |
| **Query** | `/query` | wiki/ 문서를 근거로 질문에 답변, 가치 있는 답변은 위키에 저장 |
| **Lint** | `/lint` | 깨진 링크, 고아 페이지, 모순 등 위키 전체 점검 및 정리 |
| **Improve** | `/improve` | 학습 패턴 분석 → 밸런스, 복습, 구조 보강, 결과물 개선 제안 |
| **Review** | `/review` | GitHub PR 리뷰 → summary_PR_* 요약 → N=2~3 반복 원칙을 review_* 페이지로 승격 |

모든 스킬은 작업 시작 시 **페이지 경로에서 topic을 식별하고** `wiki/<topic>/CLAUDE.md`를 추가 로드해 그 topic만의 학습 프레임워크·필수 섹션·페이지 컨벤션을 적용합니다 (Step 0 Topic 인식). 구체 섹션명은 스킬에 박지 않고 topic CLAUDE.md에서 정의 — 새 topic 추가 시 스킬 변경 없이 자동 인식.

## 전제 조건

- [Claude Code](https://claude.ai/code) 사용
- Claude Code Plugin 기능 지원 버전
- Obsidian 볼트 기반 LLM Wiki 구조 (주제별 분리):

```
LLM WIKI/
├── CLAUDE.md                # 공통 규칙 + 주제 단위 분리 메타 규약
├── raw/                     # 불변 원본 (AI는 읽기만)
│   ├── notes/<topic>/       # 과거 학습 정리본 (topic 분리)
│   ├── docs/, media/, reviews/, assets/
├── wiki/                    # AI가 관리하는 위키
│   ├── CLAUDE.md, index.md, log.md   # 위키 공통 / 글로벌 디렉토리 / cross-topic 이력
│   └── <topic>/             # 주제별 폴더 (예: ai, 컴퓨터구조, review)
│       ├── CLAUDE.md        # topic별 학습 프레임워크
│       ├── index.md, log.md # topic 목차 / 이력
│       └── <page>.md
└── output/<topic>/          # 주제별 결과물 + topic CLAUDE.md
```

주제마다 학습 방식이 다를 수 있어 (예: AI = 본질 3단만, 컴퓨터구조 = + 백엔드 활용 필수, review = 5단 프레임워크) 각 `wiki/<topic>/CLAUDE.md`에서 자체 규약을 정의합니다.

## 라이선스

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — 자유롭게 사용·수정 가능, 상업적 사용 불가

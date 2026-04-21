# LLM Wiki Skills

[LLM Wiki 패턴](https://github.com/karpathy/LLM-Wiki)을 기반으로 한 개인 지식 베이스 운영 스킬 모음.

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
| **Ingest** | `/ingest` | raw/ 소스를 읽고 → 요약 → 대화 → wiki/ 페이지 생성 |
| **Query** | `/query` | wiki/ 문서를 근거로 질문에 답변, 가치 있는 답변은 위키에 저장 |
| **Lint** | `/lint` | 깨진 링크, 고아 페이지, 모순 등 위키 전체 점검 및 정리 |
| **Improve** | `/improve` | 학습 패턴 분석 → 밸런스, 복습, 구조 보강, 결과물 개선 제안 |
| **Review** | `/review` | GitHub PR 리뷰 → summary_PR_* 요약 → N=2~3 반복 원칙을 review_* 페이지로 승격 |

## 전제 조건

- [Claude Code](https://claude.ai/code) 사용
- Claude Code Plugin 기능 지원 버전
- Obsidian 볼트 기반 LLM Wiki 구조:

```
LLM WIKI/
├── raw/            # 불변 원본 (AI는 읽기만)
│   ├── notes/      # 과거 학습 정리본
│   ├── docs/       # 공식 문서, 아티클, 블로그
│   ├── media/      # 유튜브 등 영상 자료
│   └── assets/     # 이미지, 다이어그램
├── wiki/           # AI가 관리하는 위키
│   ├── index.md    # 전체 목차
│   └── log.md      # 작업 이력
└── output/         # 시각화, 학습 계획 등 결과물
```

## 라이선스

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — 자유롭게 사용·수정 가능, 상업적 사용 불가

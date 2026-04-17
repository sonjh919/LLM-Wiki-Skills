# LLM Wiki Skills

[LLM Wiki 패턴](https://github.com/karpathy/LLM-Wiki)을 기반으로 한 개인 지식 베이스 운영 스킬 모음.

AI가 위키를 읽고, 쓰고, 점검하는 세 가지 핵심 워크플로우를 Claude Code 스킬로 구현했습니다.

## 스킬 목록

| 스킬 | 명령어 | 설명 |
|------|--------|------|
| **Ingest** | `/ingest` | raw/ 소스를 읽고 → 요약 → 대화 → wiki/ 페이지 생성 |
| **Query** | `/query` | wiki/ 문서를 근거로 질문에 답변, 가치 있는 답변은 위키에 저장 |
| **Lint** | `/lint` | 깨진 링크, 고아 페이지, 모순 등 위키 전체 점검 및 정리 |

## 전제 조건

- [Claude Code](https://claude.ai/code) 사용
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

## 설치

스킬 폴더를 `~/.claude/skills/`에 복사합니다:

```bash
cp -r ingest query lint ~/.claude/skills/
```

## 학습 프레임워크

모든 개념 페이지는 아래 구조를 따릅니다:

1. **왜 이 이름인가** — 이름의 유래
2. **기존 문제** — 이 개념이 없었을 때의 문제
3. **어떻게 해결하는가** — 문제 해결 방식
4. **백엔드 개발에서의 활용** — 실제 개발에서의 활용 (선택)

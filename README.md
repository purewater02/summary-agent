# /weekly-report — Claude Code 주간 활동 리포트

Claude Code에서 일주일간 어떤 작업을 했는지 분석하여 마크다운 리포트를 생성하는 스킬입니다.

## 리포트에 포함되는 내용

- **프로젝트별 활동**: 세션 수, 커밋 수, 주요 작업 요약
- **AI 활용 통계**: 메시지 수, 토큰 사용량, 모델별 사용 비율
- **도구 사용 패턴**: Edit, Bash, Read 등 도구별 호출 빈도
- **작업 패턴**: 시간대별 활동, 작업 유형 분포 (feat/fix/refactor)
- **커밋 요약**: 프로젝트별 커밋 목록
- **인사이트**: AI 활용 패턴과 생산성 트렌드

## 설치 방법

### 방법 1: 심볼릭 링크 (권장)

```bash
# 이 저장소를 클론
git clone <repo-url> ~/Documents/summary-agent

# Claude Code 스킬 디렉토리에 심볼릭 링크 생성
ln -s ~/Documents/summary-agent/weekly-report ~/.claude/skills/weekly-report
```

### 방법 2: 직접 복사

```bash
# weekly-report 폴더를 Claude Code 스킬 디렉토리에 복사
cp -r weekly-report ~/.claude/skills/weekly-report
```

## 사용법

Claude Code에서:

```
> /weekly-report              # 이번 주 리포트 생성
> /weekly-report 2026-03-10   # 특정 날짜가 속한 주의 리포트 생성
```

## 리포트 저장 위치

```
~/.claude/weekly-reports/
├── 2026-W11.md
├── 2026-W12.md
└── ...
```

리포트는 자동으로 클립보드에 복사됩니다. Slack이나 노션에 바로 붙여넣기 할 수 있습니다.

## 데이터 소스

이 스킬은 Claude Code가 로컬에 저장하는 데이터를 읽기 전용으로 분석합니다:

| 소스 | 경로 | 용도 |
|------|------|------|
| 통계 캐시 | `~/.claude/stats-cache.json` | 일별 메시지/세션/토큰 통계 |
| 히스토리 | `~/.claude/history.jsonl` | 프롬프트 명령어 기록 |
| 세션 기록 | `~/.claude/projects/*/SESSION.jsonl` | 전체 대화 내용, 도구 사용 |
| Git 로그 | 각 프로젝트 디렉토리 | 커밋 이력 |

## 요구사항

- Claude Code (CLI)
- macOS 또는 Linux
- Git (커밋 분석용, 없어도 동작)
- Python 3 (타임스탬프 파싱용, 없어도 동작)

## PO/기획자용 리포트가 필요하다면

코드/커밋 대신 활동 유형 분류, 의사결정 추출, 산출물 목록에 집중하는 리포트는 [activity-report](https://bitbucket.org/pay-n/activity-report) 스킬을 사용하세요.

## 팀 배포

동료에게 이 저장소를 공유하고, 각자 설치 방법을 따르면 됩니다.
각 사용자의 `~/.claude/` 로컬 데이터만 분석하므로, 별도의 서버나 설정이 필요 없습니다.

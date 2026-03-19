---
name: weekly-report
version: 1.0.0
description: |
  Claude Code 주간 활동 리포트. 세션 대화 기록, 통계, git 커밋을
  종합 분석하여 마크다운 리포트를 생성합니다.
  프로젝트별 작업 요약, AI 활용 통계, 도구 사용 패턴,
  비용 분석, 생산성 인사이트를 포함합니다.
allowed-tools:
  - Bash
  - Read
  - Write
  - Glob
  - Grep
  - Agent
---

# /weekly-report — Claude Code 주간 활동 리포트

## 개요

사용자의 Claude Code 활동을 분석하여 주간 리포트를 생성하는 스킬입니다.
`~/.claude/` 디렉토리의 로컬 데이터를 읽어 분석합니다.

## 실행 흐름

아래 Step 1~6을 **순서대로** 실행합니다. 각 단계는 이전 단계의 결과에 의존합니다.
모든 데이터 수집(Step 1~3)은 서브에이전트로 병렬 실행하여 속도를 높입니다.

---

## Step 0: 날짜 범위 결정

리포트 대상 주간을 결정합니다.

```bash
# 이번 주 월요일~일요일 (ISO week)
WEEK_START=$(date -v-monday "+%Y-%m-%d" 2>/dev/null || date -d "last monday" "+%Y-%m-%d")
WEEK_END=$(date -v-sunday "+%Y-%m-%d" 2>/dev/null || date -d "next sunday" "+%Y-%m-%d")
TODAY=$(date "+%Y-%m-%d")
YEAR=$(date "+%Y")
WEEK_NUM=$(date "+%V")
echo "RANGE: $WEEK_START ~ $WEEK_END (${YEAR}-W${WEEK_NUM})"
```

사용자가 인자로 날짜를 지정한 경우 (예: `/weekly-report 2026-03-10`), 해당 날짜가 속한 주를 대상으로 합니다.
오늘이 월요일이면 지난 주를 기본으로 합니다 (이번 주 데이터가 아직 없으므로).

---

## Step 1: 통계 데이터 수집 (서브에이전트 #1)

`~/.claude/stats-cache.json` 파일을 읽어 이번 주에 해당하는 데이터를 추출합니다.

### 수집 항목

1. **`dailyActivity`** 배열에서 `date`가 WEEK_START~WEEK_END 범위인 항목 필터:
   - `messageCount`: 일별 메시지 수
   - `sessionCount`: 일별 세션 수
   - `toolCallCount`: 일별 도구 호출 수

2. **`dailyModelTokens`** 배열에서 같은 날짜 범위 필터:
   - `tokensByModel`: 모델별 토큰 사용량

3. **`modelUsage`** 객체에서 전체 누적 모델 사용량 (참고용)

4. **`hourCounts`** 객체에서 시간대별 활동 패턴

### 주의사항
- `stats-cache.json`의 `lastComputedDate`가 오래된 경우 있음. 이 경우 세션 JSONL에서 직접 계산.
- 파일이 없으면 빈 데이터로 처리하고 "stats-cache.json을 찾을 수 없습니다" 메모.

---

## Step 2: 세션 데이터 수집 및 분석 (서브에이전트 #2)

이것이 가장 핵심적인 단계입니다. 세션 JSONL 파일에서 이번 주 작업 내용을 분석합니다.

### 2-1. 이번 주 세션 파일 찾기

**방법 1: 파일 수정 시간으로 후보 필터링 (빠름)**
```bash
# 이번 주 월요일 기준 touch 파일 생성 후 -newer로 필터
touch -t $(date -v-monday "+%Y%m%d0000") /tmp/week_start_marker
find ~/.claude/projects/ -name "*.jsonl" -not -path "*/subagents/*" -newer /tmp/week_start_marker -type f
```

**방법 2: 내부 타임스탬프로 정확한 필터링 (정확함)**
세션 JSONL의 첫 줄이 `file-history-snapshot` 타입일 수 있으므로, `type=user`인 첫 줄의 `timestamp`로 확인:
```bash
grep -m1 '"type":"user"' "$SESSION_FILE" | python3 -c "import sys,json; print(json.load(sys.stdin)['timestamp'])"
```
타임스탬프는 ISO 8601 형식 (예: `2026-03-19T01:23:07.304Z`).

두 방법을 조합: 방법 1로 후보를 빠르게 좁히고, 방법 2로 정확한 날짜를 확인합니다.

### 2-2. 프로젝트 경로 디코딩

파일 경로에서 프로젝트명을 추출합니다:
- `~/.claude/projects/-Users-mac-Documents-GitHub-payin-backend/SESSION.jsonl`
- → 프로젝트: `payin-backend` (마지막 경로 세그먼트)
- 디코딩 규칙: 디렉토리명의 `-`는 경로 구분자. 하지만 단순 치환이 아님.
  - 원본 경로에서 `/`가 `-`로 인코딩됨. 예: `/Users/mac/Documents/GitHub/payin-backend` → `-Users-mac-Documents-GitHub-payin-backend`
  - 프로젝트명 추출: 마지막 의미 있는 세그먼트를 사용. `Documents-GitHub-`나 `Documents-` 뒤의 부분.
- `--claude-worktrees-*` 패턴 (이중 하이픈): worktree이므로 원본 프로젝트에 병합.
  - 예: `-Users-mac-Documents-GitHub-payin-backend--claude-worktrees-feature-x` → `payin-backend`
- `history.jsonl`의 `project` 필드에 원본 경로가 있으므로, 이를 교차 참조하면 더 정확.

### 2-3. 세션 내용 분석

각 세션 JSONL 파일에서 다음을 추출합니다:

**메시지 구조:**
```json
// 사용자 메시지 (type: "user")
{"type":"user", "message":{"role":"user","content":"..."}, "timestamp":"...", "cwd":"...", "gitBranch":"..."}

// 어시스턴트 메시지 (type: "assistant")
{"type":"assistant", "message":{"role":"assistant","model":"claude-opus-4-5-20251101","content":[
  {"type":"thinking","thinking":"..."},
  {"type":"text","text":"..."},
  {"type":"tool_use","name":"Edit","input":{...}}
], "usage":{"input_tokens":N,"output_tokens":N,"cache_creation_input_tokens":N,"cache_read_input_tokens":N}}}
```

**추출 대상:**
1. **사용자 프롬프트 목록**: `type=user`인 줄의 `message.content` (첫 100자)
2. **도구 사용 빈도**: `type=assistant`인 줄에서 `"name":"ToolName"` 패턴을 grep으로 추출하여 카운트
   - 실제 검증된 명령: `grep -o '"name":"[A-Za-z]*"' "$SESSION_FILE" | sort | uniq -c | sort -rn`
3. **사용 모델**: `message.model` 필드 (예: `claude-opus-4-5-20251101`, `claude-sonnet-4-5-20250929`)
4. **토큰 사용량**: `message.usage` 필드의 합계 (`input_tokens`, `output_tokens`, `cache_read_input_tokens`, `cache_creation_input_tokens`)
5. **작업 시간대**: `timestamp` 필드 (ISO 8601, 예: `2026-03-19T01:23:07.304Z`)로 시작/종료 시간
6. **브랜치 정보**: `gitBranch` 필드
7. **작업 디렉토리**: `cwd` 필드로 어떤 프로젝트에서 작업했는지
8. **세션 ID**: `sessionId` 필드 (UUID) — history.jsonl과 교차 참조 가능

### 2-4. 대용량 파일 처리 전략

세션 JSONL은 수 MB~10MB+ 가능. 효율적으로 처리하기 위해:

1. **파일이 100줄 미만**: 전체 Read
2. **파일이 100~500줄**: 첫 10줄 + 마지막 10줄로 세션 개요 파악, 중간에서 tool_use만 Grep
3. **파일이 500줄 초과**: Grep으로 `"type":"user"` 줄만 추출하여 프롬프트 목록 생성 + `"tool_use"` Grep으로 도구 빈도 집계

```bash
# 세션 파일의 줄 수 확인
wc -l "$SESSION_FILE"

# user 메시지만 추출
grep '"type":"user"' "$SESSION_FILE"

# tool_use 이름만 추출
grep -o '"name":"[^"]*"' "$SESSION_FILE" | sort | uniq -c | sort -rn
```

### 2-5. 주요 작업 요약 생성

수집된 사용자 프롬프트와 도구 사용 패턴을 바탕으로, 각 프로젝트에서 수행한 주요 작업을 3~5개로 요약합니다.
요약 시 다음을 고려:
- 커밋 메시지 패턴 (feat:, fix:, refactor: 등)
- 자주 편집된 파일 경로에서 도메인 추론
- 사용자가 반복적으로 질문한 주제

---

## Step 3: Git 커밋 데이터 수집 (서브에이전트 #3)

Step 2에서 식별된 프로젝트 디렉토리에서 git log를 실행합니다.

```bash
# 각 프로젝트 디렉토리에서 이번 주 커밋
git -C "$PROJECT_DIR" log --oneline --after="$WEEK_START" --before="$WEEK_END_PLUS_1" --author="$(git config user.name)" 2>/dev/null
```

### 수집 항목
- 프로젝트별 커밋 수
- 커밋 메시지 목록 (feat/fix/refactor 등 분류)
- 변경된 파일 수 (`--stat`)

### 주의사항
- 프로젝트 디렉토리가 삭제되었으면 스킵
- git repo가 아니면 스킵
- worktree 경로는 원본 repo에서 실행

---

## Step 4: 데이터 집계 및 리포트 생성

Step 1~3의 결과를 종합하여 마크다운 리포트를 생성합니다.

### 리포트 템플릿

```markdown
# Claude Code 주간 리포트

> {YEAR}-W{WEEK_NUM} ({WEEK_START} ~ {WEEK_END})
> 생성일: {TODAY}

---

## 한 줄 요약

{이번 주 핵심 활동을 한 문장으로. 예: "결제 API v2 마이그레이션과 POS 재고 버그 수정에 집중한 한 주"}

---

## 프로젝트별 활동

### {프로젝트명 1}
- **세션**: {N}회 | **커밋**: {N}건 | **브랜치**: {branch_names}
- **주요 작업**:
  1. {작업 설명} — {커밋 N건}
  2. {작업 설명} — {커밋 N건}
- **주요 프롬프트**: {사용자가 많이 질문한 주제}

### {프로젝트명 2}
...

---

## AI 활용 통계

| 지표 | 값 |
|------|-----|
| 총 세션 | {N}회 |
| 총 메시지 | {N}건 |
| 총 도구 호출 | {N}회 |
| 활동 일수 | {N}일 |

### 모델 사용량

| 모델 | 출력 토큰 | 사용 비율 |
|------|-----------|-----------|
| {model_name} | {N} | {%} |

### 도구 사용 Top 5

| 순위 | 도구 | 호출 수 | 비율 |
|------|------|---------|------|
| 1 | {tool} | {N} | {%} |
| 2 | {tool} | {N} | {%} |
| ... | | | |

---

## 작업 패턴

### 시간대별 활동
{시간대별 활동을 막대 그래프로 표현}
```
06-09: ██░░░░░░░░ 12%
09-12: ░░░░░░░░░░  0%
12-15: █░░░░░░░░░  5%
15-18: ████░░░░░░ 23%
18-21: ██████████ 40%
21-24: ████░░░░░░ 20%
```

### 작업 유형 분포
- 신규 기능 (feat): {N}건 ({%})
- 버그 수정 (fix): {N}건 ({%})
- 리팩터링 (refactor): {N}건 ({%})
- 기타: {N}건 ({%})

---

## 커밋 요약

| 프로젝트 | 커밋 수 | 주요 커밋 |
|----------|---------|-----------|
| {project} | {N} | {top 3 commit messages} |

---

## 인사이트

{데이터를 바탕으로 2~3개의 인사이트를 도출합니다. 예:}
- **가장 활발한 프로젝트**: {project} — 전체 활동의 {%}를 차지
- **AI 활용 패턴**: {도구 사용 패턴에서 발견한 인사이트}
- **생산성 트렌드**: {지난 주 대비 변화가 있다면}
```

---

## Step 5: 리포트 저장 및 클립보드 복사

```bash
# 저장 디렉토리 생성
mkdir -p ~/.claude/weekly-reports

# 리포트 저장
REPORT_FILE=~/.claude/weekly-reports/${YEAR}-W${WEEK_NUM}.md

# 클립보드 복사 (macOS)
cat "$REPORT_FILE" | pbcopy
```

리포트를 `$REPORT_FILE`에 Write 도구로 저장합니다.
저장 후 `pbcopy`로 클립보드에 복사합니다.

완료 메시지:
```
✅ 주간 리포트 생성 완료!

📄 파일: ~/.claude/weekly-reports/{YEAR}-W{WEEK_NUM}.md
📋 클립보드에 복사되었습니다.

Slack이나 노션에 붙여넣기 하세요!
```

---

## Step 6: 트렌드 비교 (이전 주 리포트가 있는 경우)

`~/.claude/weekly-reports/` 디렉토리에 이전 주 리포트가 있으면, 주요 지표를 비교합니다:
- 세션 수 변화 (↑/↓ N%)
- 메시지 수 변화
- 가장 많이 사용한 프로젝트 변화

이 정보는 리포트의 "인사이트" 섹션에 추가합니다.

---

## 에러 처리

| 상황 | 대응 |
|------|------|
| `stats-cache.json` 없음 | 세션 JSONL에서 직접 통계 계산 |
| `history.jsonl` 없음 | 히스토리 섹션 생략 |
| 세션 JSONL 없음 | "이번 주 세션 데이터가 없습니다" 표시 |
| 프로젝트 디렉토리 삭제됨 | git 섹션 해당 프로젝트 스킵 |
| 이번 주 데이터 0건 | "이번 주는 Claude Code 활동이 없습니다" 안내 |
| JSONL 파싱 에러 (깨진 줄) | 해당 줄 스킵, 마지막에 "N개 줄 파싱 실패" 메모 |

---

## 병렬 실행 전략

Step 1, 2, 3은 서로 독립적이므로 **Agent 도구로 3개 서브에이전트를 병렬 실행**합니다:

```
Main Agent
  ├─ Agent #1: stats-cache.json 분석 (Step 1)
  ├─ Agent #2: 세션 JSONL 분석 (Step 2)
  └─ Agent #3: Git 커밋 수집 (Step 3)
  │
  ▼ (모두 완료 후)
  Step 4: 리포트 생성
  Step 5: 저장 & 클립보드
  Step 6: 트렌드 비교
```

---

## 사용법

```
/weekly-report              # 이번 주 리포트 생성
/weekly-report 2026-03-10   # 특정 날짜가 속한 주의 리포트 생성
```

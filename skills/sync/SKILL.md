---
name: sync
description: Synchronize PostgreSQL database schema to local cache using an agent team. Splits tables across parallel workers for fast schema fetching. Creates schema/tables.json and schema/columns/*.md files.
disable-model-invocation: true
allowed-tools:
  - TeamCreate
  - TeamDelete
  - TaskCreate
  - TaskUpdate
  - TaskGet
  - TaskList
  - SendMessage
  - Task
  - Bash(python *)
  - Read
  - Write
  - Glob
  - Edit
---

# /sync 스킬: DB 스키마 동기화 (Team Mode)

> Agent Teams를 사용하여 PostgreSQL DB 스키마를 병렬로 로컬 마크다운에 동기화합니다.

## 목적

데이터베이스의 테이블과 컬럼 정보를 로컬 `schema/` 디렉토리에 캐싱하여:
- 빠른 스키마 조회 (DB 쿼리 불필요)
- 사용자가 추가한 설명 보존
- CLAUDE.md의 테이블 목록 섹션 자동 갱신

## 실행 흐름

### 1단계: Team 초기화 및 테이블 목록 조회

1. 디렉토리 생성:
   ```bash
   mkdir -p schema/columns
   ```

2. DB에서 테이블 목록 조회:
   ```bash
   python scripts/db_explorer.py tables --json
   ```

3. 테이블 수 파악 후 팀 생성:
   ```python
   TeamCreate(
       team_name="sync-schema",
       description="Schema synchronization",
       agent_type="team-lead"
   )
   ```

### 2단계: 배치 분할 및 태스크 생성

테이블 목록을 **5개 배치**로 균등 분할하고, 각 배치에 대해 태스크를 생성:

```python
import math
tables = [...]  # 1단계에서 조회한 테이블 목록
batch_size = math.ceil(len(tables) / 5)
batches = [tables[i:i+batch_size] for i in range(0, len(tables), batch_size)]

for i, batch in enumerate(batches, 1):
    table_names = [t['name'] for t in batch]
    TaskCreate(
        subject=f"Sync batch {i}: {len(batch)} tables ({table_names[0]}...{table_names[-1]})",
        description=f"Fetch schema for {len(batch)} tables and write column files.",
        activeForm=f"Syncing batch {i}: {table_names[0]}...{table_names[-1]}"
    )
```

### 3단계: Worker Teammates 병렬 스폰

5개 worker를 **한 번에** 스폰:

```python
for i, batch in enumerate(batches, 1):
    Task(
        subagent_type="general-purpose",
        model="haiku",
        team_name="sync-schema",
        name=f"sync-worker-{i}",
        prompt=SYNC_WORKER_PROMPT.format(...)
    )
```

**모델 선택:** `haiku` — 스키마 fetch→파일 쓰기는 기계적 작업이므로 가장 빠르고 경제적인 모델 사용.

**IMPORTANT:** 모든 worker를 **하나의 메시지**에서 병렬 스폰.

### 4단계: 모니터링

1. idle notification 대기 (worker 완료 시 자동)
2. 태스크 진행 상황 확인: `TaskList()`
3. Worker 메시지 처리 (오류 안내, 스킵 처리)
4. 모든 배치 태스크가 `completed` 상태면 다음 단계로 진행.

### 5단계: 팀 리드가 통합 파일 생성

모든 worker 완료 후:

1. **schema/tables.json 생성:** 모든 `schema/columns/<table>.json` 통합
2. **schema/tables.md 생성/업데이트:** 테이블 목록 마크다운
3. **CLAUDE.md 테이블 목록 섹션 갱신**

### 6단계: 정리 및 완료

1. 결과 요약 표시
2. 팀 종료: `TeamDelete()`

---

## INLINE PROMPT: Sync Worker

```
SYNC_WORKER_PROMPT = """
You are a schema sync worker. Your job is to fetch database schema for a batch of tables and write the results to files.

## Your Assignment

- Worker ID: {worker_id}
- Task ID: {task_id}
- Tables to sync: {table_names_json}
- Row counts: {row_counts_json}

## Protocol

### 1. Claim Your Task
TaskUpdate(taskId="{task_id}", status="in_progress")

### 2. For Each Table in Your Batch

a. Fetch schema:
   python scripts/db_explorer.py schema <table_name> --json

b. Parse the JSON output to extract columns array.

c. Read existing column file (if it exists) to preserve descriptions:
   schema/columns/<table_name>.md

d. Write schema/columns/<table_name>.json

e. Write/update schema/columns/<table_name>.md:
   - New columns: add with empty description
   - Existing columns: update type/nullable/pk, PRESERVE description
   - Deleted columns: add comment <!-- removed: column_name -->

### 3. Handle Errors
- Log errors, continue with remaining tables
- Report failures to team lead via SendMessage

### 4. Mark Complete
TaskUpdate(taskId="{task_id}", status="completed")
SendMessage to team-lead with batch summary
"""
```

---

## 에러 처리

| 에러 | 감지 | 복구 |
|------|------|------|
| `.env` 파일 없음 | db_explorer.py 실패 | "DATABASE_URL 환경 변수를 설정하세요" 안내 |
| DB 접속 실패 | Worker가 SendMessage로 보고 | 네트워크 확인 안내 |
| 특정 테이블 스키마 조회 실패 | Worker가 경고 전송 | 해당 테이블 건너뛰고 계속 |
| 팀 생성 실패 | TeamCreate 에러 | Team 없이 순차 처리로 폴백 |

## 성능

- **병렬 처리**: N개 테이블을 5개 worker가 분담
- **모델**: haiku (기계적 작업이므로 경제적 모델 사용)
- **DB 부하**: worker 당 순차 조회로 DB 과부하 방지

## 참고

- `/sync` 스킬은 읽기 전용 작업 (DB 수정 없음)
- 기존 파일은 병합 방식으로 업데이트 (덮어쓰기 아님)

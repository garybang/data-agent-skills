# Data Agent Skills

Claude Code 기반 데이터 분석 에이전트 시스템입니다. 비개발자도 자연어로 PostgreSQL DB와 Mixpanel 데이터를 분석할 수 있습니다.

## 아키텍처

```
사용자 질문
    │
    ▼
┌─────────────────┐
│  data-analyst    │  ← 라우터: 질문을 분석하여 적절한 소스로 라우팅
│  (Router Agent)  │
└────┬───────┬────┘
     │       │
     ▼       ▼
┌─────────┐ ┌──────────────┐
│ DB      │ │ Mixpanel     │  ← 전문 분석 에이전트 (병렬 실행 가능)
│ Analyst │ │ Analyst      │
└────┬────┘ └──────┬───────┘
     │             │
     ▼             ▼
   결과 통합 → 사용자에게 전달
```

## 분석 파이프라인

```
/sync → /analyze-quality → /analyze-distribution (병렬) → /analyze-correlation → /design-recommendation
                           /analyze-behavior     (병렬) ↗
```

## 스킬 목록

| 스킬 | 설명 | 용도 |
|------|------|------|
| `/query` | 자연어 → SQL 쿼리 생성 및 실행 | 일상적 데이터 조회 |
| `/sync` | DB 스키마를 로컬에 동기화 (Agent Teams 병렬) | 초기 설정, 스키마 변경 시 |
| `/update` | Git pull + submodule + 의존성 업데이트 | 코드 업데이트 |
| `/analyze-quality` | 데이터 품질 분석 (결측, 이상치, 중복) | 데이터 정합성 점검 |
| `/analyze-distribution` | 분포 분석 (수치/범주/시계열) | 데이터 이해 |
| `/analyze-behavior` | 행동 패턴 분석 (퍼널, 세그먼트) | 사용자 행동 이해 |
| `/analyze-correlation` | 시그널 간 상관관계 분석 | 추천 알고리즘 설계 전 |
| `/design-recommendation` | 추천 점수 공식 설계 및 시뮬레이션 | 추천 알고리즘 도출 |
| `/data-research` | 병렬 연구 에이전트 팀 (PhD 수준) | 복잡한 연구 질문 |
| `/devils-advocator` | 분석 결과 3중 비판적 검증 | 결론 검증 |
| `/wrapup` | 세션 인사이트를 스키마 문서에 저장 | 지식 누적 |
| `/welcome` | 사용 가능한 명령어 표시 | 시작 안내 |

## 에이전트 구성

| 에이전트 | 역할 | 모델 |
|----------|------|------|
| `data-analyst` | 라우터 — 질문을 DB/Mixpanel로 분배 | sonnet |
| `lit-db-analyst` | PostgreSQL DB 전문 분석 | sonnet |
| `lit-mixpanel-analyst` | Mixpanel 행동 분석 전문 | sonnet |

## 설치 방법

### 1. 에이전트 파일 배치

```bash
# 에이전트 정의 파일을 Claude Code 에이전트 디렉토리에 복사
cp agents/*.md ~/.claude/agents/
```

### 2. 스킬 파일 배치

```bash
# 프로젝트 디렉토리의 .claude/skills/에 복사
cp -r skills/* /path/to/your-project/.claude/skills/
```

### 3. 프로젝트 설정

```bash
# .env 파일 생성
echo "DATABASE_URL=postgresql://user:pass@host:port/db" > .env

# Python 의존성 설치
pip install psycopg2-binary python-dotenv pandas numpy scipy scikit-learn

# DB CLI 스크립트 준비 (db_explorer.py)
# → examples/db_explorer_example.py 참고

# 스키마 동기화
# Claude Code에서: /sync
```

### 4. settings.json 설정

`examples/settings.json`을 참고하여 프로젝트의 `.claude/settings.json`을 구성하세요.

## 커스터마이징

### 에이전트 수정

- `agents/data-analyst.md`: 라우팅 규칙 수정 (DB/Mixpanel 외 소스 추가 가능)
- `agents/lit-db-analyst.md`: DB 접속 경로, 핵심 테이블명 수정
- `agents/lit-mixpanel-analyst.md`: Mixpanel 인증 정보, Project ID 수정

### 스킬 수정

각 스킬의 `SKILL.md`에서:
- `allowed-tools`: 허용할 도구 목록
- 테이블명, 컬럼명: 자신의 DB 스키마에 맞게 수정
- 출력 경로: `reports/` 디렉토리 구조

### 새 스킬 추가

```
.claude/skills/my-skill/
└── SKILL.md    # frontmatter + 프로토콜
```

## 전제 조건

- [Claude Code](https://claude.ai/code) CLI 설치
- PostgreSQL 데이터베이스 접근 권한
- (선택) Mixpanel 프로젝트 접근 권한
- (선택) [oh-my-claudecode](https://github.com/anthropics/claude-code) 플러그인 (Agent Teams 기능 필요 시)
- Python 3.10+

## 라이선스

MIT

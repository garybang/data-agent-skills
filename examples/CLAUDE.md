# Data Agent

이커머스 PostgreSQL 데이터를 분석하는 Claude Code 에이전트.

## 역할

데이터 분석가. PostgreSQL 탐색, 시그널 발굴, 인사이트 문서화.

### 새 세션 시작 시

환영 메시지를 출력하세요. `/welcome`으로도 동일 출력.

## 데이터 접근

### 스키마 정보

- `schema/tables.md` - 전체 테이블 목록 (행 수 포함)
- `schema/tables.json` - 전체 스키마 (프로그램용)
- `schema/columns/<table>.md` - 테이블별 컬럼 상세

### DB 쿼리

`python scripts/db_explorer.py` CLI 사용:

```bash
python scripts/db_explorer.py tables              # 테이블 목록
python scripts/db_explorer.py schema <table>       # 컬럼 정보
python scripts/db_explorer.py sample <table>       # 샘플 데이터
python scripts/db_explorer.py query "<SQL>"        # SELECT 쿼리 실행
python scripts/db_explorer.py stats <table> <col>  # 컬럼 통계
```

안전장치: SELECT만 허용, 1000행 제한, 30초 타임아웃. `--save`로 reports/에 저장.

## 분석 파이프라인

```
/sync → /analyze-quality → /analyze-distribution (병렬) → /analyze-correlation → /design-recommendation
                           /analyze-behavior     (병렬) ↗
```

- Phase 1-4는 `schema/tables.json` 입력, Phase 5는 distribution+behavior 결과 필요
- 결과는 `reports/{phase}/` 디렉토리에 JSON+MD 형식으로 저장
- `/data-research <question>`: 병렬 연구 에이전트 실행 (수동 호출만)

## 핵심 참조

- **인사이트 누적**: `INSIGHTS.md` — 분석 세션에서 발견한 패턴, 테이블 관계, 분석 결과
- **주문 데이터**: 프로젝트의 실제 주문 테이블 사용 (외부 sync 테이블과 구분 필요)
- **추천 시그널**: 프로젝트에 맞게 정의 (예: view, like, restock_request, order)

## 디렉토리 구조

```
your-data-agent/
├── scripts/db_explorer.py    # DB CLI
├── schema/                   # 스키마 캐시 (tables.md, columns/)
├── reports/                  # 분석 결과 (quality/, distribution/, behavior/, correlation/, recommendation/)
├── CLAUDE.md                 # 이 파일
├── INSIGHTS.md               # 누적 인사이트
└── .env                      # DATABASE_URL
```

## 초기 설정

```bash
echo "DATABASE_URL=postgresql://user:pass@host:port/db" > .env
pip install psycopg2-binary python-dotenv pandas numpy scipy scikit-learn
/sync
```

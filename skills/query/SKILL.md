---
name: query
description: 자연어로 데이터 요구사항을 설명하면 SQL 쿼리를 생성하고 실행합니다. 한국어 지원.
allowed-tools:
  - Bash(python *)
  - Read
  - Write
---

# /query - SQL 쿼리 생성기

> 자연어 요구사항을 SQL 쿼리로 변환하고 실행합니다.

## 사용법

```
/query <요구사항>
```

## 예시

- `/query 최근 7일간 가장 많이 조회된 상품 TOP 10`
- `/query 좋아요 수 대비 주문 전환율이 높은 브랜드`
- `/query 재입고 신청이 가장 많은 품절 상품`

## 실행 흐름

### 1단계: 스키마 참조

`schema/tables.json`에서 관련 테이블과 컬럼 확인:
- 테이블 이름, 컬럼 타입, 관계 파악
- 적절한 JOIN 조건 결정

### 2단계: 쿼리 생성

요구사항을 분석하여 PostgreSQL 쿼리 생성:
- SELECT 쿼리만 허용 (읽기 전용)
- 적절한 집계 함수 사용 (COUNT, SUM, AVG 등)
- 날짜 필터, GROUP BY, ORDER BY 적용

### 3단계: 쿼리 검토

생성된 쿼리를 사용자에게 보여주고 확인:
```sql
-- 최근 7일간 가장 많이 조회된 상품 TOP 10
SELECT
    p.id,
    p.name,
    COUNT(v.id) as view_count
FROM product p
JOIN view_product v ON p.id = v.product_id
WHERE v.created_at >= NOW() - INTERVAL '7 days'
GROUP BY p.id, p.name
ORDER BY view_count DESC
LIMIT 10;
```

### 4단계: 실행

```bash
python scripts/db_explorer.py query "<SQL>"
```

### 5단계: 결과 표시

- 테이블 형식으로 결과 표시
- 결과 해석 및 인사이트 제공
- 필요시 `--save` 옵션으로 저장

## 쿼리 패턴 라이브러리

### 조회 기반 분석
- 조회수 TOP N: `view_product` 테이블 활용
- 시간대별 조회 패턴: `DATE_TRUNC` 사용

### 전환 분석
- 클릭→주문 전환: `view_product` + `order_history` JOIN
- 좋아요→주문 전환: `like_product` + `order_history` JOIN

### 수요 분석
- 재입고 신청 현황: `restock_request` 테이블
- 브랜드별 수요: `like_brand` + `restock_request`

### 시계열 분석
- 일별/주별/월별 트렌드: `DATE_TRUNC` + `GROUP BY`
- 요일별 패턴: `EXTRACT(DOW FROM ...)`

## 안전장치

- SELECT 문만 허용 (INSERT/UPDATE/DELETE 차단)
- 결과 1000행 제한
- 30초 타임아웃
- 위험한 패턴 감지 시 경고

## 결과 저장

결과를 저장하려면 `--save` 요청:
```
/query 최근 7일 조회수 TOP 10 --save
```

저장 위치: `reports/queries/<timestamp>_<summary>.md`

## 프로토콜

When user invokes `/query <요구사항>`:

1. **Read Schema**: Load `schema/tables.json` to understand available tables and columns
2. **Analyze Request**: Parse user requirement and identify:
   - Relevant tables
   - Needed columns
   - Filters
   - Aggregations
3. **Clarify Ambiguities**: If the request is unclear, use `AskUserQuestion` to ask for clarification:
   - If multiple tables could match
   - If table relationships are unclear
   - If aggregation period is ambiguous
   - If user intent is unclear
4. **Generate SQL**: Construct PostgreSQL query following best practices
5. **Present Query**: Show the generated SQL with explanation
6. **Execute**: Run `python scripts/db_explorer.py query "<SQL>"`
7. **Interpret Results**: Provide insights and answer the original question
8. **Offer Save**: If user wants to save, use `--save` flag

## Error Handling

- If schema file not found → suggest running `/sync` first
- If query fails → explain error and suggest corrections
- If no results → explain possible reasons
- If too many results → suggest adding filters
- If ambiguous request → use `AskUserQuestion` for clarification

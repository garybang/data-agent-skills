---
name: wrapup
description: Summarize analysis session findings and save to schema docs and CLAUDE.md
allowed-tools:
  - Edit
  - Write
---

# /wrapup 스킬: 지식 캡처

> 분석 세션에서 발견한 인사이트를 스키마 문서에 저장합니다.

## 목적

분석 과정에서 발견한 테이블/컬럼의 의미, 데이터 품질, 관계, 기술 패턴을
schema/ 디렉토리와 CLAUDE.md에 기록하여 지식을 누적합니다.

## 인사이트 카테고리

| 카테고리 | 설명 | 저장 위치 |
|----------|------|-----------|
| table_purpose | 테이블 목적/설명 | schema/tables.md |
| column_semantic | 컬럼 의미/비즈니스 맥락 | schema/columns/{table}.md |
| data_quality | null, 이상치, 품질 이슈 | schema/columns/{table}.md |
| relationship | FK, join 패턴 | schema/columns/{table}.md |
| technical_pattern | 코드 패턴, 타입 변환 | CLAUDE.md |
| analysis_insight | 통계, 분석 결과 | CLAUDE.md |

## 프로토콜

1. `schema/tables.json` 로드하여 유효한 테이블/컬럼명 확보
2. 대화에서 매칭 규칙에 따라 언급된 테이블 식별
3. 인사이트 추출 (목적, 의미, 품질, 관계, 패턴, 분석 결과)
4. 포맷팅: 간결하게 1-2문장, 타임스탬프 추가
5. 중복 제거 후 해당 파일에 병합
6. 검증: 업데이트 내역 출력

## 파일 업데이트 규칙

- 기존 설명은 절대 덮어쓰기하지 않음 (병합만)
- 새 인사이트는 기존 설명 뒤에 " / " 구분자로 추가
- 중복 검사: 정규화(소문자, 날짜 태그 제거) 후 비교
- 원자적 파일 업데이트: 임시 파일 → 검증 → rename

## 제한사항

현재 컨텍스트 윈도우에 있는 대화 내용만 분석합니다.
긴 세션은 중간중간 여러 번 실행을 권장합니다.

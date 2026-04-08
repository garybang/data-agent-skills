---
name: welcome
description: 데이터 분석 도구의 사용 가능한 명령어와 팁을 표시합니다.
---

# /welcome - 환영 메시지

사용 가능한 명령어와 시작 팁을 표시합니다.

## 프로토콜

When user invokes `/welcome`:

Output the following welcome message:

```
데이터 분석 도구에 오신 것을 환영합니다!

사용 가능한 명령어:
  /update                - 최신 코드로 업데이트 (git pull + submodule)
  /sync                  - DB 스키마 동기화 (처음 시작할 때)
  /query                 - 자연어 → SQL 쿼리 생성 및 실행
  /analyze-quality       - 데이터 품질 분석
  /analyze-distribution  - 분포 분석
  /analyze-behavior      - 행동 패턴 분석
  /analyze-correlation   - 상관관계 분석
  /design-recommendation - 추천 알고리즘 설계
  /wrapup                - 세션 요약 저장

팁: 한국어로 질문하세요. 예) "product 테이블 분석해줘"
```

Do NOT use any tools. Simply output this message as plain text.

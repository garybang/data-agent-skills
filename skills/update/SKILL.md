---
name: update
description: Git 저장소와 submodule을 최신 상태로 업데이트합니다. 비개발자도 쉽게 사용 가능.
allowed-tools:
  - Bash(git *)
  - Bash(pip install *)
  - Bash(python *)
  - Read
---

# /update - 프로젝트 업데이트

> Git에서 최신 코드를 가져오고 필요한 설정을 자동으로 업데이트합니다.

## 사용법

```
/update
```

## 프로토콜

When user invokes `/update`:

1. **Pre-flight Check**:
   ```bash
   BRANCH=$(git rev-parse --abbrev-ref HEAD)
   git status --porcelain
   ```

2. **Handle Uncommitted Changes**:
   - If clean → proceed
   - If has changes → AskUserQuestion: Stash / Discard / Cancel

3. **Fetch Updates**:
   ```bash
   git fetch origin
   BEHIND=$(git rev-list HEAD..origin/$BRANCH --count)
   ```

4. **Show Preview**: `git log HEAD..origin/$BRANCH --oneline`

5. **Execute Update**:
   ```bash
   git pull origin $BRANCH
   if [ -f .gitmodules ]; then
     git submodule update --init --recursive
   fi
   ```

6. **Post-Update Tasks**:
   - requirements.txt 변경 → `pip install -r requirements.txt`
   - .env.example 변경 → 안내
   - DB 스크립트 변경 → `/sync` 권장

7. **Summary Report**

## 안전장치

- 충돌 감지 및 사용자 선택지 제공
- 네트워크 오류 시 명확한 안내
- 권한 오류 시 토큰 재설정 안내

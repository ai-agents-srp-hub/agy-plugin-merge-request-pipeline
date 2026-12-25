---
name: merge-request-pipeline
description: >-
  `git worktree` 기반의 격리된 작업 환경에서 작업 브랜치(`develop-yyyyMMdd-{랜덤8자}`)를 생성 또는 기존 브랜치로 연결하여, `develop` 및 `main` 브랜치로의 PR/MR 생성, 머지 완료 실시간 자동 감지(구독), Fast-Forward(`--ff-only`) 동기화 및 워크트리 자동 정리까지 전 과정을 사용자 추가 승인 없이 자율 수행합니다. 기존 작업 브랜치는 그대로 보존 및 연결되며, 단계별 진행 상태와 PR 링크를 실시간 출력합니다. 사용자가 "결과물에 대해서 PR 작업을 진행해 주세요.", "결과물에 대해서 머지 작업을 진행해 주세요."라고 요청할 때 이 스킬을 활성화하십시오.
version: 2.1.3
tags: [git, pr, mr, pull-request, merge-request, github, gitlab, fast-forward, pipeline, watch, worktree]
---

# Merge Request Pipeline (`merge-request-pipeline`)

## 1. 개요 (Summary)
다중 대화방 동시 작업 시 발생할 수 있는 로컬 디렉토리 및 브랜치 충돌을 원천 차단하기 위해 **`git worktree` 기반의 독립 작업 공간**을 활용하여, 작업 브랜치(`develop-yyyyMMdd-{랜덤8자}`)의 작업물을 `develop` 및 `main` 브랜치로 순차 PR/MR 생성 & 실시간 머지 감지(구독) & Fast-Forward 동기화하고 워크트리를 자동 정리하는 무인 Git 릴리스 파이프라인 스킬입니다.

모든 과정은 사용자 추가 승인 없이 자율 수행되지만, 사용자가 웹에서 2차 머지 등을 진행할 수 있도록 **각 단계의 감지 상태 및 생성된 PR/MR URL을 실시간으로 채팅에 즉시 출력**합니다.

## 2. 사용 시점 (When to Use)
- 사용자가 **"결과물에 대해서 PR 작업을 진행해 주세요."**라고 요청할 때
- 사용자가 **"결과물에 대해서 머지 작업을 진행해 주세요."**라고 요청할 때
- 다중 대화방 환경에서 다른 세션이나 사용자의 메인 작업 디렉토리를 방해하지 않고 독립적으로 PR/머지 파이프라인을 완결하고자 할 때
- *비대상(Out of Scope)*: 원격 PR/MR 생성 없이 로컬에서만 단순 파일 수정을 진행하는 경우 사용하지 마십시오.

## 3. 사전 요구사항 (Prerequisites)
1. **`git worktree` 환경 및 표준 경로**:
   - 워크트리 저장 베이스: `~/.cache/antigravity/worktrees/<repo-name>/<work-branch>`
   - 메인 소스 코드 디렉토리를 오염시키지 않으며, 기존에 사용 중인 작업 브랜치가 있다면 자동으로 감지하여 워크트리로 연결합니다. 상세 명세는 [작업 브랜치 및 worktree 규칙](references/work-branch.md)을 참조하십시오.
2. **코드 저장소 플랫폼(GitHub / GitLab) 판별 및 CLI 인증**:
   - `git remote get-url origin`을 통해 원격 저장소가 **GitHub**인지 **GitLab**인지 사전에 식별하십시오.
   - **GitHub 환경**: `gh` CLI가 설치 및 인증(`gh auth status` 또는 `GH_TOKEN`)되어 있어야 합니다.
   - **GitLab 환경**: `glab` CLI 인증 또는 도메인별 개인 액세스 토큰 환경변수(`PAT_<DOMAIN>`, 예: `PAT_GITLAB_EXAMPLE_COM`)가 설정되어 있어야 합니다.
3. **연계 CLI 도구**:
   - `git-mrq`(PR/MR 생성 도구) 및 `git-ff-sync`(Fast-Forward 동기화 도구)가 설치되어 있는 경우 우선 활용하고, 미설치 시 `gh` / `glab` / `git` 표준 명령어를 사용하십시오.

## 4. 실행 핵심 원칙 (Core Principles)

> [!IMPORTANT]
> **1. 자율 무인 실행 원칙 (No Approval Prompts)**:
> 파이프라인 개시 후 단계 전환 시 사용자에게 "진행할까요?"와 같은 추가 승인(Approval)을 절대 묻지 마십시오. 머지가 감지되면 다음 단계가 자율적으로 즉시 이어져야 합니다.
>
> **2. 단계별 실시간 진행 상황 및 URL 즉시 출력 원칙 (Real-time Step Progress Reporting)**:
> 파이프라인 전체를 백그라운드에서 한 번에 묶어 침묵하지 마십시오!
> 단계 전환 시점마다 진행 상황 메시지와 PR/MR 링크를 즉시 사용자 채팅창에 출력하십시오.
>
> **3. 메인 작업 디렉토리 보존 & 워크트리 격리**:
> 모든 파일 푸시, PR 생성, 머지 감지, FF 동기화는 **할당된 워크트리 디렉토리 내부**에서 수행하며, 작업 완료 후 임시 워크트리를 스스로 정리합니다.
>
> **4. PR/MR 타이틀 및 설명 한글 기본 작성 원칙 (필수)**:
> PR/MR 타이틀과 설명은 반드시 **한글을 기본으로 작성**하십시오. 모든 영어를 한글로 번역하지 않으며, **고유명사·명칭·기술용어**(예: GitHub, GitLab, `git worktree`, Fast-Forward, API, 브랜치·파일·명령어명 등)는 원표기를 그대로 사용합니다. 반드시 이 규칙을 따릅니다.
>
> **5. PR/MR 제목 접두어 규칙 (필수)**:
> - develop 대상 PR: `[MERGE to develop] <PR 제목>`
>   - 예: `[MERGE to develop] feat(clipboard): dockmon 호환 Write-Only SSH 클립보드 브릿지 연동`
> - develop → main 대상 PR: `[develop to main] <PR 제목>`
>   - 예: `[develop to main] feat(clipboard): dockmon 호환 Write-Only SSH 클립보드 브릿지 연동`

---

## 5. 단계별 실행 워크플로우 (Step-by-Step Execution Workflow)

```mermaid
flowchart TD
    A["1단계: git worktree 준비<br>(기존 브랜치 연결 or 신규 브랜치 분기)"] --> B["2단계: develop PR/MR 생성<br>(워크트리 내부에서 실행)"]
    B --> B1["📢 [실시간 알림] 1차 PR/MR 링크 출력 & 감시 시작"]
    B1 --> C{"3단계: develop PR/MR<br>머지 완료 실시간 감시 (Watch)"}
    C -- "MERGED 감지" --> D["📢 [실시간 알림] 1차 머지 완료 보고<br>& develop 최신화"]
    D --> E["4단계: main PR/MR 자동 생성<br>(develop -> main)"]
    E --> E1["📢 [실시간 알림] 2차 PR/MR 링크 출력 & 감시 시작"]
    E1 --> F{"5단계: main PR/MR<br>머지 완료 실시간 감시 (Watch)"}
    F -- "MERGED 감지" --> G["📢 [실시간 알림] 2차 머지 완료 보고"]
    G --> H["6단계: Fast-Forward 동기화<br>& git worktree remove 정리"]
    H --> I["🏁 [최종 완료 보고] 4개 브랜치 일치<br>& 메인 폴더 git pull 안내"]
```

---

### Step 1: `git worktree` 준비 및 작업 브랜치 할당
1. 메인 저장소 정보 및 워크트리 경로를 구성합니다:
   ```bash
   REPO_NAME="$(basename "$(git rev-parse --show-toplevel)")"
   WORKTREE_BASE="${HOME}/.cache/antigravity/worktrees/${REPO_NAME}"
   TODAY="$(date +%Y%m%d)"
   mkdir -p "$WORKTREE_BASE"
   ```
2. **하위 호환성 검사 및 브랜치 할당**:
   - 기존에 사용 중인 당일 브랜치(`develop-${TODAY}-*`)가 존재하고 타 대화방이 점유하지 않은 경우, 해당 브랜치를 그대로 워크트리로 연결합니다.
   - 당일 브랜치가 없거나 이미 다른 워크트리가 점유 중인 경우, 새로운 `develop-${TODAY}-{랜덤8자}` 브랜치를 분기하여 워크트리를 생성합니다:
   ```bash
   git fetch origin
   # 점유되지 않은 기존 브랜치 재사용 or 신규 생성 로직
   EXISTING_BRANCH="$(git for-each-ref --format='%(refname:short)' refs/heads/ "refs/heads/develop-${TODAY}-*" | head -n 1)"
   if [[ -n "$EXISTING_BRANCH" ]] && ! git worktree list | grep -q "\[${EXISTING_BRANCH}\]"; then
     WORK_BRANCH="$EXISTING_BRANCH"
     WORKTREE_PATH="${WORKTREE_BASE}/${WORK_BRANCH}"
     # 메인 디렉토리가 해당 브랜치를 보고 있다면 develop으로 복귀 후 연결
     [[ "$(git rev-parse --abbrev-ref HEAD)" == "$WORK_BRANCH" ]] && git switch develop 2>/dev/null || true
     git worktree add "$WORKTREE_PATH" "$WORK_BRANCH"
     # 미머지 커밋이 없는 깨끗한 상태라면 새 작업 착수 전 origin/main으로 Fast-Forward 최신화 필수
     if [[ -z "$(git -C "$WORKTREE_PATH" log "origin/main..${WORK_BRANCH}" --oneline 2>/dev/null)" ]]; then
       git -C "$WORKTREE_PATH" merge --ff-only origin/main
     fi
   else
     WORK_BRANCH="develop-${TODAY}-$(LC_ALL=C tr -dc 'a-zA-Z0-9' </dev/urandom | head -c 8)"
     WORKTREE_PATH="${WORKTREE_BASE}/${WORK_BRANCH}"
     git worktree add -b "$WORK_BRANCH" "$WORKTREE_PATH" origin/develop
   fi
   ```

---

### Step 2: 워크트리 내부에서 원격 푸시 및 1차 PR/MR (`develop PR`) 생성
1. 워크트리 디렉토리로 진입하여 원격으로 푸시합니다:
   ```bash
   cd "$WORKTREE_PATH"
   git push -u origin "$WORK_BRANCH"
   ```
2. `develop` 브랜치 타겟으로 PR/MR을 생성합니다 (`git-mrq` 권장):
   - 제목(`--title`)과 설명(`--desc`)은 **한글을 기본으로 작성**하되, 고유명사·명칭·기술용어는 원표기를 그대로 사용하며 제목 앞에 `[MERGE to develop] ` 접두어를 붙입니다(예: `[MERGE to develop] feat(clipboard): dockmon 호환 Write-Only SSH 클립보드 브릿지 연동`).
   - 설명(`--desc`)에 줄바꿈이 포함될 경우 리터럴 `\n` 대신 `$'...\n...'` 또는 실제 개행 문자를 전달하여 마크다운이 정상 렌더링되도록 합니다.
   ```bash
   git-mrq --source "$WORK_BRANCH" --target develop --title "[MERGE to develop] <제목>" --desc $'## 변경 사항\n- <내용>'
   ```
3. **[📢 실시간 보고 1]**: 생성된 1차 PR/MR의 식별자 및 **웹 URL 링크를 사용자에게 즉시 출력**하고, 백그라운드 감시 루프에 진입함을 알립니다.

---

### Step 3: 1차 PR/MR 머지 완료 실시간 감시 (Watch Task 1)
1. 워크트리 내부에서 1차 PR/MR 머지 완료를 감시합니다 (15초 간격):
   - **GitHub**:
     ```bash
     while true; do
       STATE="$(gh pr view "$DEV_PR_NUM" --json state -q '.state' 2>/dev/null || echo 'UNKNOWN')"
       [[ "$STATE" == "MERGED" ]] && break
       [[ "$STATE" == "CLOSED" ]] && { echo "❌ PR #${DEV_PR_NUM} CLOSED" >&2; exit 1; }
       sleep 15
     done
     ```
   - **GitLab**:
     ```bash
     while true; do
       STATE="$(glab mr view "$DEV_MR_IID" 2>/dev/null | awk '/^state:/ {print $2}')"
       [[ -z "$STATE" ]] && STATE="$(glab mr view "$DEV_MR_IID" -F json 2>/dev/null | jq -r '.state // empty')"
       [[ -z "$STATE" ]] && STATE='UNKNOWN'
       [[ "$STATE" == "merged" ]] && break
       [[ "$STATE" == "closed" ]] && { echo "❌ MR !${DEV_MR_IID} CLOSED" >&2; exit 1; }
       sleep 15
     done
     ```

---

### Step 4: 1차 머지 보고 & `develop` 최신화 & 2차 PR/MR (`main PR`) 생성
1. **[📢 실시간 보고 2]**: 사용자에게 **"✅ 1차 PR/MR(#<NUM>)이 develop 브랜치로 머지되었습니다!"**를 즉시 출력합니다.
2. 워크트리 내부에서 `git fetch origin` 수행 후 로컬 `develop`을 `origin/develop` 기준으로 최신화합니다.
3. 사용자에게 추가 승인을 묻지 않고 즉시 `develop` &rarr; `main` 2차 PR/MR을 자동 생성합니다 (타이틀과 설명은 1차와 동일하게 한글 기본 + 고유명사·명칭·기술용어 원표기 유지 규칙을 반드시 따르며, 제목 앞에 `[develop to main] ` 접두어를 붙입니다):
   ```bash
   git-mrq --source develop --target main --title "[develop to main] <제목>" --desc $'## 변경 사항\n- <내용>'
   ```
4. **[📢 실시간 보고 3]**: 생성된 **2차 PR/MR의 번호 및 웹 URL 링크를 사용자에게 즉시 출력**하여, 사용자가 웹에서 확인하고 2차 머지를 진행할 수 있도록 안내합니다.

---

### Step 5: 2차 PR/MR 머지 완료 실시간 감시 (Watch Task 2)
1. 2차 PR/MR 머지 완료를 감시합니다 (15초 간격):
   - **GitHub**: `[[ "$(gh pr view "$MAIN_PR_NUM" --json state -q .state)" == "MERGED" ]] && break`
   - **GitLab**:
     ```bash
     while true; do
       STATE="$(glab mr view "$MAIN_MR_IID" 2>/dev/null | awk '/^state:/ {print $2}')"
       [[ -z "$STATE" ]] && STATE="$(glab mr view "$MAIN_MR_IID" -F json 2>/dev/null | jq -r '.state // empty')"
       [[ -z "$STATE" ]] && STATE='UNKNOWN'
       [[ "$STATE" == "merged" ]] && break
       [[ "$STATE" == "closed" ]] && { echo "❌ MR !${MAIN_MR_IID} CLOSED" >&2; exit 1; }
       sleep 15
     done
     ```

---

### Step 6: 2차 머지 보고 & Fast-Forward 동기화 & 워크트리 자동 정리
1. **[📢 실시간 보고 4]**: 사용자에게 **"✅ 2차 PR/MR(#<NUM>)이 main 브랜치로 머지되었습니다!"**를 즉시 출력합니다.
2. **작업 브랜치 Fast-Forward 동기화 및 워크트리 정리**:
   - 워크트리(또는 작업 디렉토리)에서 작업 브랜치를 `origin/main` 기준으로 Fast-Forward하고 원격에 푸시합니다. 워크트리를 사용한 경우 빠져나와 임시 워크트리를 삭제합니다:
   ```bash
   git fetch origin
   git switch "$WORK_BRANCH" && git merge --ff-only origin/main && git push origin "$WORK_BRANCH"
   # 워크트리 사용 시 정리
   cd "$ORIGINAL_PWD"
   git worktree remove "$WORKTREE_PATH"
   ```
3. **메인 작업 디렉토리 로컬 `main` / `develop` Fast-Forward 동기화 (필수)**:
   - 메인 작업 디렉토리(`$ORIGINAL_PWD`)에서 `main`과 `develop` 브랜치를 모두 `origin/main` 기준으로 Fast-Forward 동기화하여, `git log` 시 `HEAD -> develop, main, origin/develop, origin/main`이 동일 커밋을 가리키도록 맞춥니다 (`$ORIGINAL_PWD`에 다른 미커밋 변경사항이 없을 때 실행, 충돌 시 사용자에게 보고):
   ```bash
   git fetch origin
   git switch main && git merge --ff-only origin/main
   git switch develop && git merge --ff-only origin/main && git push origin develop
   ```
4. **최종 정합성 검증 (로컬 + 원격 6개 레퍼런스 일치 확인)**:
   ```bash
   git rev-parse origin/main main origin/develop develop "origin/$WORK_BRANCH" "$WORK_BRANCH"
   ```
   - 6개 커밋 해시(SHA-1)가 모두 동일한지 확인합니다.
5. **[📢 최종 완료 보고]**:
   - 로컬 및 원격 `main`, `develop`, `$WORK_BRANCH`가 모두 최신 `main` 커밋으로 완전 동기화되었음을 커밋 해시와 함께 보고합니다.

---

## 6. 주의사항 (Gotchas)
- **자정(날짜 변경) 시 진행 중인 작업 브랜치 보존**: 미머지 커밋, 열린 PR/MR이 있는 경우 자정이 지나도 소스 브랜치를 절대 바꾸지 않습니다.
- **워크트리 비정상 종료 복구**: 만약 프로세스가 중단되어 잔여 워크트리가 남은 경우, `git worktree prune`을 실행하여 잠금을 안전하게 해제하십시오.
- **실시간 피드백 누락 금지**: 각 단계의 감지 상태와 PR 링크를 반드시 채팅창에 출력하십시오.
- **GitLab 소스 브랜치 자동 삭제 방지**: GitLab에서는 `--no-remove-source-branch` 옵션을 적용하십시오.
- **GitLab `glab mr view` 버전 호환성**: 구버전 `glab` CLI에서는 `-F json` 플래그가 지원되지 않으므로, `glab mr view <id> | awk '/^state:/ {print $2}'`를 우선 사용하고 빈 값일 때만 `-F json`으로 폴백하여 감시 루프가 `UNKNOWN`에 빠지지 않도록 하십시오.

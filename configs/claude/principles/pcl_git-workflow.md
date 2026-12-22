# Git workflow

## 형상관리

### 기본

- **MUST** 조사/작업 전 `git fetch` 후 HEAD가 origin/main 기준 뒤처졌는지 확인하고, 뒤처졌으면 `origin/main` 의 내용을 기준으로 삼음
- **MUST** 파일을 바꾸는 작업은 `origin/main` 에서 만든 worktree 에서 함. 단, 읽기만 하는 조사는 worktree 없이 함
- **MUST** 컨벤션·wiki 문서·스펙은 `origin/main` 에서 읽기

### PR

- **MUST** 이슈를 토대로 작업시 PR에 이슈번호 추가
- **MUST** 계획이 완료되면, 빈 커밋으로 draft PR 생성 후 작업
- **MUST** PR title은 작업을 설명하는 간결한 한국어로 작성

### 브랜치

- **MUST** 브랜치 네이밍 컨벤션 `<type>/<short-description>` 사용 (예시, `feat/m200-period-routes`, `fix/28-fcm-ios-sound`)
- **MUST** worktree 디렉터리는 `./.worktrees` 를 사용
- **MUST** `type` 은 conventional commit type 사용
- **MUST** `description` 은 영어/숫자/- 만 사용, 50자 이내로 명확하게 작성

### 커밋

- **MUST** conventional commit 사용 (`<type>:<message>` (일반) `<type>(<package_name>):<message>` (모노레포))
- **SHOULD** 원자적(하나의 논리적 변경)으로 커밋. 단, 복잡한 변경의 커밋 분할은 허용
- **MUST** 커밋 메시지는 작업 이유를 작성
- **MUST** `message` 은 한국어/숫자/- 만 사용, 50자 이내로 명확하게 작성

### 쓰는 때

- **MUST** git 리포지토리 안에서 조사하거나 작업할 때 사용한다
- **MUST NOT** git 리포지토리가 아닌 폴더에서 사용

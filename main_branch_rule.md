# Main Branch Protection Rules

## 설정 항목

- **Require a pull request before merging**
  - main에 직접 push 금지, PR을 통해서만 merge 가능
  - **Require approvals: 3명**
    - PR merge 전 최소 3명의 Approve 필요
  - **Dismiss stale pull request approvals when new commits are pushed**
    - 새 커밋이 push되면 기존 승인 초기화

- **Require conversation resolution before merging**
  - PR의 모든 리뷰 대화가 Resolved 처리된 후에만 merge 가능

- **Do not allow bypassing the above settings**
  - 관리자 포함 모든 사람에게 위 규칙 적용

## 협업 흐름

1. 각자 브랜치에서 작업
2. 작업 완료 후 `git push origin 브랜치명`
3. GitHub에서 PR 생성 (`브랜치 → main`)
4. 팀원 3명 Approve + 모든 대화 Resolved
5. Merge

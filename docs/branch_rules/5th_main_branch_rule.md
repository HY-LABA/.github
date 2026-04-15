# HY-LABA GitHub - Main Branch Ruleset 설정 가이드

## 1. 설정 페이지 접근 방법

1. GitHub에서 대상 **Repository** 페이지로 이동
2. 상단 탭 **"Settings"** 클릭
3. 좌측 사이드바 **Code and automation** 섹션 → **"Branches"** 클릭
4. **"Add branch ruleset"** 클릭

---

## 2. 이 페이지는 무엇인가?

**Branch Ruleset** 페이지는 특정 브랜치에 대해 **누가 무엇을 할 수 있는지** 규칙을 정의하는 곳입니다.

- 직접 push를 허용할지
- PR 생성 및 Approve 조건은 어떻게 할지
- force push를 막을지
- 관리자도 예외 없이 규칙을 따르게 할지

등 **브랜치 보호 정책 전반**을 한 곳에서 관리합니다.

---

## 3. 현재 설정 내역 및 이유

### 3-1. Ruleset Name
| 설정 | 값 |
|------|-----|
| 현재 설정 | **main_branch_rule** |

**이유:** 어떤 브랜치에 어떤 목적의 ruleset인지 명확히 식별하기 위해 규칙 이름을 명시합니다.

---

### 3-2. Enforcement status
| 설정 | 값 |
|------|-----|
| 현재 설정 | **Active** |

**이유:** 규칙이 실제로 적용되어야 하므로 Active로 설정합니다. Disabled 상태에서는 저장되어 있어도 아무 효력이 없습니다.

---

### 3-3. Bypass list
| 설정 | 값 |
|------|-----|
| 현재 설정 | **비어있음 (bypass 없음)** |

**이유:** 관리자 포함 모든 구성원이 동일한 규칙을 따릅니다. 특정 역할에 예외를 두면 규칙의 신뢰성이 낮아지고, 실수로 규칙을 우회하는 상황이 발생할 수 있습니다.

---

### 3-4. Target branches
| 설정 | 값 |
|------|-----|
| 현재 설정 | **main** |

**이유:** 배포 기준이 되는 main 브랜치에만 엄격한 보호 규칙을 적용합니다. 개발 브랜치는 자유롭게 작업할 수 있도록 제한을 두지 않습니다.

---

### 3-5. Restrict deletions
| 옵션 | 설정 |
|------|------|
| Restrict deletions | ✅ 활성 |

**이유:** main 브랜치를 실수로 삭제하는 사고를 방지합니다. bypass 권한자만 삭제할 수 있으나, bypass list가 비어있으므로 사실상 누구도 삭제할 수 없습니다.

---

### 3-6. Require a pull request before merging
| 옵션 | 설정 |
|------|------|
| Require a pull request before merging | ✅ 활성 |

**이유:** main 브랜치에 직접 push를 금지하고, 반드시 PR을 통해서만 merge할 수 있도록 강제합니다. 코드 리뷰 문화를 정착시키고 검토되지 않은 코드가 main에 들어오는 것을 방지합니다.

---

### 3-7. Required approvals
| 설정 | 값 |
|------|-----|
| 현재 설정 | **2명** |

**이유:** PR merge 전 최소 2명의 팀원 Approve가 필요합니다. 한 명의 검토만으로는 놓치는 부분이 생길 수 있으며, 2명 이상의 시각으로 코드를 검토함으로써 품질을 확보합니다. PR 작성자 본인은 포함되지 않으며, 최소 3명이 관여해야 merge가 가능한 구조입니다.

---

### 3-8. Dismiss stale pull request approvals when new commits are pushed
| 옵션 | 설정 |
|------|------|
| Dismiss stale pull request approvals | ✅ 활성 |

**이유:** 리뷰 후 새로운 커밋이 push되면 기존 Approve가 자동으로 초기화됩니다. 승인 이후 코드가 변경되었는데 이전 승인이 그대로 유지되면 리뷰의 의미가 없어지므로, 변경이 생길 때마다 재검토를 강제합니다.

---

### 3-9. Require approval of the most recent reviewable push
| 옵션 | 설정 |
|------|------|
| Require approval of the most recent reviewable push | ✅ 활성 |

**이유:** 가장 최근 push는 반드시 본인이 아닌 다른 팀원이 승인해야 합니다. 자신이 올린 코드를 자신이 승인하는 상황을 구조적으로 차단하여 리뷰의 독립성을 보장합니다.

---

### 3-10. Require conversation resolution before merging
| 옵션 | 설정 |
|------|------|
| Require conversation resolution before merging | ✅ 활성 |

**이유:** PR의 모든 리뷰 댓글이 Resolved 처리된 후에만 merge가 가능합니다. 미해결 피드백이 남아있는 채로 merge되는 상황을 방지하고, 리뷰에서 제기된 모든 의견이 반영되거나 명시적으로 해소되었음을 보장합니다.

---

### 3-11. Block force pushes
| 옵션 | 설정 |
|------|------|
| Block force pushes | ✅ 활성 |

**이유:** `git push --force`를 통한 히스토리 강제 덮어쓰기를 차단합니다. force push는 다른 팀원의 커밋을 지워버리거나 히스토리를 손상시킬 수 있어 협업 환경에서 매우 위험합니다.

---

## 4. 설정 요약표

| 설정 항목 | 현재 값 | 비고 |
|-----------|---------|------|
| Ruleset Name | main_branch_rule | - |
| Enforcement status | Active | ✅ 유지 |
| Bypass list | 비어있음 | ✅ 유지 (누구도 예외 없음) |
| Target branches | main | ✅ 유지 |
| Restrict deletions | ✅ | ✅ 유지 |
| Require a pull request before merging | ✅ | ✅ 유지 |
| Required approvals | 2명 | ✅ 유지 |
| Dismiss stale pull request approvals | ✅ | ✅ 유지 |
| Require approval of most recent push | ✅ | ✅ 유지 |
| Require conversation resolution | ✅ | ✅ 유지 |
| Block force pushes | ✅ | ✅ 유지 |

---

## 5. 5기 프로젝트 브랜치 운영 방식

### 브랜치 네이밍 규칙

5기 프로젝트(`LABA5_project_singularity`)는 기능 단위가 아닌 **작업자 단위**로 브랜치를 운영합니다.

```
이름

예시)
baboGaeguri
smallgaint
MYGAMJA
```

- 브랜치는 작업자 1인당 1개를 생성하여 **계속 재사용**합니다.
- 브랜치는 main에서 분기되며, 작업 완료 후 main으로 PR
- merge 후 같은 브랜치에서 이어서 다음 작업을 진행합니다.

### 이슈 미사용

5기 프로젝트는 GitHub Issues를 사용하지 않습니다. 작업 내용과 진행 상황은 PR과 팀 내 소통으로 관리합니다.

---

## 6. 작업 흐름 가이드 (브랜치 생성 → PR → Merge)

### Step 1. 최신 main 받아오기

작업 시작 전 항상 main을 최신 상태로 동기화합니다.

```bash
git checkout main
git pull origin main
```

---

### Step 2. 작업 브랜치로 이동

본인 브랜치로 이동합니다. 브랜치가 없는 경우(최초 1회)에만 생성합니다.

```bash
# 브랜치가 이미 있는 경우 (평소)
git checkout 이름

# 브랜치가 없는 경우 (최초 1회만)
git checkout -b 이름

# 예시
git checkout baboGaeguri
```

---

### Step 3. 코드 작업 후 커밋

작업한 파일을 staging하고 커밋합니다.

```bash
git add 파일명        # 특정 파일만 추가
git add .             # 변경된 전체 파일 추가

git commit -m "커밋 메시지"

# 예시
git commit -m "feat: add sensor data parsing logic"
```

> 커밋 메시지는 변경 내용을 간결하게 요약합니다.
> 자주 쓰는 prefix: `feat` (기능), `fix` (버그), `chore` (설정/정리), `docs` (문서)

---

### Step 4. 원격 브랜치에 push

```bash
git push origin 브랜치명

# 예시
git push origin baboGaeguri/sensor-integration
```

---

### Step 5. GitHub에서 PR 생성

1. GitHub 레포 페이지로 이동
2. 상단에 뜨는 **"Compare & pull request"** 클릭 (또는 Pull requests 탭 → New pull request)
3. base: `main` ← compare: `본인 브랜치` 확인
4. PR 제목과 내용 작성
5. **"Create pull request"** 클릭

---

### Step 6. 팀원 리뷰 & Approve

리뷰어(팀원)는 PR 페이지에서 아래 순서로 Approve합니다.

1. **Files changed** 탭에서 코드 확인
2. 우측 상단 **"Submit review"** 클릭
3. **Approve** 선택 후 **"Submit review"** 클릭

> 리뷰 댓글이 달린 경우, 작성자가 수정 후 push → 팀원이 댓글 Resolve → 재Approve 필요

**2명의 Approve가 완료되어야 merge 가능합니다.**

---

### Step 7. 리뷰 반영 (필요한 경우)

리뷰 피드백이 있으면 로컬에서 수정 후 다시 push합니다.  
새 커밋이 push되면 기존 Approve가 자동 초기화되므로, 팀원이 재Approve해야 합니다.

```bash
# 수정 후
git add 파일명
git commit -m "fix: 리뷰 반영 내용"
git push origin 브랜치명
```

---

### Step 8. Merge

2명 Approve + 모든 리뷰 댓글 Resolved 상태가 되면 merge 버튼이 활성화됩니다.

1. PR 페이지 하단 **"Merge pull request"** 클릭
2. **"Confirm merge"** 클릭ㄴ

---

### Step 9. 다음 작업 준비

merge 완료 후 main을 최신화하고, 본인 브랜치에 반영합니다.

```bash
git checkout main
git pull origin main
git checkout 이름
git merge main

# 예시
git checkout baboGaeguri
git merge main
```

> 이후 Step 3부터 반복합니다.

---

> 작성일: 2026-04-15
> 대상 Repository: HY-LABA 산하 레포지토리 (main 브랜치)

# HY-LABA GitHub Organization - Member Privileges 설정 가이드

## 1. 설정 페이지 접근 방법

1. GitHub에서 **HY-LABA** Organization 페이지로 이동
2. 우측 상단 **"Go to settings page"** 클릭
3. 좌측 사이드바 **Access** 섹션 → **"Member privileges"** 클릭

---

## 2. 이 페이지는 무엇인가?

**Member Privileges** 페이지는 Organization 소속 멤버들이 레포지토리, 팀, 앱 등에 대해 **기본적으로 어떤 권한을 갖는지** 설정하는 곳입니다.

- 멤버가 레포를 만들 수 있는지
- 레포를 삭제하거나 공개/비공개 전환을 할 수 있는지
- 외부 앱을 설치할 수 있는지
- 팀을 만들 수 있는지

등 Organization 전반의 **기본 권한 정책**을 한 곳에서 관리합니다.

---

## 3. 현재 설정 내역 및 이유

### 3-1. Base Permissions
| 설정 | 값 |
|------|-----|
| 현재 설정 | **Read** |

**이유:** 모든 멤버는 기본적으로 Organization 내 레포를 읽을 수 있어야 합니다. 특정 레포에 더 높은 권한이 필요한 멤버는 개별적으로 부여합니다. Write를 기본값으로 주면 실수로 코드를 수정하는 경우가 발생할 수 있습니다.

---

### 3-2. Repository Creation
| 옵션 | 설정 |
|------|------|
| Public | ✅ 활성 |
| Private | ❌ 비활성 (Free Plan에서 생성 불가) |

**이유:** HY-LABA는 GitHub Free Plan Organization을 사용하므로 Private 레포 생성이 불가능합니다. 모든 레포는 Public으로 운영되며, 이는 오픈소스 정신과 연구실의 투명한 연구 문화를 반영합니다. 단, 민감한 데이터(API 키, 비밀번호, 개인정보 등)는 절대 레포에 포함하지 않도록 주의합니다.

---

### 3-3. Repository Forking
| 옵션 | 설정 |
|------|------|
| Allow forking of private repositories | ✅ 활성 |

**이유:** Fork는 main 브랜치에 직접 push할 수 없으므로, 연구실 내부 멤버 간 협업 워크플로우(Fork → PR)에 유용합니다. 연구실 멤버 간 신뢰 관계가 있으므로 허용합니다. 단, 외부 협력자가 추가될 경우 재검토가 필요합니다.

---

### 3-4. Repository Discussions
| 옵션 | 설정 |
|------|------|
| Allow users with read access to create discussions | ✅ 활성 |

**이유:** Read 권한만 있는 멤버도 Discussion을 생성할 수 있도록 허용합니다. 연구실 멤버 간 자유로운 의견 교환과 소통을 촉진하기 위해 활성화합니다.

---

### 3-5. Projects Base Permissions
| 설정 | 값 |
|------|-----|
| 현재 설정 | **Write** |

**이유:** 연구실 특성상 모든 멤버가 프로젝트 보드(칸반, 로드맵 등)를 자유롭게 수정할 수 있어야 원활한 협업이 가능합니다.

---

### 3-6. Pages Creation
| 옵션 | 설정 |
|------|------|
| Public | ✅ 활성 |
| Private | ❌ 비활성 (유료 플랜 필요) |

**이유:** 연구실 포트폴리오, 프로젝트 문서 사이트 등 외부에 공개할 필요가 있는 GitHub Pages를 허용합니다. Private Pages는 현재 플랜에서 지원되지 않습니다.

---

### 3-7. App Access Requests
| 옵션 | 설정 |
|------|------|
| Members and outside collaborators | ❌ |
| **Members only** | ✅ 선택 |
| Disable app access requests | ❌ |

**이유:** GitHub/OAuth 앱 접근 요청은 연구실 멤버만 가능하도록 제한합니다. 외부 협력자가 임의로 앱 접근을 요청하면 Organization 리소스에 대한 보안 위협이 될 수 있습니다.

---

### 3-8. GitHub Apps
| 옵션 | 설정 |
|------|------|
| Allow repository admins to install GitHub Apps | ✅ 활성 |

**이유:** 레포 Admin 권한을 가진 멤버가 CI/CD, 알림 봇 등 GitHub Apps를 Organization Owner의 승인 없이 설치할 수 있도록 허용합니다. 연구실 규모가 작고 신뢰 관계가 있으므로 유연성을 위해 활성화합니다.

---

### 3-9. Repository Visibility Change
| 옵션 | 설정 |
|------|------|
| Allow members to change repository visibilities | ✅ 활성 (재검토 권장) |

**이유 (주의):** 현재 활성 상태이나, **비활성화를 권장**합니다. Private 레포가 실수로 Public으로 전환되면 연구 코드와 데이터가 외부에 유출될 수 있습니다. Owner만 변경할 수 있도록 제한하는 것이 안전합니다. -> 어차피 free plan이라 private repo를 쓸 기회가 X

---

### 3-10. Repository Deletion and Transfer
| 옵션 | 설정 |
|------|------|
| Allow members to delete or transfer repositories | ✅ 활성 |

**이유:** HY-LABA는 신뢰 기반 운영을 철학으로 합니다. 담당 레포에 Admin 권한을 가진 팀원이 해당 레포를 자율적으로 삭제·이전할 수 있도록 허용합니다. 과도한 제한보다 구성원의 자율성을 우선하며, 실수는 제도가 아닌 문화와 소통으로 예방합니다.

---

### 3-11. Issue Deletion
| 옵션 | 설정 |
|------|------|
| Allow repository administrators to delete issues | ❌ 비활성 |

**이유:** 이슈는 프로젝트의 히스토리입니다. 삭제 대신 Close를 활용하여 기록을 보존합니다. Owner만 이슈를 삭제할 수 있도록 제한합니다.

---

### 3-12. Team Creation Rules
| 옵션 | 설정 |
|------|------|
| Allow members to create teams | ✅ 활성 |

**이유:** 연구 주제별, 프로젝트별로 팀을 자유롭게 구성할 수 있어 유연한 협업이 가능합니다. 연구실 규모에서 팀 생성을 Owner로 제한할 필요가 없습니다.

---

## 4. 설정 요약표

| 설정 항목 | 현재 값 | 권장 |
|-----------|---------|------|
| Base Permissions | Read | ✅ 유지 |
| Repository creation - Public | ✅ | ✅ 유지 |
| Repository creation - Private | ❌ | ✅ 유지 (Free Plan 불가) |
| Repository Forking | ✅ | ✅ 유지 (외부 협력자 추가 시 재검토) |
| Repository Discussions | ✅ | ✅ 유지 |
| Projects Base Permissions | Write | ✅ 유지 |
| Pages creation - Public | ✅ | ✅ 유지 |
| App Access Requests | Members only | ✅ 유지 |
| GitHub Apps 자유 설치 | ✅ | ✅ 유지 |
| Repository Visibility Change | ✅ | ⚠️ 비활성화 권장 |
| Repository Deletion and Transfer | ✅ | ✅ 유지 |
| Issue Deletion | ❌ | ✅ 유지 |
| Team Creation | ✅ | ✅ 유지 |

---

> 작성일: 2026-04-15  
> 대상 Organization: HY-LABA (Hanyang University Lab for AI Business Application)

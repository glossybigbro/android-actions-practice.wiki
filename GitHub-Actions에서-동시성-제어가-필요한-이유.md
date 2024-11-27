
# **GitHub Actions에서 동시성 제어가 필요한 이유**

GitHub Actions에서 동시성 제어는 동일한 워크플로가 동시에 여러 번 실행될 때 발생할 수 있는 중복 실행, 리소스 낭비, 작업 충돌을 방지하기 위한 설정입니다.
이 설정은 작업 단위를 그룹화하여 워크플로 실행을 더 체계적이고 안정적으로 관리할 수 있도록 도와줍니다.

---

## **1. 동시성 제어가 필요한 이유**

### **1) 중복 실행 방지**
- 동일 브랜치에서 여러 작업이 실행될 경우 이전 작업이 완료되지 않은 상태에서 새 작업이 실행될 수 있습니다.  
- **결과:** 리소스 낭비와 작업 결과 혼재 발생.  
- **해결:** 브랜치 단위로 그룹화하여 중복 실행을 방지합니다.

### **2) 작업 간 독립성 보장**
- 여러 사용자가 같은 워크플로를 실행할 경우, 각 작업이 서로 간섭하지 않아야 합니다.  
- **결과:** 사용자별 작업이 독립적으로 실행되고, 결과가 분리됩니다.  

### **3) 배포 작업의 순서 보장**
- 배포는 반드시 이전 작업이 완료된 후에 실행되어야 합니다.  
- **결과:** 불완전한 코드 배포를 방지하고 안정성을 확보합니다.  
> 이러한 문제를 해결하기 위해 **동시성 제어 설정은 필수적**입니다.

---

## **2. 동시성 제어의 구성 요소**

### **1) group**
- 동일한 그룹으로 묶인 작업은 간섭하지 않도록 설정됩니다.  
- 브랜치, 사용자, PR 번호 등 다양한 기준으로 그룹을 정의할 수 있습니다.
- **장점:** 작업의 독립성을 보장하고, 유연한 그룹화를 제공합니다.  
- **단점:** 그룹화 기준이 복잡할 경우 관리 부담이 생길 수 있습니다.

### **2) cancel-in-progress**
- **`true`:** 동일 그룹의 실행 중인 작업을 취소하고 새 작업을 실행합니다.  
  - **사용 시기:** 최신 작업이 항상 중요한 경우(예: 빌드 테스트).  
- **`false`:** 기존 작업이 완료될 때까지 새 작업은 대기 상태로 설정됩니다.  
  - **사용 시기:** 작업 순서를 보장해야 하거나 이전 작업 결과가 중요한 경우(예: 배포).

---

## **3. 동시성 제어 설정 방법**

### **1) 브랜치 단위로 그룹화**
```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.head_ref || github.ref }}
  cancel-in-progress: true
```
- **github.workflow**: 워크플로 이름입니다. (예: `ci-build`)  
- **github.head_ref**: PR의 헤드 브랜치 이름입니다. (예: `feature/login`)  
- **github.ref**: 기본 브랜치 이름입니다. (예: `refs/heads/main`)

**설명:**  
동일한 브랜치에서 중복 실행을 방지합니다.

- **브랜치 예시:**
  - PR 브랜치: `feature/login`  
  - 기본 브랜치: `main`, `develop`  

- **워크플로 그룹 예시:**  
  - `ci-build-feature/login`  
  - `ci-build-main`  

---

### **2) 사용자 및 PR 단위로 그룹화**
```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.actor }}-${{ github.event.pull_request.number || github.sha }}
  cancel-in-progress: true
```
- **github.workflow**: 워크플로 이름입니다. (예: `test-workflow`)  
- **github.actor**: 실행 사용자입니다. (예: `username`)  
- **github.event.pull_request.number**: PR 번호입니다. (예: `42`)  
- **github.sha**: 커밋 SHA입니다. (예: `a1b2c3d4e5f6`)

**설명:**  
사용자 및 PR 단위로 작업을 그룹화하여 충돌을 방지합니다.

- **PR 예시:**  
  - PR 번호: `42`, `101`  

- **워크플로 그룹 예시:**  
  - `test-workflow-username-42`  
  - `test-workflow-username-a1b2c3d4`  

---

### **3) 독립 실행 환경을 위한 그룹화**
```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.actor }}
  cancel-in-progress: false
```
- **github.workflow**: 워크플로 이름입니다. (예: `independent-test`)  
- **github.actor**: 실행 사용자입니다. (예: `developer1`, `tester2`)

**설명:**  
각 사용자가 작업을 독립적으로 실행할 수 있도록 설정합니다.

- **워크플로 그룹 예시:**  
  - `independent-test-developer1`  
  - `independent-test-tester2`  

---

## **4. 주요 필드 정리**

| **필드 이름**                        | **설명**                                                                                       | **활용 예시**                                                                                   |
|--------------------------------------|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| **`github.workflow`**                | 워크플로 이름입니다.                                                                           | `ci-build`, `test-pipeline`                                                                    |
| **`github.head_ref`**                | PR의 헤드 브랜치 이름입니다.                                                                   | `feature/new-login`, `bugfix/typo-correction`                                                  |
| **`github.ref`**                     | 브랜치 또는 태그의 전체 참조 경로입니다.                                                      | `refs/heads/main`, `refs/heads/develop`, `refs/tags/v1.2.3`                                    |
| **`github.actor`**                   | 워크플로를 실행한 사용자입니다.                                                               | `alice`, `bob`                                                                                 |
| **`github.sha`**                     | 현재 커밋의 SHA입니다.                                                                         | `6a7b8c9d10e11f12`, `4f5e6d7a8b9c10d1`                                                         |
| **`github.event.pull_request.number`**| PR 번호입니다.                                                                                | `123`, `456`                                                                                   |
| **`github.event.workflow_run.id`**   | 워크플로 실행 시 부여되는 고유 ID입니다.                                                      | `1122334455`, `6677889900`                                                                     |
| **`github.event_name`**              | 트리거된 이벤트 이름입니다.                                                                   | `pull_request`, `push`, `workflow_dispatch`                                                    |
| **`github.repository`**              | 저장소 이름입니다.                                                                            | `my-org/my-repo`, `personal-account/project-repo`                                              |
| **`github.repository_owner`**        | 저장소 소유자 이름입니다.                                                                     | `my-org`, `personal-account`                                                                   |

---

## **5. 요약**

GitHub Actions에서 동시성 제어는 워크플로 실행을 체계적으로 관리하기 위한 중요한 설정입니다.  
브랜치(`github.head_ref`), 사용자(`github.actor`), PR 번호 등 다양한 기준으로 작업을 그룹화하여 중복 실행을 방지하고, 작업 간 독립성을 유지할 수 있습니다.

프로젝트의 요구 사항에 맞는 설정을 적용하면, 워크플로의 안정성과 효율성을 더욱 높일 수 있습니다.

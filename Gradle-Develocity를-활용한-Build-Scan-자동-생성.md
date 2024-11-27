
# **Gradle Develocity를 활용한 Build Scan 자동 생성**

이 GitHub Actions 워크플로우는 **Gradle Develocity 플러그인**을 활용하여 **안드로이드 프로젝트**의 CI/CD 파이프라인에서 **Build Scan**을 자동으로 생성하고 분석할 수 있도록 구성되었습니다. 이 워크플로우는 `main` 브랜치로 푸시될 때 실행되며, 필요 시 수동으로도 트리거할 수 있습니다.

## Build Scan이란?

Gradle Build Scan은 빌드 성능과 로그를 시각적으로 분석할 수 있는 도구입니다. 이를 통해 빌드 시간 최적화, 캐시 활용도 점검, 문제 해결을 간소화할 수 있습니다. 생성된 Build Scan 링크는 협업을 위한 데이터 공유에도 유용합니다.

## 무료와 유료의 차이점

Gradle Build Scan은 무료 버전과 유료 버전(Enterprise Edition)으로 나뉩니다. 주요 차이점은 아래와 같습니다:

- **무료 버전**: 기본적인 빌드 성능 분석, 로그 확인, 캐시 히트율 분석 등이 가능하며, Gradle 서버를 통해 데이터가 저장됩니다.
- **유료 버전**: 사용자 정의 데이터 추가, 세션 비교, 팀 협업을 위한 고급 기능, 자체 서버 호스팅 및 보안 관리 기능을 제공합니다.

**요약**:  
무료 버전은 개인이나 작은 팀에 적합하며, 유료 버전은 대규모 팀이나 기업 환경에서 활용하기 좋습니다.

---

## Build Scan과 `--profile`의 차이점

Gradle의 `--profile` 옵션은 HTML 형식의 빌드 보고서를 생성해 태스크 실행 시간, 초기화 및 구성 단계 시간을 로컬에서 빠르게 확인할 수 있는 기능입니다. 반면, Build Scan은 더 상세한 데이터를 제공하며 협업과 CI/CD 환경에서 효과적으로 활용할 수 있습니다.

| **기능**             | **Build Scan**                                | **`--profile`**                          |
|-----------------------|-----------------------------------------------|------------------------------------------|
| **보고서 형식**       | 웹 기반 대시보드                              | HTML 파일                                 |
| **데이터 저장 위치**  | Gradle 서버 (클라우드 기반)                   | 로컬 파일 시스템                          |
| **공유 가능성**       | URL로 간편하게 공유 가능                      | 로컬에서만 확인 가능                      |
| **제공 데이터**       | 로그, 파일 핑거프린트, 캐시 히트율 등 상세 정보 | 태스크 실행 시간, 초기화 및 구성 단계 시간 |

**요약**:  
- `--profile`은 로컬 환경에서 간단한 성능 데이터를 확인할 때 적합합니다.  
- Build Scan은 상세한 데이터를 제공하며, 협업과 CI/CD 환경에서 유용합니다.

---

### 활용 팁

- 로컬 분석: `./gradlew build --profile`  
- 협업 및 CI/CD: `./gradlew build --scan`  
- 두 옵션 동시 사용: `./gradlew build --profile --scan`


---

## **1. 전체 로직 (Workflow Logic)**

이 워크플로우는 하나의 잡으로 구성됩니다:

- **Generate Build Scan**: Gradle Build Scan을 생성하고, 생성된 URL을 GitHub Summary에 기록합니다.

---

## **2. Workflow Dispatch 및 이벤트 트리거 설정**

이 워크플로우는 `push` 이벤트와 수동 트리거를 지원합니다.

```yaml
on:
  push:
    branches:
      - 'main'  # main 브랜치로 푸시될 때 실행
  workflow_dispatch:
```

**설명**:

- **push**: `main` 브랜치에 변경 사항이 푸시되면 워크플로우가 실행됩니다.
- **workflow_dispatch**: 사용자가 워크플로우를 수동으로 트리거할 수 있도록 설정합니다.

---

## **3. 안드로이드 프로젝트 관련 Gradle Develocity 설정**

### **3.1 플러그인 추가**

`settings.gradle.kts` 파일에서 **Develocity** 플러그인을 추가하여 프로젝트 전역에서 Build Scan을 활성화합니다.

```kotlin
pluginManagement {
    plugins {
        id("com.gradle.develocity") version "3.18.2"
    }
}

plugins {
    id("com.gradle.develocity")
}
```

**설명**:

- `id("com.gradle.develocity")`: Gradle Develocity 플러그인을 추가합니다.
- `version "3.18.2"`: 현재 사용하는 Develocity 버전.

---

### **3.2 CI 환경 변수 설정**

CI 환경과 로컬 개발 환경을 구분하기 위해 `isCI` 변수를 설정합니다.

```kotlin
val isCI = !System.getenv("CI").isNullOrEmpty()
```

**설명**:

- **`isCI`**: 환경 변수 `CI`의 존재 여부로 CI 환경인지 판단합니다. CI 환경에서는 `isCI`가 `true`가 됩니다.

---

### **3.3 Build Scan 설정**

`develocity` 블록에서 Build Scan과 관련된 설정을 추가하고, `isCI` 변수를 활용하여 CI 환경에 따라 설정을 조정합니다.

```kotlin
develocity {
    buildScan {
        termsOfServiceUrl = "https://gradle.com/terms-of-service"
        termsOfServiceAgree = "yes"
        uploadInBackground.set(!isCI)
        capture.fileFingerprints.set(true)
    }
}
```

**설명**:

- **`termsOfServiceUrl`** 및 **`termsOfServiceAgree`**: Build Scan 사용 약관에 동의합니다.
- **`uploadInBackground.set(!isCI)`**: CI 환경에서는 Build Scan을 동기적으로 업로드하여 빌드 완료 후 즉시 결과를 확인할 수 있도록 합니다. 로컬 환경에서는 백그라운드 업로드를 활성화하여 빌드 시간을 단축합니다.
    - **CI 환경 (`isCI == true`)**: `uploadInBackground`가 `false`로 설정되어 동기 업로드됩니다.
    - **로컬 환경 (`isCI == false`)**: `uploadInBackground`가 `true`로 설정되어 비동기 업로드됩니다.
- **`capture.fileFingerprints.set(true)`**: 파일 핑거프린트를 캡처하여 Build Scan에서 파일 관련 데이터를 분석할 수 있도록 설정합니다.

---

### **3.4 빌드 캐시 설정**

CI 환경과 로컬 환경에 따라 빌드 캐시를 설정합니다.

```kotlin
buildCache {
    local {
        isEnabled = !isCI
        removeUnusedEntriesAfterDays = 30
    }
}
```

**설명**:

- **로컬 빌드 캐시 (`local`)**:
    - **`isEnabled = !isCI`**: CI 환경에서는 로컬 빌드 캐시를 비활성화하고, 로컬 환경에서는 활성화합니다.
        - **CI 환경 (`isCI == true`)**: `isEnabled`가 `false`로 설정되어 로컬 빌드 캐시를 사용하지 않습니다.
        - **로컬 환경 (`isCI == false`)**: `isEnabled`가 `true`로 설정되어 로컬 빌드 캐시를 사용합니다.
    - **`removeUnusedEntriesAfterDays = 30`**: 30일 동안 사용하지 않은 캐시 항목을 제거하여 디스크 공간을 효율적으로 관리합니다.

---

## **4. Generate Build Scan 잡**

이 잡은 Gradle Develocity를 활용하여 Build Scan을 생성하고, 결과 URL을 Summary에 기록합니다.

```yaml
jobs:
  Generate-Build-Scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read  # 소스 코드 읽기 권한
```

**설명**:

- **`runs-on`**: 잡이 실행될 환경을 지정합니다. 여기서는 `ubuntu-latest` 환경에서 실행됩니다.
- **`permissions`**: 작업 실행에 필요한 권한을 명시하여 보안을 강화합니다.  
  - **`contents: read`**: 소스 코드 체크아웃 권한을 제공합니다.

---

### **4.1 소스 코드 체크아웃**

```yaml
- name: Checkout Code
  uses: actions/checkout@v4.2.0
```

**설명**:

- **actions/checkout@v4.2.0**: 프로젝트 소스 코드를 현재 빌드 환경으로 가져옵니다. 이렇게 하면 이후 단계에서 소스 코드에 접근하여 빌드 작업을 수행할 수 있습니다.

---

### **4.2 Java 환경 설정**

Gradle 빌드를 위해 Java 환경을 설정합니다.

```yaml
- name: Set Up Java Environment
  uses: ./.github/actions/setup-java
```

**설명**:

- **./.github/actions/setup-java**: 이 커스텀 액션은 Android 빌드를 위한 JDK(Java Development Kit) 환경을 설정합니다. Gradle 빌드를 수행하는 데 필요한 Java 버전이 준비되며, JDK 설정 문제를 방지할 수 있습니다. 자세한 설정 내용은 [JDK 및 Gradle 설정](https://github.com/glossybigbro/android-actions-practice/wiki/JDK-%EB%B0%8F-Gradle-%EC%84%A4%EC%A0%95) 페이지에서 확인할 수 있습니다.

---

### **4.3 Build Scan 생성 및 URL 추출**

```yaml
- name: Generate Build Scan and Extract URL
  run: |
    OUTPUT=$(./gradlew build --scan)
    SCAN_URL=$(echo "$OUTPUT" | grep -o "https://gradle.com/s/.*")
    if [ -z "$SCAN_URL" ]; then
      echo "Error: Build Scan URL not found!"
      exit 1
    fi
    echo "### Build Scan Result" >> $GITHUB_STEP_SUMMARY
    echo "- [Build Scan URL]($SCAN_URL)" >> $GITHUB_STEP_SUMMARY
```

**설명**:

- **`run:`**: 아래의 명령어를 실행하여 Gradle 빌드를 수행하고, Build Scan URL을 추출합니다.
  - **`OUTPUT=$(./gradlew build --scan)`**: Gradle 빌드를 실행하고 `--scan` 옵션을 사용하여 Build Scan을 생성합니다. 빌드 결과가 `OUTPUT` 변수에 저장됩니다.
  - **`SCAN_URL=$(echo "$OUTPUT" | grep -o "https://gradle.com/s/.*")`**: 빌드 결과에서 Build Scan URL을 추출합니다. `grep` 명령어를 사용하여 Gradle 서버에서 제공하는 URL을 추출합니다.
  - **`if [ -z "$SCAN_URL" ]; then ...`**: 만약 Build Scan URL이 추출되지 않으면, 에러 메시지를 출력하고 워크플로우를 종료합니다.
  - **`echo "### Build Scan Result" >> $GITHUB_STEP_SUMMARY`**: `GITHUB_STEP_SUMMARY`에 Build Scan 결과를 기록합니다.
  - **`echo "- [Build Scan URL]($SCAN_URL)" >> $GITHUB_STEP_SUMMARY`**: 추출된 Build Scan URL을 Step Summary에 마크다운 형식으로 추가하여, 결과를 GitHub Actions UI에서 확인할 수 있도록 합니다.

---

## **5. 요약**

이 워크플로우는 **Gradle Develocity**를 사용해 **안드로이드 프로젝트**에서 Build Scan을 자동으로 생성하고 CI/CD 환경에서 빌드 데이터를 분석할 수 있도록 구성합니다. 특히, **`isCI` 변수를 활용하여** CI 환경과 로컬 환경에서의 설정을 구분함으로써 빌드 효율성과 성능을 최적화합니다.

- **CI 환경**:
    - Build Scan을 동기적으로 업로드하여 즉시 결과 확인 가능
    - 로컬 빌드 캐시 비활성화로 환경 간 캐시 불일치 방지
- **로컬 환경**:
    - Build Scan을 백그라운드로 업로드하여 빌드 시간 단축
    - 로컬 빌드 캐시 활성화로 빌드 속도 향상

> **Tip**: Gradle Develocity와 Build Scan의 자세한 설정 방법은 [Gradle Develocity 공식 문서](https://gradle.com/develocity)에서 확인할 수 있습니다.



# Setup JDK and Gradle

이 페이지에서는 **Custom Composite Action** 내에서 JDK와 Gradle을 설정하는 세부적인 과정과 전체 로직에 대해 설명합니다. 각각의 설정이 왜 필요한지, 어떤 결과를 얻을 수 있는지까지 상세히 다룹니다.

---

## 1. 전체 로직 (Composite Action)

```yaml
name: "Setup JDK and Gradle"
description: "Sets up JDK and Gradle with validation and caching."

inputs:
  java-version:
    description: "Java version to use. Default is 17."
    default: "17"

runs:
  using: "composite"
  steps:
    # 1. 최신 JDK 설정
    - name: Set up JDK ${{ inputs.java-version }}
      uses: actions/setup-java@v4.4.0
      with:
        distribution: temurin
        java-version: ${{ inputs.java-version }}

    # 2. Gradle 캐시 유효성 검사 및 정리 포함한 Gradle 설정
    - name: Setup Gradle with Wrapper Validation and Cache Cleanup
      uses: gradle/actions/setup-gradle@v3
      with:
        validate-wrappers: true
        gradle-home-cache-cleanup: true

    # 3. Gradle 속성 설정
    - name: Configure CI Gradle Properties
      run: |
        mkdir -p ~/.gradle
        cp .github/ci-gradle.properties ~/.gradle/gradle.properties
```

---

## 2. JDK 설정 (Setup Java)

첫 번째 단계에서는 **JDK(Java Development Kit)**를 설치합니다. JDK는 Java 프로젝트를 빌드하고 실행하는 데 필요한 필수 도구로, CI 환경에서 올바르게 설정되어야 합니다. 이 단계에서는 `setup-java@v4.4.0` 액션을 사용하여 JDK를 설치합니다.

```yaml
- name: Set up JDK ${{ inputs.java-version }}
  uses: actions/setup-java@v4.4.0
  with:
    distribution: temurin
    java-version: ${{ inputs.java-version }}
```

### 세부 설명:
- **`uses: actions/setup-java@v4.4.0`**: GitHub에서 제공하는 `setup-java` 액션을 사용하여 JDK를 설치합니다. 이 액션은 다양한 배포판과 버전의 JDK를 설치할 수 있습니다.

- **`with:`**: 이 액션에 전달할 설정값입니다.
  - **`distribution: temurin`**: 사용할 JDK 배포판을 지정합니다. `temurin`은 안정적이고 널리 사용되는 OpenJDK 배포판입니다. 필요에 따라 `zulu`, `adopt` 등 다른 배포판을 선택할 수도 있습니다.
  - **`java-version: ${{ inputs.java-version }}`**: 설치할 JDK 버전을 지정합니다. 여기서는 사용자 입력값을 사용해 동적으로 설정할 수 있으며, 기본값은 Java 17로 설정됩니다.

### 왜 필요한가?
JDK는 Java 애플리케이션을 빌드하고 실행하는 데 필수적입니다. 특히 Android 프로젝트는 특정 버전의 JDK와 호환되기 때문에, 이 단계에서 정확한 버전을 설정하는 것이 매우 중요합니다. CI/CD 환경에서는 다양한 배포판과 버전의 JDK가 필요할 수 있으며, 이 설정을 통해 이를 손쉽게 관리할 수 있습니다.

---

## 3. Gradle 설정 (Setup Gradle)

두 번째 단계에서는 **Gradle**을 설정합니다. Gradle은 Java 및 Android 프로젝트에서 널리 사용되는 빌드 도구로, 빌드 프로세스를 자동화하고 효율적으로 관리할 수 있습니다. 이 단계에서는 `setup-gradle@v3` 액션을 사용하여 Gradle 환경을 설정하고, 캐시를 사용하여 빌드 성능을 최적화합니다.

```yaml
- name: Setup Gradle with Wrapper Validation and Cache Cleanup
  uses: gradle/actions/setup-gradle@v3
  with:
    validate-wrappers: true
    gradle-home-cache-cleanup: true
```

### 세부 설명:
- **`uses: gradle/actions/setup-gradle@v3`**: `setup-gradle` 액션을 사용하여 Gradle 환경을 설정합니다.

- **`with:`**: 이 액션에 전달할 설정값입니다.
  - **`validate-wrappers: true`**: Gradle Wrapper가 프로젝트에 올바르게 설정되었는지 검증합니다. Gradle Wrapper는 프로젝트의 일관성을 유지하는 데 매우 중요합니다. 프로젝트에서 사용하는 Gradle 버전을 고정하여, 다양한 개발 환경에서도 동일한 버전을 사용하게 합니다. 이 옵션을 활성화하면 CI 환경에서 Wrapper를 검증하여 빌드 실패를 방지할 수 있습니다.
  - **`gradle-home-cache-cleanup: true`**: Gradle 캐시 디렉터리를 정리하여 빌드 성능을 최적화합니다. CI 환경에서 빌드를 반복적으로 수행하면 캐시가 과도하게 쌓일 수 있으며, 이를 정리하여 빌드 속도를 유지하는 것이 중요합니다.

### 왜 필요한가?
Gradle 설정은 빌드 프로세스를 자동화하고 효율적으로 수행하는 데 핵심적인 역할을 합니다. 캐시를 활용하면 빌드 속도를 크게 향상시킬 수 있으며, Gradle Wrapper를 검증하여 빌드 환경이 일관되게 유지됩니다. 이를 통해 빌드 오류를 방지하고, 모든 개발자가 동일한 환경에서 빌드를 수행할 수 있게 합니다.

---

## 4. Gradle 속성 설정 (CI용)

세 번째 단계에서는 **CI 환경에 맞춘 Gradle 속성**을 설정합니다. 이 단계는 Gradle의 속성 파일을 복사하여 CI 환경에 최적화된 설정을 적용하는 과정입니다.

```yaml
- name: Configure CI Gradle Properties
  shell: bash
  run: |
    mkdir -p ~/.gradle
    cp .github/ci-gradle.properties ~/.gradle/gradle.properties
```

### 세부 설명:
- **`run: |`**: 여러 줄의 명령어를 실행할 때 사용하는 구문입니다.
  - **`mkdir -p ~/.gradle`**: `~/.gradle` 디렉터리를 생성합니다. `-p` 옵션은 디렉터리가 이미 존재하는 경우에도 오류를 발생시키지 않도록 합니다.
  - **`cp .github/ci-gradle.properties ~/.gradle/gradle.properties`**: 프로젝트의 `.github/ci-gradle.properties` 파일을 CI 환경에서 사용할 수 있도록 Gradle 디렉터리로 복사합니다. 이 파일에는 빌드 성능을 최적화하는 데 필요한 설정 값들이 정의되어 있습니다.

### 왜 필요한가?
Gradle 속성 파일은 빌드 과정에서 다양한 설정을 제어하는 중요한 파일입니다. 이 설정을 통해 CI 환경에서 Gradle 빌드가 더욱 효율적으로 이루어지며, 성능을 최적화할 수 있습니다. 특히 대규모 프로젝트에서는 CI 환경에 맞춘 속성 설정이 빌드 시간 단축과 오류 최소화에 큰 도움이 됩니다.

---

## 결론

이 **Setup JDK and Gradle** 액션은 **JDK 설치**, **Gradle 설정** 및 **속성 설정**을 통해 CI/CD 환경에서 안정적이고 빠른 빌드를 가능하게 합니다. 이를 통해 모든 개발자가 동일한 빌드 환경을 사용할 수 있으며, 빌드 시간 단축과 빌드 오류 방지를 기대할 수 있습니다.

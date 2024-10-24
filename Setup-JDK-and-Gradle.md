
# Setup JDK and Gradle

***Custom Composite Action***을 사용해 JDK와 Gradle을 설정하는 방법을 정리했어요. 

각각의 설정이 어떤 역할을 하는지 간단히 설명합니다.

---

## 1. 전체 로직 (Composite Action)

```yaml
name: "Setup jdk and gradle"
description: "Setup jdk and gradle with validation and caching."

inputs:
  java-version:
    description: "Java version to use. Default is 17."
    default: "17"

runs:
  using: "composite"
  steps:
    # 최신 버전의 JDK 설정
    - name: Setup jdk ${{ inputs.java-version }}
      uses: actions/setup-java@v4.4.0
      with:
        distribution: temurin
        java-version: ${{ inputs.java-version }}

    # Gradle 래퍼 유효성 검사 및 캐시 정리 포함한 Gradle 설정
    - name: Setup gradle with wrapper validation and cache cleanup
      uses: gradle/actions/setup-gradle@v3
      with:
        validate-wrappers: true
        gradle-home-cache-cleanup: true

    # CI용 Gradle 속성 설정
    - name: Configure ci gradle properties
      shell: bash
      run: |
        mkdir -p ~/.gradle
        cp .github/ci-gradle.properties ~/.gradle/gradle.properties
```

---

## 2. JDK 설정 (Setup Java)

첫 번째 단계에서는 **JDK**를 자동으로 설정해요. JDK는 Java 프로젝트를 빌드하고 실행할 때 필수 도구라서, CI 환경에서도 정확히 설정해야 해요. 여기서는 `setup-java@v4.4.0` 액션을 사용해 JDK를 설치해요.

```yaml
- name: Setup jdk ${{ inputs.java-version }}
  uses: actions/setup-java@v4.4.0
  with:
    distribution: temurin
    java-version: ${{ inputs.java-version }}
```

### 설명:
- **`actions/setup-java@v4.4.0`**: GitHub에서 제공하는 JDK 설정 액션이에요. 다양한 버전과 배포판을 지원해요.
- **`distribution: temurin`**: 안정적이고 많이 사용되는 Temurin 배포판을 선택했어요.
- **`java-version: ${{ inputs.java-version }}`**: JDK 버전을 설정하는 옵션이에요. 기본값은 17이지만 필요에 따라 다른 버전으로 설정할 수 있어요.

---

## 3. Gradle 설정 (Setup Gradle)

두 번째 단계에서는 **Gradle**을 설정해요. Gradle은 Java와 Android 프로젝트에서 빌드 도구로 자주 쓰여서, 설정을 통해 빌드 프로세스를 자동화할 수 있어요. 여기서는 `setup-gradle@v3` 액션을 사용해 Gradle 환경을 설정하고, 캐시도 관리해요.

```yaml
- name: Setup gradle with wrapper validation and cache cleanup
  uses: gradle/actions/setup-gradle@v3
  with:
    validate-wrappers: true
    gradle-home-cache-cleanup: true
```

### 설명:
- **`gradle/actions/setup-gradle@v3`**: Gradle 설정을 자동화하는 액션이에요.
- **`validate-wrappers: true`**: Gradle Wrapper가 제대로 설정되어 있는지 확인해요.
- **`gradle-home-cache-cleanup: true`**: Gradle 캐시를 정리해 불필요한 캐시가 쌓이는 걸 방지해요.

---

## 4. Gradle 속성 설정 (CI 환경)

세 번째 단계에서는 **CI 환경에 맞는 Gradle 속성**을 설정해요. 이 속성 파일을 CI 환경에서 사용하도록 복사해요.

```yaml
- name: Configure ci gradle properties
  shell: bash
  run: |
    mkdir -p ~/.gradle
    cp .github/ci-gradle.properties ~/.gradle/gradle.properties
```

### 설명:
- **`shell: bash`**: 명령어가 Bash 셸에서 실행되도록 명시해요. Composite Action에서는 기본적으로 셸을 자동으로 지정하지 않아서, 명확히 `bash`를 지정해야 해요. 특히, 여러 줄의 명령어를 실행할 때 일관된 실행 환경을 보장해줘요.
- **`mkdir -p ~/.gradle`**: Gradle 설정 파일을 저장할 디렉토리를 만들어줘요.
- **`cp .github/ci-gradle.properties ~/.gradle/gradle.properties`**: CI 환경에서도 Gradle 설정 파일을 사용하도록 복사해요.

### 왜 `shell: bash`가 필요한가요?
일반적인 GitHub Actions에서는 run 명령어가 기본적으로 bash 셸에서 실행되기 때문에 셸을 따로 지정할 필요가 없어요. 하지만 Composite Actions는 기본적으로 셸을 제공하지 않아요. 그래서 run 명령어를 사용할 때 **반드시 shell: bash**를 명시적으로 지정해줘야 해요. 이렇게 해야 명령어가 일관된 환경에서 실행되고, 운영체제에 따라 달라지는 동작을 방지할 수 있어요.

이렇게 bash 셸을 지정해두면 예상치 못한 오류를 예방하고, 모든 플랫폼에서 동일하게 명령어를 실행할 수 있게 돼요.

---

이 페이지에서는 JDK와 Gradle 설정을 통해 CI 환경을 최적화하는 방법을 정리했어요. 추가로 알게 되는 내용이 있으면 계속 업데이트할게요! 😊

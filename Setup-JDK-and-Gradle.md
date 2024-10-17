
# Setup JDK and Gradle

이 페이지에서는 **Custom Composite Action**을 사용해 JDK와 Gradle을 설정하는 방법을 설명해요. 각각의 설정이 왜 필요한지, 그리고 어떤 효과가 있는지 자세히 알아보죠.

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

첫 번째 단계에서는 **JDK**를 자동으로 설정해요. JDK는 Java 프로젝트를 빌드하고 실행할 때 꼭 필요한 도구라서 CI 환경에서도 정확히 설정해주는 게 중요하죠. 여기서는 `setup-java@v4.4.0` 액션을 사용해 JDK를 설치합니다.

```yaml
- name: Set up JDK ${{ inputs.java-version }}
  uses: actions/setup-java@v4.4.0
  with:
    distribution: temurin
    java-version: ${{ inputs.java-version }}
```

### 설명:
- **`uses: actions/setup-java@v4.4.0`**: 이 액션은 GitHub에서 제공하는 공식 액션으로, JDK를 자동으로 설치해줘요. 다양한 배포판과 버전을 지원하니까, 필요에 맞게 선택할 수 있어요.
- **`with:`**: 여기서는 설정할 값들을 넣어줘요.
  - **`distribution: temurin`**: Temurin 배포판은 안정적이고 많이 사용되는 JDK예요. 물론 다른 배포판도 선택할 수 있답니다.
  - **`java-version: ${{ inputs.java-version }}`**: 이 값은 JDK 버전을 설정하는 거예요. 기본값은 Java 17이지만, 프로젝트에 맞게 다른 버전을 사용할 수도 있어요.

### 왜 필요할까요?
JDK는 Java 애플리케이션을 만들고 실행하는 데 반드시 필요해요. 특히 Android 프로젝트는 JDK와 잘 맞는 버전이 중요하죠. CI/CD 환경에서 JDK를 정확하게 설정하면 개발과 빌드 과정에서 일관성을 유지할 수 있어요.

---

## 3. Gradle 설정 (Setup Gradle)

두 번째 단계에서는 **Gradle**을 설정해요. Gradle은 Java와 Android 프로젝트에서 자주 사용되는 빌드 도구라서, 이걸 설정해주면 빌드 프로세스를 자동화할 수 있어요. 여기서는 `setup-gradle@v3` 액션을 사용해 Gradle 환경을 설정하고, 캐시도 관리합니다.

```yaml
- name: Setup Gradle with Wrapper Validation and Cache Cleanup
  uses: gradle/actions/setup-gradle@v3
  with:
    validate-wrappers: true
    gradle-home-cache-cleanup: true
```

### 설명:
- **`uses: gradle/actions/setup-gradle@v3`**: Gradle 설정을 자동화하는 액션이에요.
- **`with:`**: 설정 값을 넣어줘요.
  - **`validate-wrappers: true`**: Gradle Wrapper가 제대로 설정되어 있는지 검증해줘요. 프로젝트에 맞는 Gradle 버전을 사용하고 있는지 확인할 수 있어요.
  - **`gradle-home-cache-cleanup: true`**: Gradle 캐시를 정리해서 빌드 속도를 최적화해요. 불필요한 캐시가 쌓이면 빌드가 느려질 수 있는데, 이 설정으로 관리할 수 있어요.

### 왜 필요할까요?
Gradle은 빌드 과정을 자동화하는 데 핵심적인 역할을 해요. 특히 캐시를 잘 관리하면 빌드 속도가 빨라져서 작업을 더 효율적으로 할 수 있답니다.

---

## 4. Gradle 속성 설정 (CI 환경)

세 번째 단계에서는 **CI 환경에 맞는 Gradle 속성**을 설정해요. 이 속성 파일을 CI 환경에서 사용하도록 복사해줍니다.

```yaml
- name: Configure CI Gradle Properties
  run: |
    mkdir -p ~/.gradle
    cp .github/ci-gradle.properties ~/.gradle/gradle.properties
```

### 설명:
- **`run: |`**: 여러 줄의 명령어를 실행할 수 있는 구문이에요.
  - **`mkdir -p ~/.gradle`**: Gradle 설정 파일을 저장할 디렉토리를 만들어줘요.
  - **`cp .github/ci-gradle.properties ~/.gradle/gradle.properties`**: Gradle 속성 파일을 복사해서 CI 환경에서도 사용할 수 있게 해줍니다.

### 왜 필요할까요?
Gradle 속성 파일은 빌드 환경을 조정할 수 있는 중요한 파일이에요. 이 파일을 통해 CI 환경에서도 빌드 성능을 최적화할 수 있어요. 대규모 프로젝트일수록 이런 설정이 빌드 시간을 줄여줄 수 있어요.

---

## 결론

이 **Setup JDK and Gradle** 액션은 **JDK 설치**, **Gradle 설정**, 그리고 **속성 설정**을 통해 CI/CD 환경에서 안정적인 빌드를 가능하게 해줘요. 이를 통해 모든 개발자가 동일한 환경에서 일관된 빌드를 실행할 수 있고, 빌드 시간도 단축할 수 있답니다.

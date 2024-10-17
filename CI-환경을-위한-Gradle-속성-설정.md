
## CI 환경을 위한 Gradle 속성 설정

이 설정들은 **Setup JDK and Gradle** 액션의 일부로, CI 빌드 파이프라인에서 사용됩니다. 

이 설정들은 Gradle 빌드를 최적화하고, 안정적인 성능을 보장하는 데 중요한 역할을 합니다. 

설정된 내용은 `ci-gradle.properties` 파일에 저장되며, 이 파일은 CI 환경에서 Gradle 설정을 불러와 빌드를 최적화합니다.

---

### Gradle 설정

```properties
# Gradle 데몬 비활성화: CI 환경에서는 새로운 JVM 프로세스를 사용해 빌드를 더 안정적으로 진행합니다.
org.gradle.daemon=false

# 여러 작업을 동시에 실행해서 빌드 속도를 높입니다.
org.gradle.parallel=true

# JVM 힙 메모리 크기를 설정해서, 빌드 중 메모리 부족 문제를 방지합니다.
org.gradle.jvmargs=-Xmx6144m

# 병렬로 실행되는 작업자 수를 제한해서 리소스를 효율적으로 사용합니다.
org.gradle.workers.max=2

# 빌드 캐시를 활성화해 이전 빌드 결과를 재사용할 수 있습니다. (캐시 설정 필요)
# org.gradle.caching=true  # 캐시를 사용하려면 이 줄의 주석을 해제하고, 추가 설정이 필요합니다.
```

### 왜 사용하나요?

- **`org.gradle.daemon=false`**: CI 환경에서는 매번 새로운 JVM 프로세스를 시작하는 것이 일반적입니다. 이 설정을 통해 빌드 과정에서 예측 가능한 성능을 유지할 수 있어요.
- **`org.gradle.parallel=true`**: 여러 작업을 병렬로 처리하여 빌드 시간을 줄여주는 역할을 합니다.
- **`org.gradle.jvmargs=-Xmx6144m`**: 빌드할 때 사용할 메모리 크기를 설정해 메모리 부족 문제를 방지합니다.
- **`org.gradle.workers.max=2`**: 병렬로 실행되는 작업자 수를 제한하여 시스템 리소스를 적절히 관리합니다.
- **`org.gradle.caching=true`**: 이 설정을 활성화하려면 추가적인 캐시 구성이 필요합니다. 캐시를 활성화하면 이전 빌드 결과를 재사용하여 중복 작업을 줄이고 빌드 속도를 높일 수 있습니다.

### 캐시 활성화 설정

Gradle 캐시를 사용하려면 아래와 같은 설정이 필요합니다:

1. **CI 도구에서 Gradle 캐시 활성화**: GitHub Actions와 같은 CI 도구에서는 Gradle 캐시를 설정해 줄 수 있습니다. Gradle 캐시를 사용하려면 CI 설정 파일에서 캐시 경로를 지정해줘야 합니다.
2. **build.gradle 파일에서 추가 설정**: 필요한 경우 `build.gradle` 파일에서도 캐시 관련 설정을 추가할 수 있습니다.

---

### Kotlin 컴파일러 설정 (CI 환경)

```properties
# 증분 컴파일을 비활성화하고, 모든 코드를 다시 빌드해요.
kotlin.incremental=false

# Kotlin 컴파일러를 Gradle과 동일한 프로세스에서 실행해 빌드 성능을 향상시킵니다.
kotlin.compiler.execution.strategy=in-process

# 모든 경고를 에러로 처리해 코드 품질을 엄격하게 관리합니다.
warningsAsErrors=true
```

### 왜 사용하나요?

- **`kotlin.incremental=false`**: 증분 빌드를 끄고 전체 코드를 빌드하여 CI 환경에서 더 안정적인 결과를 얻을 수 있어요.
- **`kotlin.compiler.execution.strategy=in-process`**: Kotlin 컴파일러가 Gradle과 같은 프로세스에서 실행되면 성능을 높입니다.
- **`warningsAsErrors=true`**: 모든 경고를 에러로 처리하여 코드 품질을 더욱 철저히 관리할 수 있습니다.

---

### 이 설정들을 사용하는 위치

이 설정들은 **CI 환경에서 Gradle 빌드를 실행하기 전에** 적용됩니다. Gradle 빌드 파이프라인에서 `ci-gradle.properties` 파일을 CI 서버에 복사하고, Gradle과 Kotlin 빌드에 적용하는 과정입니다.

```yaml
- name: Configure CI Gradle Properties
  run: |
    mkdir -p ~/.gradle
    cp .github/ci-gradle.properties ~/.gradle/gradle.properties
```

이 과정을 통해 설정된 내용이 자동으로 적용되어, CI 빌드에서 최적의 성능을 발휘할 수 있도록 도와줍니다. 자세한 내용은 [Setup JDK and Gradle](https://github.com/glossybigbro/android-actions-practice/wiki/Setup-JDK-and-Gradle) 페이지에서 확인하세요.

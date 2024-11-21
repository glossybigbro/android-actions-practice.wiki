
# CI 환경을 위한 Gradle 속성 설정

이 설정은 CI 빌드 파이프라인에서 사용하는 **Setup JDK and Gradle** 액션의 일부로, Gradle 빌드를 최적화하고 안정적인 성능을 보장하는 설정들을 설명합니다. 이 설정들은 `ci-gradle.properties` 파일에 저장되며, 빌드 전 CI 환경에서 자동으로 적용됩니다.

---

## 1. Gradle 설정

### 주요 설정

```properties
# Gradle 데몬 비활성화: 새로운 JVM 프로세스를 사용해 안정적인 빌드를 보장합니다.
org.gradle.daemon=false

# 병렬 작업 실행: 빌드 속도를 높입니다.
org.gradle.parallel=true

# JVM 힙 메모리 크기 설정: 메모리 부족 문제를 방지합니다.
org.gradle.jvmargs=-Xmx6144m

# 병렬 작업자 수 제한: 리소스를 효율적으로 사용합니다.
org.gradle.workers.max=2

# 빌드 캐시 활성화: 이전 빌드 결과를 재사용하여 속도를 높입니다.
org.gradle.caching=true
```

### 설정 이유

1. **`org.gradle.daemon=false`**  
   - CI 환경에서는 Gradle 데몬을 비활성화하여 매번 새 JVM 프로세스를 시작합니다. 이는 예측 가능한 성능과 안정성을 제공합니다.

2. **`org.gradle.parallel=true`**  
   - 태스크를 병렬로 실행하여 빌드 시간을 단축합니다.

3. **`org.gradle.jvmargs=-Xmx6144m`**  
   - JVM 메모리 크기를 설정하여 대규모 빌드에서 메모리 부족 문제를 방지합니다. CI 환경에 따라 메모리 크기를 조정할 수 있습니다.

4. **`org.gradle.workers.max=2`**  
   - 병렬로 실행되는 작업자 수를 제한하여 리소스 사용량을 제어합니다. 사용 가능한 CPU 코어 수에 따라 이 값을 조정할 수 있습니다.

5. **`org.gradle.caching=true`**  
   - 이전 빌드 결과를 재사용하여 중복 작업을 줄이고 빌드 속도를 개선합니다. 캐시 활성화 시 추가적인 Gradle 캐시 설정이 필요합니다.

---

## 2. Kotlin 컴파일러 설정

### 주요 설정

```properties
# 증분 컴파일 비활성화: 모든 코드를 새로 빌드해 안정성을 보장합니다.
kotlin.incremental=false

# Gradle 프로세스 내에서 Kotlin 컴파일러 실행: 성능 최적화.
kotlin.compiler.execution.strategy=in-process

# 모든 경고를 에러로 처리: 코드 품질 관리 강화.
warningsAsErrors=true
```

### 설정 이유

1. **`kotlin.incremental=false`**  
   - 증분 컴파일 대신 전체 컴파일을 실행하여 CI 환경에서의 안정성을 높입니다.

2. **`kotlin.compiler.execution.strategy=in-process`**  
   - Kotlin 컴파일러를 Gradle과 동일한 프로세스에서 실행하여 메모리 사용량을 절감하고 성능을 향상시킵니다.

3. **`warningsAsErrors=true`**  
   - 모든 경고를 에러로 처리해 코드 품질을 엄격히 관리합니다.

---

## 3. CI 환경에서의 설정 적용

CI 환경에서 이 설정들을 적용하려면 Gradle 속성을 빌드 전에 `.gradle/gradle.properties`로 복사해야 합니다.

### GitHub Actions 설정

```yaml
- name: Configure CI Gradle Properties
  run: |
    mkdir -p ~/.gradle
    cp .github/ci-gradle.properties ~/.gradle/gradle.properties
```

위 설정은 `ci-gradle.properties`의 내용을 CI 빌드 파이프라인에서 사용할 수 있도록 준비합니다.

---

## 4. 확장 가능한 최적화 아이디어

### 4.1 Gradle 캐싱 활성화
Gradle 캐시를 완전히 활용하려면 `gradle.properties` 파일 외에 추가 설정이 필요합니다. 예를 들어, 캐시된 파일을 복원하거나 무효화 규칙을 정의해야 합니다. 자세한 내용은 [Gradle 캐싱 가이드](https://docs.gradle.org/current/userguide/build_cache.html)를 참조하세요.

### 4.2 에러 처리 강화
빌드 중 `OutOfMemoryError`와 같은 에러를 방지하려면 메타 공간 크기(`MaxMetaspaceSize`)를 조정하거나 힙 메모리 크기를 늘릴 수 있습니다.

**예시**:
```properties
org.gradle.jvmargs=-Xmx8192m -XX:MaxMetaspaceSize=512m
```

### 4.3 병렬 작업 동적 조정
CI 환경에서 CPU 코어 수를 기반으로 `org.gradle.workers.max`를 동적으로 설정하면 리소스 활용을 최적화할 수 있습니다.

---

이 문서를 통해 CI 빌드 환경에서 Gradle 속성 설정을 효과적으로 구성할 수 있습니다. 자세한 내용은 [Setup JDK and Gradle](https://github.com/glossybigbro/android-actions-practice/wiki/Setup-JDK-and-Gradle)에서 확인하세요. 😊

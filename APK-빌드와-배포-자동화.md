# APK 빌드와 배포 자동화

이 GitHub Actions 워크플로는 안드로이드 프로젝트에서 두 가지 빌드 타입(Release, Debug)으로 APK 파일을 빌드하고, 빌드된 파일들을 각각 ZIP 파일로 압축한 후 GitHub에 업로드하는 과정을 자동화합니다.

---

## 1. 전체 로직 (Workflow Logic)

이 워크플로는 두 개의 잡으로 구성됩니다:
1. **build_apks**: 두 가지 빌드 타입(Release, Debug)으로 APK 파일을 빌드한 후 각각의 경로와 관련 정보를 설정하고 ZIP 파일로 압축하여 업로드합니다.
2. **zip_apks**: 빌드된 APK 파일을 다운로드한 후, 이를 다시 ZIP 파일로 압축하고 최종적으로 GitHub에 업로드합니다.

---

## 2. build_apks 잡 (APK 빌드 및 경로 설정)
이 잡에서는 두 가지 빌드 타입(Release, Debug)으로 APK 파일을 빌드한 후, 각각의 빌드 파일을 ZIP으로 압축하여 업로드합니다.

```yaml
jobs:
  build_apks:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        gradle_command: [ ":app:assembleRelease", ":app:assembleDebug" ]
    outputs:
      release_artifact_name: ${{ steps.set_artifact_name.outputs.release_artifact_name }}
      debug_artifact_name: ${{ steps.set_artifact_name.outputs.debug_artifact_name }}
    permissions:
      contents: read
      actions: write
```

**설명**:
- **runs-on**: 잡이 실행될 환경을 지정합니다. 여기서는 `ubuntu-latest` 환경에서 실행됩니다.
- **strategy.matrix**: 매트릭스 전략을 사용해 `assembleRelease`와 `assembleDebug` 빌드를 병렬로 실행합니다. 이렇게 하면 빌드 시간을 단축할 수 있습니다.
- **outputs**: 빌드 완료 후 각각의 APK 파일 이름을 외부에서 참조할 수 있도록 설정합니다. `release_artifact_name`과 `debug_artifact_name`은 다음 잡에서 참조됩니다.
- **permissions**: 소스 코드를 체크아웃하고 빌드 결과를 업로드할 수 있는 권한을 명시적으로 설정해 보안을 강화합니다.

---

### 2.1 소스 코드 체크아웃 (Checkout Code)
```yaml
- name: Checkout code
  uses: actions/checkout@v4.2.0
```

**설명**:
- **actions/checkout@v4.2.0**: GitHub에서 제공하는 액션으로, 소스 코드를 현재 빌드 환경으로 체크아웃합니다. 프로젝트 파일이 준비된 상태에서 이후 빌드 작업이 진행됩니다.

---

### 2.2 Java 환경 설정 (Set up Java Environment)
```yaml
- name: Set up java environment
  uses: ./.github/actions/setup-java
```

**설명**:
- **./.github/actions/setup-java**: 이 커스텀 액션은 안드로이드 빌드를 위한 Java(JDK) 환경을 설정합니다. Gradle 빌드에 필수적인 Java 버전이 설정되며, JDK 관련 문제를 방지할 수 있습니다.
- **추가 설명**: 이 설정에 대한 자세한 로직과 내용은 [JDK 및 Gradle 설정](https://github.com/glossybigbro/android-actions-practice/wiki/JDK-%EB%B0%8F-Gradle-%EC%84%A4%EC%A0%95) 페이지에서 확인할 수 있습니다.

---

### 2.3 APK 빌드 (Build APK)
```yaml
- name: Build apk
  run: ./gradlew ${{ matrix.gradle_command }}
```

**설명**:
- **./gradlew ${{ matrix.gradle_command }}**: Gradle Wrapper를 사용해 `assembleRelease`와 `assembleDebug` 명령어를 실행하여 APK 파일을 빌드합니다. `matrix.gradle_command`에 의해 두 가지 빌드 명령어가 병렬로 실행됩니다.

---

### 2.4 APK 파일 경로 확인 및 저장 (Retrieve APK Paths)
```yaml
- name: Retrieve apk paths
  id: apk
  run: |
    BUILD_MODE=$(if [[ "${{ matrix.gradle_command }}" == *"Release" ]]; then echo "release"; else echo "debug"; fi)
    echo "BUILD_MODE=$BUILD_MODE" >> $GITHUB_ENV
    APK_FILES=$(find ./app/build/outputs/apk/ -name "*$BUILD_MODE*.apk")
    if [ -z "$APK_FILES" ]; then
      echo "No APK files found for $BUILD_MODE!"
      exit 1
    fi
    echo "Found APK files: $APK_FILES"
    echo "APK_PATHS_$BUILD_MODE<<EOF" >> $GITHUB_OUTPUT
    echo "$APK_FILES" >> $GITHUB_OUTPUT
    echo "EOF" >> $GITHUB_OUTPUT
```

**설명**:
- **BUILD_MODE**: 현재 빌드가 Release인지 Debug인지를 확인하여 `BUILD_MODE` 변수에 저장합니다. 이 변수를 통해 후속 작업에서 빌드 타입에 따라 다른 처리를 할 수 있습니다.
- **find**: `find` 명령어로 APK 파일을 검색합니다. `BUILD_MODE`에 따라 Release 또는 Debug APK 파일을 찾아 `APK_FILES` 변수에 저장합니다.
- **if [ -z "$APK_FILES" ]**: APK 파일이 없을 경우 오류 메시지를 출력하고 스크립트를 종료합니다.
- **echo**: 찾은 APK 파일 경로를 출력하고 `GITHUB_OUTPUT`에 저장하여 후속 스텝에서 참조할 수 있도록 설정합니다.

---

### 2.5 아티팩트 이름 설정 (Set Artifact Name)
```yaml
- name: Set artifact name
  id: set_artifact_name
  run: |
    DATE=$(TZ="Asia/Seoul" date +"%Y%m%d-%I%M%S%p")
    BUILD_MODE=${{ env.BUILD_MODE }}
    ARTIFACT_NAME="apks-${BUILD_MODE}-${DATE}"
    echo "ARTIFACT_NAME=$ARTIFACT_NAME" >> $GITHUB_ENV
    echo "${BUILD_MODE^^}_ARTIFACT_NAME=$ARTIFACT_NAME" >> $GITHUB_OUTPUT
```

**설명**:
- **DATE**: `TZ="Asia/Seoul"` 설정을 통해 한국 시간에 맞춰 현재 날짜와 시간을 설정하고 `DATE` 변수에 저장합니다.
- **ARTIFACT_NAME**: `BUILD_MODE`와 날짜 정보를 포함한 고유한 ZIP 파일 이름을 생성해 `ARTIFACT_NAME` 변수에 저장합니다. 이를 통해 파일 이름이 중복되지 않도록 합니다.
- **echo**: 아티팩트 이름을 `GITHUB_ENV`와 `GITHUB_OUTPUT`에 저장하여 후속 스텝에서 참조할 수 있도록 합니다.

---

### 2.6 APK 파일 압축 및 업로드 (Zip and Upload APK Files)
```yaml
- name: Zip and upload apk files
  run: |
    mkdir -p apks
    BUILD_MODE=${{ env.BUILD_MODE }}
    ARTIFACT_NAME="${{ env.ARTIFACT_NAME }}"
    if [[ "$BUILD_MODE" == "release" ]]; then
      APK_PATHS="${{ steps.apk.outputs.APK_PATHS_release }}"
    else
      APK_PATHS="${{ steps.apk.outputs.APK_PATHS_debug }}"
    fi
    cp $APK_PATHS apks/
    zip -j "$GITHUB_WORKSPACE/$ARTIFACT_NAME.zip" apks/*.apk
    echo "ZIP_NAME=$GITHUB_WORKSPACE/$ARTIFACT_NAME.zip" >> $GITHUB_ENV
```

**설명**:
- **mkdir -p apks**: APK 파일을 저장할 디렉터리를 생성합니다. `-p` 옵션은 디렉터리가 이미 존재할 경우에도 오류 없이 진행됩니다.
- **cp**: `cp` 명령어로 APK 파일을 `apks/` 디렉터리로 복사합니다.
- **zip -j**: `zip` 명령어를 통해 `apks/` 디렉터리 내의 모든 APK 파일을 압축하여 ZIP 파일을 생성합니다. `-j` 옵션을 통해 디렉터리 구조 없이 파일만 압축합니다.
- **echo**: 생성된 ZIP 파일 경로를 환경 변수로 저장하여 후속 스텝에서 참조할 수 있도록 합니다.

---

### 2.7 ZIP 파일 업로드 (Upload APK ZIP to GitHub Artifact)
```yaml
- name: Upload apk zip to github artifact
  uses: actions/upload-artifact@v4
  with:
    name: ${{ env.ARTIFACT_NAME }}
    path: ${{ env.ZIP_NAME }}
    if-no-files-found: error
```

**설명**:
- **actions/upload-artifact@v4**: 이 액션은 ZIP 파일을 GitHub에 아티팩트로 업로드하는 역할을 합니다.
- **name**: `ARTIFACT_NAME`을 아티팩트 이름으로 설정하여 ZIP 파일을 업로드합니다.
- **path**: 업로드할 ZIP 파일의 경로를 지정합니다.
- **if-no-files-found: error**: 업로드할 파일이 없을 경우 워크플로가 실패하도록 설정해 오류를 감지할 수 있도록 합니다.

---

## 3. zip_apks 잡 (APK 다운로드 및 재압축)

이 잡은 빌드된 APK 파일을 다운로드하고, 다시 ZIP 파일로 압축한 후 GitHub에 업로드합니다.

```yaml
zip_apks:
  needs: build_apks
  runs-on: ubuntu-latest
  permissions:
    actions: write
  steps:
```

**설명**:
- **needs: build_apks**: `build_apks` 잡이 성공적으로 완료된 후에만 실행됩니다. `build_apks`에서 생성된 아티팩트를 기반으로 작업이 진행됩니다.
- **runs-on**: 잡이 실행될 환경을 지정합니다. 여기서는 `ubuntu-latest` 환경에서 실행됩니다.
- **permissions**: 아티팩트를 다운로드하고 업로드할 수 있는 권한을 명시적으로 설정해 보안을 강화합니다.

---

### 3.1 릴리즈 APK 다운로드 (Download Release APK)
```yaml
- name: Download release apk
  uses: actions/download-artifact@v4
  with:
    name: ${{ needs.build_apks.outputs.release_artifact_name }}
```

**설명**:
- **actions/download-artifact@v4**: 이 액션은 릴리즈 APK 파일을 다운로드하는 기능을 제공합니다.
- **name**: `build_apks` 잡에서 설정된 `release_artifact_name`을 사용하여 릴리즈 APK 파일을 다운로드합니다.

---

### 3.2 디버그 APK 다운로드 (Download Debug APK)
```yaml
- name: Download debug apk
  uses: actions/download-artifact@v4
  with:
    name: ${{ needs.build_apks.outputs.debug_artifact_name }}
```

**설명**:
- **actions/download-artifact@v4**: 이 액션은 디버그 APK 파일을 다운로드하는 기능을 제공합니다.
- **name**: `build_apks` 잡에서 설정된 `debug_artifact_name`을 사용하여 디버그 APK 파일을 다운로드합니다.

---

### 3.3 ZIP 파일 해제 (Unzip All Downloaded APKs)
```yaml
- name: Unzip all downloaded apks
  run: |
    mkdir -p apk_files
    unzip '*.zip' -d apk_files
```

**설명**:
- **mkdir -p apk_files**: APK 파일을 저장할 디렉터리를 생성합니다.
- **unzip**: 다운로드된 모든 ZIP 파일을 해제하여 `apk_files` 디렉터리에 저장합니다. `*.zip`은 모든 ZIP 파일을 의미하는 와일드카드입니다.

---

### 3.4 APK 파일을 ZIP으로 다시 압축 (Create ZIP from APKs)
```yaml
- name: Create zip from apks
  run: |
    DATE=$(TZ="Asia/Seoul" date +"%Y%m%d-%I%M%S%p")
    FILE_NAME="apks-${DATE}"
    APK_COUNT=$(find apk_files -name '*.apk' | wc -l)
    if [ "$APK_COUNT" -gt 0 ]; then
      zip -j "$GITHUB_WORKSPACE/$FILE_NAME.zip" apk_files/*.apk
      echo "Created ZIP file: $GITHUB_WORKSPACE/$FILE_NAME"
      echo "ZIP_NAME=$GITHUB_WORKSPACE/$FILE_NAME.zip" >> $GITHUB_ENV
      echo "ARTIFACT_NAME=$FILE_NAME" >> $GITHUB_ENV
    else
      echo "No APK files found to zip!"
      exit 1
    fi
```

**설명**:
- **DATE**: `TZ="Asia/Seoul"` 설정을 통해 한국 시간에 맞춘 현재 날짜와 시간을 가져와 `DATE` 변수에 저장합니다.
- **FILE_NAME**: `DATE` 변수를 사용해 고유한 ZIP 파일 이름을 생성하여 `FILE_NAME` 변수에 저장합니다.
- **find**: `apk_files` 디렉터리에서 모든 `.apk` 파일을 찾고, `wc -l`을 통해 파일 개수를 `APK_COUNT` 변수에 저장합니다.
- **if 조건문**: `APK_COUNT`가 0보다 크면 ZIP 파일을 생성하고, 그렇지 않으면 오류 메시지를 출력하며 스크립트를 종료합니다.
- **zip -j**: `apk_files` 디렉터리 내의 모든 `.apk` 파일을 압축하여 ZIP 파일을 생성합니다. `-j` 옵션을 통해 디렉터리 구조 없이 파일만 포함합니다.
- **echo**: 생성된 ZIP 파일 경로와 파일 이름을 환경 변수로 저장하여 후속 스텝에서 참조할 수 있게 합니다.

---

### 3.5 ZIP 파일 업로드 (Upload All APK ZIP to GitHub Artifact)
```yaml
- name: Upload all APK zip to GitHub artifact
  uses: actions/upload-artifact@v4
  with:
    name: ${{ env.ARTIFACT_NAME }}
    path: ${{ env.ZIP_NAME }}
    if-no-files-found: error
```

**설명**:
- **actions/upload-artifact@v4**: 이 액션은 ZIP 파일을 GitHub에 아티팩트로 업로드하는 역할을 합니다.
- **name**: `ARTIFACT_NAME`을 사용하여 업로드할 ZIP 파일의 이름을 설정합니다.
- **path**: ZIP 파일의 경로를 지정하여 업로드합니다.
- **if-no-files-found: error**: 업로드할 파일이 없으면 오류를 발생시킵니다.

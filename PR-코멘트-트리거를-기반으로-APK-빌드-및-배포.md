
# PR 코멘트 트리거를 기반으로 APK 빌드 및 배포

이 GitHub Actions 워크플로우는 Pull Request(PR) 코멘트의 특정 명령어를 감지하여 Android APK를 빌드하고, 생성된 APK 파일을 ZIP으로 압축한 후 GitHub에 업로드하여 다운로드 링크를 제공합니다. 이 워크플로우는 **Release**와 **Debug** 빌드 옵션을 지원하며, 사용자가 코멘트로 명령어를 입력하면 해당 빌드가 자동으로 실행됩니다.

---

## 1. 전체 로직 (Workflow Logic)

이 워크플로우는 두 개의 잡으로 구성됩니다:
1. **parse-gradle-command**: PR 코멘트에서 빌드 명령어를 읽고, 이를 해석 및 검증하여 빌드할 APK의 유형을 결정합니다.
2. **build-apks**: 설정된 빌드 명령어에 따라 APK 파일을 빌드하고, ZIP 파일로 압축한 후 GitHub에 업로드하여 PR 코멘트에 다운로드 링크를 제공합니다.

---


## 2. parse-gradle-command 잡 (PR 코멘트에서 Gradle 명령어 파싱)

이 잡은 PR 코멘트에서 Gradle 명령어를 파싱하고 명령어의 유효성을 검증합니다.

```yaml
jobs:
  parse-gradle-command:
    if: github.event.issue.pull_request != null && startsWith(github.event.comment.body, '/gradle')
    runs-on: ubuntu-latest
    env:
      COMMENT_BODY: ${{ github.event.comment.body }}
    outputs:
      gradle-commands: ${{ steps.determine-commands.outputs.result }}
```

**설명**:

- **if 조건**: 이 잡은 PR에 코멘트가 추가된 경우, `/gradle`로 시작하는 코멘트를 감지하여 실행됩니다.
- **runs-on**: 잡이 실행될 환경을 지정합니다. 여기서는 `ubuntu-latest` 환경에서 실행됩니다.
- **env (환경 변수)**: `COMMENT_BODY`는 PR 코멘트 내용을 가져와 파싱 및 검증에 사용됩니다.
- **outputs**: `gradle-commands` 출력은 파싱된 명령어 결과를 다음 잡에서 사용할 수 있도록 설정합니다.

---

## 2.1 Parse and Validate Gradle Commands from PR Comment 스텝

이 단계에서는 PR 코멘트에서 Gradle 명령어를 파싱하고 유효성을 검증합니다.

```yaml
- name: Parse and Validate Gradle Commands from PR Comment
  id: determine-commands
  run: |
    GRADLE_COMMANDS='{"gradle_command":[]}'
    if echo "$COMMENT_BODY" | grep -iq "^/gradle all"; then
      GRADLE_COMMANDS='{"gradle_command":[":app:assembleDebug",":app:assembleRelease"]}'
    elif echo "$COMMENT_BODY" | grep -iq "^/gradle release"; then
      GRADLE_COMMANDS='{"gradle_command":[":app:assembleRelease"]}'
    elif echo "$COMMENT_BODY" | grep -iq "^/gradle debug"; then
      GRADLE_COMMANDS='{"gradle_command":[":app:assembleDebug"]}'
    else
      echo "Error: Unsupported Gradle command. Use '/gradle all', '/gradle release', or '/gradle debug'." >> $GITHUB_OUTPUT
      exit 1
    fi
    echo "result=$GRADLE_COMMANDS" >> $GITHUB_OUTPUT
```

**설명**:

- **id**: `determine-commands`로 설정하여 이 스텝의 출력을 참조할 수 있습니다.
- **명령어 검증**: `if` 조건문을 통해 `/gradle all`, `/gradle release`, 또는 `/gradle debug`로 시작하는 명령어가 포함되었는지 검사하고, 해당하는 Gradle 빌드 명령어를 결정합니다.
  - **echo "$COMMENT_BODY" | grep -iq**: `echo`로 코멘트 내용을 출력하고, `grep -iq`로 특정 명령어가 포함되어 있는지 확인합니다. `-i` 옵션은 대소문자를 구분하지 않고 검색하고, `-q` 옵션은 매칭 여부만 확인하여 화면 출력 없이 결과를 반환합니다.
- **GRADLE_COMMANDS 설정**: 유효한 명령어에 따라 JSON 형식의 명령어 목록을 생성하여 `GITHUB_OUTPUT`에 저장, 이후 빌드 단계에서 사용할 수 있도록 합니다.

---

## 3. build-apks 잡 (APK 빌드 및 업로드)

이 잡은 파싱된 빌드 명령어에 따라 APK 파일을 빌드하고, ZIP 파일로 압축하여 GitHub에 업로드합니다. 이후, PR 코멘트에 다운로드 링크를 게시합니다.

```yaml
build-apks:
  needs: parse-gradle-command
  runs-on: ubuntu-latest
  strategy:
    matrix:
      gradle-command: ${{ fromJson(needs.parse-gradle-command.outputs.gradle-commands).gradle_command }}
  permissions:
    contents: read
    actions: write
    pull-requests: write
  steps:
```

**설명**:
- **needs**: `parse-gradle-command` 잡이 성공적으로 완료된 후에 실행됩니다.
- **runs-on**: 잡이 실행될 환경을 지정합니다. 여기서는 `ubuntu-latest` 환경에서 실행됩니다.
- **strategy.matrix**: `parse-gradle-command` 잡에서 파싱된 JSON 데이터를 `fromJson` 함수로 변환하여, `assembleDebug` 또는 `assembleRelease` 명령을 실행합니다.
- **`permissions`**: 작업 실행에 필요한 권한을 명시하여 보안을 강화합니다.  
  - **`contents: read`**: 소스 코드 체크아웃을 수행할 수 있습니다.  
  - **`actions: write`**: 테스트 결과와 같은 아티팩트를 업로드할 수 있습니다.  
  - **`pull-requests: write`**: PR에 코멘트를 작성하거나 상태를 업데이트할 수 있습니다.

---


### 3.1 빌드 트리거 반응 추가 (Add Triggered Reaction)
```yaml
- name: Add Triggered Reaction (Rocket for Start)
  uses: peter-evans/create-or-update-comment@v4
  with:
    comment-id: ${{ github.event.comment.id }}
    reactions: rocket
```

**설명**:
- **peter-evans/create-or-update-comment**: 코멘트에 로켓 이모지를 추가하여 사용자가 빌드가 트리거되었음을 표시합니다. 이는 코멘트가 감지되었음을 PR 참여자에게 시각적으로 알리는 용도로 사용됩니다.
- **comment-id**: 반응을 추가할 코멘트의 ID를 지정합니다. `${{ github.event.comment.id }}`는 현재 PR 코멘트의 고유 ID를 가져옵니다.
- **reactions**: 추가할 이모지 반응을 지정합니다. 여기서는 `rocket` 이모지를 사용하여 빌드 시작을 알립니다.

---

### 3.2 소스 코드 체크아웃 (Checkout Code)
```yaml
- name: Checkout Code
  uses: actions/checkout@v4.2.0
```

**설명**:
- **actions/checkout@v4.2.0**: 프로젝트 소스 코드를 현재 빌드 환경으로 가져옵니다. 이렇게 하면 이후 단계에서 소스 코드에 접근하여 빌드 작업을 수행할 수 있습니다.

---

### 3.3 Java 환경 설정 (Set Up Java Environment)
```yaml
- name: Set Up Java Environment
  uses: ./.github/actions/setup-java
```

**설명**:
- **./.github/actions/setup-java**: 이 커스텀 액션은 Android 빌드를 위한 JDK(Java Development Kit) 환경을 설정합니다. Gradle 빌드를 수행하는 데 필요한 Java 버전이 준비되며, JDK 설정 문제를 방지할 수 있습니다. 자세한 설정 내용은 [JDK 및 Gradle 설정](https://github.com/glossybigbro/android-actions-practice/wiki/JDK-%EB%B0%8F-Gradle-%EC%84%A4%EC%A0%95) 페이지에서 확인할 수 있습니다.

---

### 3.4 APK 빌드 (Build APK)
```yaml
- name: Build APK
  run: ./gradlew ${{ matrix.gradle-command }}
```

**설명**:
- **./gradlew ${{ matrix.gradle-command }}**: `assembleRelease` 또는 `assembleDebug` 명령어를 실행하여 APK 파일을 빌드합니다. `matrix.gradle-command` 값에 따라 명령어가 동적으로 설정됩니다.

---

### 3.5 모든 APK 파일 압축 (Compress All APKs into a Single File)
```yaml
- name: Compress All APKs into a Single File
  run: |
    BUILD_MODE=$(if [[ "${{ matrix.gradle-command }}" == *"Release" ]]; then echo "release"; else echo "debug"; fi)
    FILE_NAME="${BUILD_MODE}-${{ github.event.comment.id }}"
    APK_FILES=$(find ./app/build/outputs/apk/ -name '*.apk')
    if [ -z "$APK_FILES" ]; then
      echo "Error: No APK files found!"
      exit 1
    fi
    zip -j "$FILE_NAME.zip" $APK_FILES
    echo "Success: Created ZIP file: $FILE_NAME.zip"
    echo "ZIP_NAME=$FILE_NAME.zip" >> $GITHUB_ENV
    echo "BUILD_MODE=$BUILD_MODE" >> $GITHUB_ENV
```

**설명**:
- **BUILD_MODE**: 현재 빌드 명령어가 `Release`인지 `Debug`인지에 따라 `release` 또는 `debug` 값을 설정하여 후속 단계에서 구분할 수 있게 합니다.
  - **if 조건문**: `matrix.gradle-command` 값이 `Release`를 포함하면 `release`로 설정하고, 그렇지 않으면 `debug`로 설정합니다.
- **find**: `find` 명령어를 통해 APK 파일을 검색하여 `APK_FILES` 변수에 경로를 저장합니다. `-name '*.apk'` 옵션은 확장자가 `.apk`인 모든 파일을 찾습니다.
- **if [ -z "$APK_FILES" ]**: APK 파일이 없는 경우 경고 메시지를 출력하고 워크플로우를 종료합니다. 이를 통해 빌드 오류를 사전에 감지할 수 있습니다.
- **zip -j**: `zip` 명령어로 APK 파일을 ZIP 파일로 압축합니다.

---

### 3.6 APK 파일을 하나의 아티팩트로 업로드 (Upload APKs as One Artifact)
```yaml
- name: Upload APKs as One Artifact
  id: upload-artifact
  uses: actions/upload-artifact@v4
  with:
    name: "apks-${{ env.BUILD_MODE }}-${{ github.event.comment.id }}"
    path: ${{ env.ZIP_NAME }}
    if-no-files-found: error
```

**설명**:
- **actions/upload-artifact@v4**: 이 액션은 생성된 ZIP 파일을 GitHub에 아티팩트로 업로드합니다.
- **name**: `BUILD_MODE`와 코멘트 ID를 조합하여 아티팩트의 고유 이름을 설정합니다.
- **path**: 업로드할 ZIP 파일 경로를 지정하며, 파일이 없으면 워크플로우가 실패하게 설정합니다.
- **if-no-files-found**: 업로드할 파일이 없을 때 워크플로우의 실패 여부를 설정합니다. error로 설정하면, 파일이 없을 경우 워크플로우가 실패하여 문제를 사전에 감지할 수 있습니다.

---

### 3.7 APK 다운로드 링크 작성 (Create APK Download Links)
```yaml
- name: Create APK Download Links
  run: |
    UPPER_BUILD_MODE=$(echo "${{ env.BUILD_MODE }}" | tr '[:lower:]' '[:upper:]')
    echo "✅ Build files are ready: $UPPER_BUILD_MODE" > download_links.txt
    echo "Download link: ${{ steps.upload-artifact.outputs.artifact-url }}" >> download_links.txt
    echo "message=$(cat download_links.txt)"
```

**설명**:
- **UPPER_BUILD_MODE=$(echo "${{ env.BUILD_MODE }}" | tr '[:lower:]' '[:upper:]')**: `BUILD_MODE` 값을 `echo`로 출력하고, `tr` 명령어(`translate`의 줄임말)를 사용해 소문자를 대문자로 변환하여 `UPPER_BUILD_MODE`에 저장합니다.
- **download_links.txt**: 빌드 완료 메시지와 다운로드 링크를 `download_links.txt`에 작성해 다음 단계에서 사용할 준비를 합니다.

---

### 3.8 APK 다운로드 링크를 PR 코멘트로 게시 (Post APK Download Links)
```yaml
- name: Post APK Download Links
  uses: peter-evans/create-or-update-comment@v4
  with:
    issue-number: ${{ github.event.issue.number }}
    body-path: 'download_links.txt'
```

**설명**:
- **peter-evans/create-or-update-comment@v4**: `download_links.txt`의 내용을 PR 코멘트로 게시하여 빌드 완료와 다운로드 링크를 제공합니다.
- **issue-number**: 코멘트를 게시할 PR 번호를 지정합니다.
- **body-path**: 코멘트에 사용할 파일 경로(`download_links.txt`)를 지정합니다.

---

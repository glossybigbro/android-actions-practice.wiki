
# **Detekt 검사 및 실패 결과 PR 코멘트 게시**

이 GitHub Actions 워크플로우는 **Pull Request(PR)** 이벤트에서 **Detekt 검사를 실행**하고, 검사 실패 시 **결과를 PR에 코멘트**로 게시하는 과정을 자동화합니다.

이 워크플로우는 두 단계로 구성됩니다:
1. **Detekt 검사 실행** (`detekt.yml`): PR 생성 또는 동기화 시 Detekt 검사를 실행하고, 실패 시 관련 데이터를 저장합니다.
2. **실패 결과 게시** (`detekt-comment.yml`): 실행 실패 결과를 다운로드하고 검증한 후, PR에 분석 결과를 코멘트로 게시합니다.

---

## **1. Detekt 검사 실행 (detekt.yml)**

이 단계에서는 PR 생성 및 동기화 시 Detekt 검사를 실행하고, 실패 시 관련 데이터를 저장합니다.

---

### **1.1 트리거 정의**

```yaml
on:
  pull_request:
    types: [opened, synchronize]
```

**설명**:

- **`on:`**: 워크플로우가 트리거되는 이벤트를 설정합니다.
- **`pull_request:`**: PR(Pull Request) 이벤트가 발생할 때 워크플로우가 실행됩니다.
  - **`types: [opened, synchronize]`**: PR이 **열릴 때(opened)** 또는 **동기화될 때(synchronize)** 워크플로우가 실행됩니다.

> **Tip**: 더 많은 옵션과 사용법은 [GitHub Events 공식 문서](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows)에서 확인할 수 있습니다.

---

### **1.2 동시성 관리**

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref_name }}
  cancel-in-progress: true
```

**설명**:

- **`group`**: 동일 PR에서 중복 실행을 방지하기 위해 고유 그룹을 정의합니다.
  - 그룹 이름은 워크플로우 이름과 PR 번호 또는 브랜치 이름을 조합하여 설정됩니다.
- **`cancel-in-progress: true`**: 새로운 실행이 시작되면 진행 중인 이전 워크플로우를 취소합니다.

> **Tip**: 동시성 관리에 대한 자세한 내용은 [GitHub Actions 공식 문서](https://docs.github.com/en/actions/learn-github-actions/workflow-syntax-for-github-actions#concurrency)에서 확인할 수 있습니다.


---

### **1.3 작업 정의**

```yaml
jobs:
  detekt:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      actions: write
```

**설명**:

- **`runs-on`**: 작업이 실행될 환경을 지정합니다. 여기서는 `ubuntu-latest` 환경에서 실행됩니다.
- **`permissions`**:
  - **`contents: read`**: 소스 코드 체크아웃 권한을 제공합니다.
  - **`actions: write`**: 실패 시 아티팩트를 업로드할 수 있도록 설정합니다.

> **Tip**:
> - \`runs-on\` 필드에 대한 자세한 내용은 [GitHub-hosted runners 공식 문서](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners)를 참조하세요.
> - \`permissions\` 필드와 관련된 권한 설정의 자세한 내용은 [GitHub Actions의 GITHUB_TOKEN 권한 제어](https://docs.github.com/en/actions/security-guides/automatic-token-authentication#permissions-for-the-github_token)를 참조하세요.

---

### **1.4 단계별 실행**

#### 1. 소스 코드 체크아웃

```yaml
- name: Checkout Code
  uses: actions/checkout@v4.2.0
```

**설명**:

- **`actions/checkout@v4.2.0`**: 프로젝트 소스 코드를 현재 빌드 환경으로 가져옵니다. 이후 단계에서 소스 코드에 접근하여 작업을 수행할 수 있습니다.

> **Tip**: 더 많은 옵션과 사용법은 [Actions Checkout 공식 문서](https://github.com/actions/checkout)에서 확인할 수 있습니다.

---

#### 2. Java 환경 설정

```yaml
- name: Set Up Java Environment
  uses: ./.github/actions/setup-java
```

**설명**:

- **./.github/actions/setup-java**: 이 커스텀 액션은 Android 빌드를 위한 JDK(Java Development Kit) 환경을 설정합니다. Gradle 빌드를 수행하는 데 필요한 Java 버전이 준비되며, JDK 설정 문제를 방지할 수 있습니다. 자세한 설정 내용은 [JDK 및 Gradle 설정](https://github.com/glossybigbro/android-actions-practice/wiki/JDK-%EB%B0%8F-Gradle-%EC%84%A4%EC%A0%95) 페이지에서 확인할 수 있습니다.

#### 3. Detekt 실행

```yaml
- name: Run Detekt
  run: ./gradlew detekt --stacktrace
```

**설명**:

- **`./gradlew detekt`**: Detekt 작업을 실행하여 **코드 분석**을 수행합니다.
- **`--stacktrace`**: 오류 발생 시, 스택 트레이스를 출력하여 디버깅에 필요한 정보를 제공합니다.

> **Tip**: Gradle 명령어와 옵션에 대한 자세한 내용은 [Gradle 공식 문서](https://docs.gradle.org)에서 확인할 수 있습니다.

---

#### 4. PR 이벤트 데이터 저장

```yaml
- name: Save PR Event
  if: failure()
  run: |
    mkdir -p ./pr
    echo '${{ toJson(github.event) }}' > ./pr/event.json
```

**설명**:

- **`if: failure()`**: Detekt 작업이 실패한 경우에만 실행됩니다.
- **`mkdir -p ./pr`**: PR 이벤트 데이터를 저장할 디렉토리를 생성합니다.
- **`echo '${{ toJson(github.event) }}' > ./pr/event.json`**: GitHub 이벤트 데이터를 JSON 형식으로 저장합니다.

> **Tip**:
> - `github.event` 객체의 구조와 내용에 대한 자세한 정보는 [GitHub Actions의 `github` 컨텍스트 공식 문서](https://docs.github.com/en/actions/learn-github-actions/contexts#github-context)를 참조하세요.
> - 다양한 GitHub 이벤트와 그 페이로드에 대한 상세 내용은 [웹후크 이벤트 및 페이로드](https://docs.github.com/ko/webhooks/webhook-events-and-payloads)에서 확인할 수 있습니다.


---

#### 5. PR 이벤트 데이터 업로드

```yaml
- name: Upload PR Event Artifact
  if: failure()
  uses: actions/upload-artifact@v4
  with:
    name: pr
    path: pr/
    if-no-files-found: warn
```

**설명**:

- **`if: failure()`**: Detekt 작업이 실패한 경우에만 실행됩니다.
- **`actions/upload-artifact@v4`**: GitHub에서 제공하는 액션으로, 이벤트 데이터를 아티팩트로 업로드합니다.
- **`name: pr`**: 업로드된 아티팩트의 이름을 `pr`로 설정합니다.
- **`path: pr/`**: 업로드할 이벤트 데이터의 경로를 지정합니다.
- **`if-no-files-found: warn`**: 테스트 결과 파일이 없을 경우 경고 메시지를 출력하지만, 워크플로우는 중단되지 않고 계속 실행됩니다.

> **Tip**: 더 많은 옵션과 사용법은 [Actions Upload Artifact 공식 문서](https://github.com/actions/upload-artifact)에서 확인할 수 있습니다.

---

## **2. 실패 결과 게시 (detekt-comment.yml)**

이 단계에서는 이전 워크플로우에서 저장된 데이터를 다운로드하고, 실패한 Detekt 검사 결과를 PR에 게시합니다.

---

### **2.1 트리거 정의**

```yaml
on:
  workflow_run:
    workflows: ["CI - Detekt"]
    types: [completed]
```

**설명**:

- **`workflows: ["CI - Detekt"]`**: `CI - Detekt` 워크플로우가 완료되었을 때 실행됩니다.
- **`types: [completed]`**: 워크플로우 실행이 완료되면 이벤트가 트리거됩니다.

> **Tip**: `workflow_run` 이벤트에 대한 더 많은 정보는 [GitHub Workflow Syntax 공식 문서](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#workflow_run)에서 확인할 수 있습니다.


---

### **2.2 작업 정의**

```yaml
jobs:
  comment:
    runs-on: ubuntu-latest
    if: github.event.workflow_run.conclusion == 'failure'
    permissions:
      actions: read
      pull-requests: write
```

**설명**:

- **`runs-on`**: 작업이 실행될 환경을 설정합니다. 여기서는 `ubuntu-latest`를 사용합니다.
- **`if: github.event.workflow_run.conclusion == 'failure'`**: 이전 워크플로우 실행 결과가 실패(`failure`)일 때만 작업을 실행합니다.
- **`permissions`**:
  - **`actions: read`**: 이전 워크플로우의 데이터를 다운로드할 권한입니다.
  - **`pull-requests: write`**: PR에 코멘트를 작성할 권한입니다.

> **Tip**:
> - \`runs-on\` 필드에 대한 자세한 내용은 [GitHub-hosted runners 공식 문서](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners)를 참조하세요.
> - \`permissions\` 필드와 관련된 권한 설정의 자세한 내용은 [GitHub Actions의 GITHUB_TOKEN 권한 제어](https://docs.github.com/en/actions/security-guides/automatic-token-authentication#permissions-for-the-github_token)를 참조하세요.

---

### **2.3 단계별 실행**

#### 1. PR 이벤트 데이터 다운로드

```yaml
- name: Download PR Event Artifact
  uses: dawidd6/action-download-artifact@v6
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    workflow: CI - Detekt
    name: pr
    run_id: ${{ github.event.workflow_run.id }}
    path: artifacts/pr
    if_no_artifact_found: fail
```

**설명**:

- **\`uses: dawidd6/action-download-artifact@v6\`**: GitHub에서 제공하는 액션으로, 이전 워크플로우에서 업로드된 아티팩트를 다운로드합니다.
- **\`workflow: CI - Detekt\`**: 아티팩트를 다운로드할 워크플로우의 이름을 지정합니다. 여기서는 **\`CI - Detekt\`** 워크플로우에서 업로드한 아티팩트를 다운로드합니다.
- **\`name: pr\`**: 다운로드할 아티팩트의 이름을 \`pr\`로 설정합니다. 이는 업로드 시 설정한 이름과 동일해야 합니다.
- **\`run_id: ${{ github.event.workflow_run.id }}\`**: 다운로드할 아티팩트가 포함된 워크플로우 실행의 고유 ID를 지정합니다. 이를 통해 특정 실행에 속하는 아티팩트를 정확히 다운로드합니다.
- **\`path: artifacts/pr\`**: 다운로드한 아티팩트를 저장할 경로를 지정합니다. 이 경로 아래에 파일들이 저장됩니다.
- **\`if_no_artifact_found: fail\`**: 지정된 이름과 경로로 아티팩트를 찾을 수 없는 경우, 워크플로우가 실패하도록 설정합니다.

> **Tip**: 더 많은 옵션과 사용법은 [Action Download Artifact 공식 문서](https://github.com/dawidd6/action-download-artifact)에서 확인할 수 있습니다.

---

#### 2. PR 이벤트 데이터 검증

```yaml
- name: Validate PR Event Artifact
  run: |
    EVENT_JSON_PATH=$(find artifacts/pr -name "event.json")
    if [ -z "$EVENT_JSON_PATH" ]; then
      echo "Error: event.json not found in artifacts/pr"
      exit 1
    fi
    echo "event_json_path=$EVENT_JSON_PATH" >> $GITHUB_ENV
```

**설명**:

- **\`run:\`**: 아래 명령어를 실행하여 PR 이벤트 데이터를 검증합니다.
  - **\`find artifacts/pr -name "event.json"\`**: \`find\` 명령어를 사용하여 \`artifacts/pr\` 디렉토리 내에서 \`event.json\` 파일을 검색하고, 그 결과를 \`EVENT_JSON_PATH\` 변수에 저장합니다.
  - **\`if [ -z "$EVENT_JSON_PATH" ]; then ...\`**: \`EVENT_JSON_PATH\` 변수가 비어있으면, 즉 파일이 존재하지 않으면 오류 메시지를 출력하고 워크플로우를 종료합니다.
    - **\`echo "Error: event.json not found in artifacts/pr"\`**: 이벤트 데이터 파일이 없다는 오류 메시지를 출력합니다.
    - **\`exit 1\`**: 오류 발생 시, 워크플로우를 종료합니다.
  - **\`echo "event_json_path=$EVENT_JSON_PATH" >> $GITHUB_ENV\`**: 검증된 데이터 경로를 GitHub Actions 환경 변수에 저장하여 후속 작업에서 사용할 수 있도록 합니다.

> **Tip**:
> - `find` 명령어에 대한 자세한 내용은 [Linux find Command 공식 문서](https://www.man7.org/linux/man-pages/man1/find.1.html)를 참조하세요.
> - GitHub Actions에서 `GITHUB_ENV` 파일을 사용하여 환경 변수를 설정하는 방법은 [GitHub Actions의 환경 변수 설정 공식 문서](https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions#setting-an-environment-variable)를 확인하세요.

---

#### 3. PR에 코멘트 작성

```yaml
- name: Post Comment on PR
  uses: actions/github-script@v7
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    script: |
      await github.rest.issues.createComment({
        issue_number: ${{ github.event.workflow_run.pull_requests[0].number }},
        owner: context.repo.owner,
        repo: context.repo.repo,
        body: `
          ❌ **Detekt Scan Failed**
          Please fix the issues using:
          \`\`\`
          ./gradlew detekt --auto-correct
          \`\`\`
        `
      });
```

**설명**:

- **\`uses: actions/github-script@v7\`**: GitHub Actions에서 제공하는 스크립트 액션으로, GitHub API를 통해 PR에 코멘트를 작성합니다.
- **\`github-token: ${{ secrets.GITHUB_TOKEN }}\`**: GitHub API 호출에 필요한 인증 토큰을 지정합니다.
- **\`script:\`**: 아래 JavaScript 코드를 실행하여 API 호출을 수행합니다.
  - **\`await github.rest.issues.createComment({...})\`**: \`issues.createComment\` API를 호출하여 지정된 PR에 코멘트를 작성합니다.
    - **\`issue_number: ${{ github.event.workflow_run.pull_requests[0].number }}\`**: 코멘트를 작성할 PR 번호를 지정합니다. 이벤트의 PR 정보에서 가져옵니다.
    - **\`body:\`**: 코멘트 내용입니다. Detekt 실패 메시지와 수정 명령어를 포함합니다.

> **Tip**: GitHub REST API의 \`issues.createComment\` 메서드에 대한 더 많은 정보는 [GitHub REST API 공식 문서](https://docs.github.com/en/rest/issues/comments#create-an-issue-comment)에서 확인할 수 있습니다.


# **GitHub Actions에서 봇(BOT) 계정과 GITHUB_TOKEN을 사용하는 이유**

GitHub Actions는 자동화된 작업을 할 때 개인 계정 대신 **봇 계정**을 사용하며, **`GITHUB_TOKEN`**을 통해 필요한 권한을 얻습니다. **왜 개인 계정 없이도 안전하게 작업할 수 있는지** 그 이유와 설정 방법을 알아보겠습니다.

---

### 1. 왜 개인 계정 대신 봇 계정을 사용할까?

GitHub Actions는 개인 계정 대신 GitHub이 제공하는 **봇 계정(`github-actions[bot]`)**을 사용해 작업을 수행합니다. 그 이유는 다음과 같습니다:

- **개인 정보 보호**  
  봇 계정을 사용하면 내 이름과 이메일이 Git 기록에 남지 않습니다. 모든 자동화 작업이 동일한 봇 계정으로 기록되므로 개인 정보가 보호됩니다.

- **자동 권한 부여**  
  GitHub은 워크플로우가 실행될 때마다 **`GITHUB_TOKEN`**이라는 임시 인증 토큰을 생성하여 봇 계정에 필요한 권한을 자동으로 부여합니다. 추가 인증이나 설정 없이도 안전하게 작업을 수행할 수 있습니다.

- **일관된 작업 기록**  
  모든 작업이 `github-actions[bot]` 계정으로 기록되어 개인 계정과 자동화 작업의 기록이 혼동되지 않습니다.

---

### 2. `GITHUB_TOKEN`이란?

**`GITHUB_TOKEN`**은 GitHub Actions가 시작될 때 GitHub이 자동으로 생성하는 임시 인증 토큰입니다. 이 토큰을 통해 봇 계정이 저장소에서 필요한 작업을 수행할 수 있습니다.

- **자동 생성 및 만료**  
  `GITHUB_TOKEN`은 각 워크플로우 실행 시 생성되며, 작업이 끝나면 자동으로 만료됩니다. 추가 설정 없이도 안전하게 작업할 수 있습니다.

- **필요한 권한 제공**  
  `GITHUB_TOKEN`은 커밋, 푸시, 브랜치 삭제 같은 작업에 필요한 기본 권한을 자동으로 포함합니다. 설정에 따라 필요한 권한만 부여할 수 있어 보안이 강화됩니다.

> **Tip**: `GITHUB_TOKEN` 덕분에 개인 계정 인증이나 액세스 토큰이 필요하지 않아, 설정이 간편하고 보안성이 높아집니다.

---

### 3. 봇 계정과 `GITHUB_TOKEN` 설정 방법

아래와 같이 GitHub Actions에서 `GITHUB_TOKEN`을 사용해 봇 계정을 설정하면, 모든 작업이 봇 계정으로 기록됩니다:

```yaml
- name: Configure Git
  run: |
    git config --global user.name "github-actions[bot]"
    git config --global user.email "github-actions[bot]@users.noreply.github.com"

permissions:
  contents: write  # 커밋, 푸시, 브랜치 삭제 작업에 필요한 권한
```

이 설정을 통해 모든 Git 작업이 `github-actions[bot]` 계정으로 수행되고, `GITHUB_TOKEN`이 자동으로 인증과 권한을 제공합니다.

---

### 4. 요약

GitHub Actions는 `GITHUB_TOKEN`을 통해 필요한 권한을 자동으로 얻어 **개인 계정 없이도 안전하게 봇 계정으로 작업**을 수행할 수 있습니다. 개인 계정을 사용하지 않아도 **개인 정보가 보호**되고 **보안이 강화**되므로, 봇 계정을 적극 활용해 보세요!

이제 GitHub Actions에서 개인 계정 없이도 안전하게 자동화 작업을 구성할 수 있습니다.

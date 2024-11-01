
# **Workflow 구성**

이 섹션에서는 GitHub Actions의 **워크플로우 설정과 실행** 과정을 기록합니다. 프로젝트에서 반복적으로 발생하는 작업을 자동화하기 위한 워크플로우를 정리하고, 각 워크플로우의 주요 기능을 설명합니다.

---

### **1. 현재 구성된 워크플로우**

1. **APK 빌드와 배포 자동화**
   - 이 워크플로우는 안드로이드 프로젝트에서 두 가지 빌드 타입인 **Release**와 **Debug**의 APK 파일을 자동으로 빌드하고, ZIP 파일로 압축하여 GitHub에 업로드합니다.
   - **구체적인 설정 및 실행 과정**에 대한 내용은 [**상세 페이지**](https://github.com/glossybigbro/android-actions-practice/wiki/APK-%EB%B9%8C%EB%93%9C%EC%99%80-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94)를 참고하면 됩니다.

2. **PR 코멘트 트리거를 기반으로 APK 빌드 및 배포**
   - 이 워크플로우는 Pull Request(PR) 코멘트에서 특정 명령어를 감지하여 Android APK를 빌드하고, ZIP 파일로 압축한 후 GitHub에 업로드하여 PR에 다운로드 링크를 제공합니다.
   - 이 워크플로우는 Release와 Debug 빌드를 지원하며, 자동으로 실행됩니다.
   - **구체적인 설정 및 실행 과정**에 대한 내용은 [**상세 페이지**](https://github.com/glossybigbro/android-actions-practice/wiki/PR-%EC%BD%94%EB%A9%98%ED%8A%B8-%ED%8A%B8%EB%A6%AC%EA%B1%B0%EB%A5%BC-%EA%B8%B0%EB%B0%98%EC%9C%BC%EB%A1%9C-APK-%EB%B9%8C%EB%93%9C-%EB%B0%8F-%EB%B0%B0%ED%8F%AC)를 참고하면 됩니다.
---

### **2. 향후 추가될 워크플로우**

필요에 따라 워크플로우를 최적화하거나 새로운 워크플로우를 추가할 계획입니다. 더 효율적인 자동화 방법을 찾게 되면, 이 페이지에 내용을 지속적으로 업데이트하겠습니다.

# 🤖 CI/CD 자동 배포 가이드 (GitHub Actions)

이 저장소는 **GitHub Actions**를 통해 PR/푸시 테스트 검증(`ci.yml`)과 **Git 태그(`v*`) 기반 Gradle·Maven 동시 자동 배포(`release.yml`)**를 지원합니다.

---

## 1. 워크플로우 구성

| 파일                            | 트리거                                     | 수행 작업                                                                          |
| :------------------------------ | :----------------------------------------- | :--------------------------------------------------------------------------------- |
| `.github/workflows/ci.yml`      | `main` 브랜치 push / PR                    | JUnit 플러그인 테스트 + Bash 스크립트 전체 테스트                                  |
| `.github/workflows/release.yml` | `v*` 태그 push / 수동(`workflow_dispatch`) | 버전 일치 검증 → 테스트 → `./gradlew publishAllPlugins` → GitHub Release 자동 생성 |

---

## 2. 필수 GitHub Secrets 등록 (최초 1회)

저장소 **`Settings → Secrets and variables → Actions → New repository secret`**에 아래 6개를 등록합니다.

| Secret 이름             | 용도                                        | 발급/확인 위치                              |
| :---------------------- | :------------------------------------------ | :------------------------------------------ |
| `GRADLE_PUBLISH_KEY`    | Gradle Plugin Portal API Key                | https://plugins.gradle.org/user/api-keys    |
| `GRADLE_PUBLISH_SECRET` | Gradle Plugin Portal API Secret             | https://plugins.gradle.org/user/api-keys    |
| `CENTRAL_USERNAME`      | Sonatype Central Portal User Token Username | https://central.sonatype.com/account        |
| `CENTRAL_PASSWORD`      | Sonatype Central Portal User Token Password | https://central.sonatype.com/account        |
| `SIGNING_KEY`           | ASCII-armored GPG 비밀키 전문               | `gpg --armor --export-secret-keys <KEY_ID>` |
| `SIGNING_PASSWORD`      | GPG 비밀키 패스프레이즈                     | 키 생성 시 지정한 비밀번호                  |

> [!NOTE]
> `distribution-maven-plugin/build.gradle`은 `SIGNING_KEY` / `SIGNING_PASSWORD` 환경변수가 존재하면 자동으로 `useInMemoryPgpKeys(...)`로 서명합니다. 별도 `gpg` 설정 파일이나 `gradle.properties`를 커밋할 필요가 없습니다.

---

## 3. 태그 기반 릴리즈 절차

### ① 버전 변경 및 커밋

배포 전 아래 3곳의 버전을 **모두 동일하게** 맞춥니다 (워크플로우가 자동으로 일치 여부를 검증합니다):

- `distribution-gradle-plugin/build.gradle` → `version = '4.x.x'`
- `distribution-maven-plugin/build.gradle` → `version = '4.x.x'`
- `distribution-maven-plugin/src/main/resources/META-INF/maven/plugin.xml` → `<version>4.x.x</version>`

_(권장: `DistributionPlugin.java`, `DistributionMojo.java`, `HelpMojo.java`, `ShowDockerMojo.java`, `README.md` 버전 문구도 함께 갱신)_

### ② 태그 생성 및 푸시

```bash
git commit -m "릴리즈: v4.0.1 배포"
git push origin main

git tag v4.0.1
git push origin v4.0.1
```

### ③ 자동 배포 진행 확인

태그가 푸시되면 `release.yml`이 아래 순서로 실행됩니다:

1. 태그 버전(`4.0.1`) ↔ `build.gradle` / `plugin.xml` 버전 일치 검증
2. JUnit 테스트 (`:distribution-gradle-plugin:test`, `:distribution-maven-plugin:test`)
3. Bash 테스트 (`scripts/common/run_bash_tests.sh`)
4. `./gradlew publishAllPlugins --no-daemon`
    - Gradle Plugin Portal: https://plugins.gradle.org/plugin/io.github.mj-youn.distribution
    - Sonatype Central Portal: https://central.sonatype.com/publishing/deployments
5. GitHub Release 자동 생성 (Wiki 링크 포함)

---

## 4. 수동 실행 (`workflow_dispatch`)

GitHub **`Actions → Release & Publish Plugins → Run workflow`**에서 수동으로 재배포할 수 있습니다.

- `skip_version_check`: `true` 선택 시 태그/버전 일치 검사를 건너뜁니다.

---

## 5. 자주 겪는 문제 해결 (Troubleshooting)

| 증상                                                | 원인 및 해결                                                                                                                                                   |
| :-------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Version mismatch detected!`                        | 태그명(`vX.Y.Z`)과 `distribution-gradle-plugin/build.gradle`, `distribution-maven-plugin/build.gradle`, `plugin.xml` 중 하나가 다름 → 모두 맞춘 뒤 태그 재생성 |
| `GRADLE_PUBLISH_KEY` 인증 실패                      | Gradle Plugin Portal API Key 만료/오입력 → Secrets 재등록                                                                                                      |
| Maven Central 서명(`signMavenJavaPublication`) 실패 | `SIGNING_KEY`에 ASCII armor 헤더(`-----BEGIN PGP PRIVATE KEY BLOCK-----`) 포함 여부와 `SIGNING_PASSWORD` 확인                                                  |
| 이미 배포된 버전 재배포 오류                        | Gradle Plugin Portal / Maven Central은 동일 버전 덮어쓰기를 허용하지 않으므로 패치 버전을 올려 재배포                                                          |

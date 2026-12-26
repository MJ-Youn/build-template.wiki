# 🖥️ 풀스크린 TUI 배포/롤백/삭제 사용법 (v4.2.0+)

v4.0.0부터 `install_service.sh`, `rollback_service.sh`, `uninstall_service.sh`는 **외부 의존성 없는 Pure Bash 풀스크린 ANSI TUI**(`Alternate Screen Buffer` + **SGR 마우스 클릭/스크롤 휠**)로 동작합니다.

- 한 화면 안에서 단계별 내용만 교체되어 스크롤이 생기지 않습니다.
- **키보드**(`↑`/`↓`, `j`/`k`, `Enter`, `Space`, `ESC`/`←`, `q`)와 **마우스**(클릭, 스크롤 휠, 하단 `[ ← 이전 ] / [ Enter 선택 ] / [ × 종료 ]` 버튼)를 모두 지원합니다.
- 비대화형(CI/CD), `--no-tui`, `--yes` 환경에서는 기존 텍스트 프롬프트/자동 실행 모드로 자동 폴백됩니다.

---

## 🚀 실행 방법 및 CLI 옵션

```bash
# 일반 사용자 모드 (기본값, sudo 불필요)
./install_service.sh

# 시스템(root) 모드
sudo ./install_service.sh --sudo

# TUI 끄기 (기존 텍스트 프롬프트 모드)
./install_service.sh --no-tui

# 마우스 트래킹 비활성화 (키보드 전용)
TUI_MOUSE=0 ./install_service.sh

# 최종 요약 확인 없이 즉시 실행 (CI/자동화용)
./install_service.sh --yes
```

---

## 1️⃣ 초기 배포 예제 (신규 설치)

기존 서비스가 감지되지 않으면 패키지 구조를 먼저 분석합니다:

- **자동 감지 가능 시 (v4.0.1+)**: `.tar` 또는 `docker-compose.yml`만 있는 Docker 패키지는 **1·2단계를 생략하고 바로 `Step 3`(경로 입력)으로 직행**하며, `libs/`·`webapps/` 패키지도 해당 런타임 엔진 단계(`Step 2`)를 자동으로 건너뜁니다.
- **자동 감지 불가 시**: `방식 ── 엔진 ── 경로 ── 확인` **4단계 마법사**가 한 화면씩 진행됩니다.

### (A) 자동 감지되는 패키지 예 (Docker 패키지 → 1·2단계 생략)

> `docker/docker-compose.yml`이 감지되면 곧바로 `Step 3`(경로 입력)으로 열리고, `Step 4` 요약 카드에 **`docker (Container · 자동 감지)`**가 표시됩니다.

![자동 감지 3단계 경로 입력 직행](images/auto_detect_step3.png)

![자동 감지 4단계 최종 확인](images/auto_detect_step4.png)

### (B) 수동 선택이 필요한 경우 (4단계 전체)

### Step 1/4: 배포 방식 선택 (Legacy / Docker)

> 방향키(`↑`/`↓`), 마우스 휠로 이동하거나 항목을 **직접 클릭**해 선택합니다.

![초기 배포 1단계 배포 방식 선택](images/fs_step1_mode.png)

### Step 2/4: 런타임 엔진 선택 (Spring Boot Executable JAR / Tomcat)

> `Docker` 선택 시 이 단계는 자동으로 생략됩니다.

![초기 배포 2단계 런타임 엔진 선택](images/fs_step2_engine.png)

### Step 3/4: 설치 경로 및 로그 경로 입력

> 입력 중에는 마우스 트래킹이 자동으로 해제되어 복사/붙여넣기와 커서 이동이 자연스럽게 동작합니다. (`Enter`: 기본값 사용)

![초기 배포 3단계 설치 및 로그 경로 입력](images/fs_step3_paths.png)

### Step 4/4: 최종 설정 요약 카드 & 실행 확인

> 실제 파일 복사나 서비스 등록 전에 전체 설정을 확인합니다. `ESC` / `←` 또는 `[ ← 이전 ]` 클릭으로 이전 단계로 돌아가 수정할 수 있습니다.

![초기 배포 4단계 최종 설정 요약](images/fs_step4_summary.png)

---

## 2️⃣ 재배포 예제 (기존 서비스 업데이트)

기존 서비스가 감지되면 **허브 메뉴(`Step 0`)**가 먼저 열립니다.  
여기서 **`기존 위치에 업데이트 배포`**를 선택하면 **1~3단계를 모두 생략**하고 기존 설치 경로·로그 경로·배포 방식·런타임 엔진을 승계해 **최종 확인 화면(`Step 4`)으로 직행**합니다.

### Step 0: 기존 설치 감지 허브 메뉴

> 업데이트 배포 / 신규 경로 설치 / 이전 버전 롤백 / 서비스 제거를 한 화면에서 선택합니다.

![재배포 기존 설치 감지 허브 메뉴](images/redeploy_hub.png)

### Step 4: 기존 설정 승계 확인 & 즉시 업데이트

> `작업 유형: 업데이트 배포 (롤백 스냅샷 자동 생성)`과 승계된 `배포 방식: legacy (jar)`가 바로 표시됩니다.

![재배포 최종 확인 직행 화면](images/redeploy_summary.png)

---

## 3️⃣ 롤백 마법사 (`rollback_service.sh`)

보관된 스냅샷(`.rollback/rev_*`) 목록을 방향키/마우스 클릭으로 선택하고 요약 카드 확인 후 안전하게 복원합니다.

### Step 1: 스냅샷 버전 선택

![롤백 1단계 스냅샷 선택](images/rollback_step1.png)

### Step 2: 롤백 대상 최종 확인

![롤백 2단계 최종 확인](images/rollback_step2.png)

```bash
# 스냅샷 목록만 출력 (비대화형)
./rollback_service.sh --list

# 특정 리비전 즉시 롤백 (확인 생략)
./rollback_service.sh --rev=rev_20261224_175000 --yes
```

---

## 4️⃣ 서비스 삭제 마법사 (`uninstall_service.sh`)

로그 디렉토리·Docker 이미지 삭제 여부를 **체크박스(`tui_multiselect`)**로 한 화면에서 선택한 뒤 최종 확인을 거쳐 안전하게 제거합니다.

![서비스 삭제 옵션 체크박스](images/uninstall_options.png)

---

## 5️⃣ 사전 검증 / 시뮬레이션 (`--dry-run`, v4.1.0+)

실제 서버 파일·서비스·스냅샷을 **단 하나도 변경하지 않고**, 감지 결과와 예정 작업 목록만 미리 확인할 수 있습니다.

```bash
./install_service.sh --dry-run
./rollback_service.sh --dry-run
./rollback_service.sh --delete=<REV_ID> --dry-run
./rollback_service.sh --clear --dry-run
./uninstall_service.sh --dry-run
```

### ① 설치 드라이런 (`install_service.sh --dry-run`)

![설치 드라이런 실행 결과](images/dryrun_install.png)

### ② 롤백 드라이런 (`rollback_service.sh --dry-run`)

![롤백 드라이런 실행 결과](images/dryrun_rollback.png)

### ③ 삭제 드라이런 (`uninstall_service.sh --dry-run`)

![삭제 드라이런 실행 결과](images/dryrun_uninstall.png)

### ④ 풀스크린 `--dry-run` 완료 후 실제 실행 전환 (v4.1.2+)

> 대화형 터미널에서는 Alt-Screen을 닫지 않고 **같은 풀스크린 한 화면**으로 실행 계획과 선택 메뉴가 교체됩니다. (중복 요약 카드 제거, **기본 포커스: `여기서 종료 (변경 없음)`**)

![대화형 드라이런 완료 후 안전 종료 및 실제 실행 선택](images/dryrun_interactive_proceed.png)

---

## 6️⃣ 빌드 & 원스탑 배포 (`build_deploy.sh`, v4.2.0+)

`./build_deploy.sh` 역시 풀스크린 3단계 마법사(`프로파일 ── 옵션 ── 확인`)와 마우스 클릭/휠, `--dry-run` / `--no-tui` / `--yes` 옵션을 지원합니다.

### Step 1/3: 프로파일 선택 (`LAST_PROFILE` 자동 포커스)

![build_deploy.sh 1단계 프로파일 선택](images/bd_tui_step1_profile.png)

### Step 3/3: 최종 설정 요약 & 실행 확인

![build_deploy.sh 3단계 최종 설정 요약](images/bd_tui_step3_summary.png)

---

## ⌨️ 단축키 & 환경변수 요약

| 키 / 환경변수                   | 동작                           |
| :------------------------------ | :----------------------------- |
| `↑` / `↓`, `j` / `k`, 마우스 휠 | 항목 이동                      |
| `Enter`, 항목 마우스 클릭       | 선택 및 확정                   |
| `Space`, 체크박스 클릭          | 다중 선택(체크박스) 토글       |
| `ESC`, `←`, `[ ← 이전 ]` 클릭   | 이전 단계로 복귀               |
| `q`, `[ × 종료 ]` 클릭          | 변경 없이 종료                 |
| `--no-tui` / `NO_TUI=1`         | 기존 텍스트 프롬프트 모드 강제 |
| `TUI_MOUSE=0`                   | 마우스 트래킹 비활성화         |
| `CI=true`                       | 자동으로 비대화형 폴백         |

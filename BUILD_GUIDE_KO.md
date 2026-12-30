# 가성비행 Android 앱 만들기 — 코딩 없이 5분 가이드

이 폴더를 GitHub에 올리기만 하면, GitHub의 무료 클라우드 컴퓨터가 자동으로

- **`gaseongbihaeng-debug.apk`** — 폰에 설치해 바로 테스트하는 파일
- **`gaseongbihaeng-release.aab`** — Google Play Console에 올리는 스토어용 파일

을 만들어 줍니다. PC에 Android Studio나 다른 프로그램을 설치할 필요가 없습니다.
(모든 것이 GitHub 홈페이지 안에서 클릭으로 끝납니다.)

---

## 0. 압축 풀기

`gaseongbihaeng_android_capacitor.zip` 압축을 풀면 **`gaseongbihaeng-android-capacitor`** 폴더가 나옵니다.
이 폴더 **안의 모든 항목**을 그대로 GitHub에 올립니다.

| 항목 | 역할 |
|---|---|
| `www/index.html` | 앱 화면 전체 (가성비행 계산기 1개 파일) |
| `resources/icon.png` | 앱 아이콘 (512×512) |
| `docs/privacy-policy.html` | 개인정보처리방침 (GitHub Pages 주소 만들기에 사용) |
| `package.json` | 필요한 프로그램 버전 목록 (Capacitor 7.6.11 등) |
| `capacitor.config.json` | 앱 ID(`com.gaseongbihaeng.app`), 앱 이름(`가성비행`) |
| `.github/workflows/build-android.yml` | 자동 빌드 설정 (APK·AAB 만들기) |
| `.github/workflows/create-keystore.yml` | 서명 키스토어 1회 생성용 보조 설정 |
| `README.md` | 폴더 구조 요약 |
| `BUILD_GUIDE_KO.md` | 이 안내문 |

---

## 준비물

- GitHub 계정 (무료) — https://github.com
- 웹브라우저 (크롬·엣지 등)
- (선택) 테스트할 Android 폰

---

## 1단계. GitHub 저장소 만들기 (약 1분)

1. https://github.com 에 로그인 → 오른쪽 위 **+** → **New repository**
2. **Repository name**: `gaseongbihaeng-android` (영문 소문자·하이픈, 원하는 이름 가능)
3. 공개 범위: **Public** 선택을 권장합니다.
   - Public이면 Actions(빌드)가 **무료 무제한**이고, 개인정보처리방침 주소로 쓸 **GitHub Pages도 무료**로 켤 수 있습니다.
   - 이 저장소에는 비밀번호·서명키가 들어가지 않습니다. 서명키는 나중에 **GitHub Secrets**(비공개 금고)에만 저장하므로 소스가 공개돼도 안전합니다.
   - 꼭 **Private**으로 하고 싶다면: 빌드(Actions)는 월 2,000분 무료로 충분하지만, GitHub Pages는 무료 플랜에서 Public 저장소만 지원합니다 → 7단계의 "Private 저장소일 때" 참고.
4. **Create repository** 클릭

---

## 2단계. 파일 올리기 (약 1분)

1. 저장소 화면에서 **Add file → Upload files** 클릭
2. 압축을 푼 `gaseongbihaeng-android-capacitor` 폴더를 열고, **폴더 안의 모든 항목을 한꺼번에 선택해 드래그**합니다.
   - `package.json`, `capacitor.config.json`, `www`, `resources`, `docs`, `README.md`, `BUILD_GUIDE_KO.md`, **`.github`**
   - ⚠️ **`.github` 폴더가 빠지면 자동 빌드가 실행되지 않습니다.** 숨김 폴더라 안 보이면:
     - Windows: 파일 탐색기 → 보기 → **숨긴 항목** 체크
     - Mac: Finder에서 `⌘ + Shift + .` (마침표)
3. 아래 **Commit changes** 칸에 `첫 업로드` 입력 → **Commit changes** 버튼 클릭
4. 업로드가 끝나면 자동으로 빌드가 시작됩니다 (Actions 탭에 노란 점 → 4~8분 뒤 초록 체크).
   - 시작되지 않았다면: **Actions** 탭 → 왼쪽에서 **Build Android APK / AAB** → 오른쪽 **Run workflow** → **Run workflow**

---

## 3단계. 빌드 결과 내려받기 (4~8분)

1. **Actions** 탭 → 맨 위 실행 항목(초록 체크 ✅) 클릭
2. 페이지 아래로 스크롤 → **Artifacts** 영역에서 내려받기:
   - `gaseongbihaeng-debug-apk` → 압축을 풀면 **`gaseongbihaeng-debug.apk`** (폰 테스트용)
   - `gaseongbihaeng-release-aab` → 압축을 풀면 **`gaseongbihaeng-release.aab`** (스토어 업로드용)
3. 실행 페이지 맨 위 **Summary**에 서명 여부가 표시됩니다:
   - ✅ 서명됨 → Play Console에 바로 업로드 가능
   - ⚠️ 미서명 → 5단계(서명 키스토어 등록) 후 다시 실행
4. 빨간 X(실패)가 뜨면 빨간 단계를 눌러 로그를 확인하세요 → 맨 아래 **자주 겪는 문제** 참고

---

## 4단계. 폰에서 테스트 (APK)

1. `gaseongbihaeng-debug.apk`를 폰으로 옮깁니다 (카카오톡 '나에게 보내기', 구글 드라이브, USB 케이블 등)
2. 폰에서 파일을 눌러 설치 → "출처를 알 수 없는 앱 설치" 허용
3. 홈 화면의 **가성비행** 아이콘을 눌러 실행 → 3자 비교·인원수·체크리스트가 정상 동작하는지 확인
   - 앱은 **인터넷 없이도** 계산되며, 입력값은 폰 안에 자동 저장됩니다.

---

## 5단계. 서명 키스토어 만들기 (Play 업로드용, 1회만)

구글 플레이는 "이 앱이 내가 만든 것이 맞다"는 **전자 서명**이 들어간 AAB만 받습니다.
서명 키스토어를 한 번 만들어 GitHub Secrets에 등록하면, 그 다음부터는 빌드할 때마다 **자동으로 서명된 AAB**가 만들어집니다.

### 방법 A — GitHub에서 자동으로 만들기 (추천 · Android Studio 불필요)

1. 저장소 **Actions** 탭 → 왼쪽 목록에서 **Create Release Keystore (1회용)** 클릭
2. 오른쪽 **Run workflow** → **Run workflow** 클릭
3. 1~2분 뒤 초록 체크 ✅ → 실행 클릭 → **Artifacts**에서 **`gaseongbihaeng-keystore`** 내려받기 → 압축 풀기
4. **`KEY_INFO.txt`** 열기 → 안내대로 GitHub Secrets 4개 등록:
   - 저장소 → **Settings** → 왼쪽 **Secrets and variables → Actions** → **New repository secret**
   - `ANDROID_KEYSTORE_BASE64` ← KEY_INFO.txt의 `----- base64 시작 -----`과 `----- base64 끝 -----` 사이의 **긴 문자열 전체**를 복사해 붙여넣기
   - `KEYSTORE_PASSWORD` ← KEY_INFO.txt에 적힌 비밀번호
   - `KEY_ALIAS` ← `gaseongbihaeng`
   - `KEY_PASSWORD` ← `KEYSTORE_PASSWORD`와 같은 비밀번호
   - 이름은 **대소문자까지 정확히** 위와 같아야 합니다.
5. **`release.keystore` 파일은 안전한 곳에 백업**하세요 (USB, 클라우드의 비공개 폴더 등).
   - 이 파일과 비밀번호를 잃어버리면 같은 서명으로 앱을 업데이트할 수 없습니다.
   - Play Console에서 **Play 앱 서명(Play App Signing)**을 사용하면 Google이 진짜 앱 서명키를 보관해 주므로, 업로드 키를 잃어도 Google에 "업로드 키 재설정"을 요청할 수 있습니다.
6. ⚠️ **보안**: `KEY_INFO.txt`와 `release.keystore`는 절대 공개 저장소·블로그·메신저·메일로 공유하지 마세요.
   - 다운로드한 `gaseongbihaeng-keystore` 아티팩트와 KEY_INFO.txt는 등록이 끝나면 지워도 됩니다.
   - GitHub Actions 실행 로그에는 비밀번호가 기록되지 않도록 처리돼 있습니다.

### 방법 B — PC에 Java(JDK)가 있을 때 (keytool 직접 실행)

Windows PowerShell:

```powershell
keytool -genkeypair -v -keystore release.keystore -alias gaseongbihaeng -keyalg RSA -keysize 2048 -validity 10000 -storetype PKCS12
[Convert]::ToBase64String([IO.File]::ReadAllBytes("release.keystore")) | Set-Clipboard
```

Mac 터미널:

```bash
keytool -genkeypair -v -keystore release.keystore -alias gaseongbihaeng -keyalg RSA -keysize 2048 -validity 10000 -storetype PKCS12
base64 -i release.keystore | pbcopy
```

- 비밀번호를 물어보면 두 번 입력합니다(기억해 두세요).
- 클립보드에 복사된 문자열을 `ANDROID_KEYSTORE_BASE64`에, 입력한 비밀번호를 `KEYSTORE_PASSWORD`·`KEY_PASSWORD`에, `gaseongbihaeng`을 `KEY_ALIAS`에 등록합니다.

---

## 6단계. 서명된 AAB 다시 빌드

1. **Actions** 탭 → **Build Android APK / AAB** → **Run workflow** → **Run workflow**
2. 4~8분 뒤 실행 페이지 **Summary**에서 **"✅ 스토어용 AAB가 서명되었습니다"** 확인
3. **Artifacts** → **`gaseongbihaeng-release-aab`** 내려받기 → 압축을 풀면 `gaseongbihaeng-release.aab` → **Play Console 업로드용**

> ⚠️ 미서명으로 나오면 5단계 Secrets의 **이름 4개와 값**을 다시 확인하세요. (이름 대소문자 불일치가 가장 흔한 원인입니다.)

---

## 7단계. 개인정보처리방침 HTTPS 주소 만들기 (GitHub Pages)

Play Console은 모든 앱에 개인정보처리방침 **HTTPS 주소**를 요구합니다. `docs/privacy-policy.html` 파일이 이미 들어 있습니다.

1. 저장소 → **Settings** → 왼쪽 **Pages**
2. **Source**: `Deploy from a branch` / **Branch**: `main` / 폴더: **`/docs`** → **Save**
3. 1~2분 뒤 페이지를 새로고침하면 주소가 나옵니다:
   `https://<깃허브아이디>.github.io/<저장소이름>/privacy-policy.html`
   - 예: `https://choijongjin65.github.io/gaseongbihaeng-android/privacy-policy.html`
4. 브라우저에서 열어 글이 깨지지 않는지 확인 → 주소를 복사해 **Play Console > 앱 콘텐츠 > 개인정보처리방침**에 붙여넣기
5. **Private 저장소로 만들었다면**: 무료 플랜에서는 Pages를 켤 수 없습니다. 작은 공개 저장소를 하나 더 만들어(예: `gaseongbihaeng-privacy`) `docs/privacy-policy.html`을 `index.html`이라는 이름으로 올리고 Pages를 켜세요 → `https://<아이디>.github.io/gaseongbihaeng-privacy/`
6. 게시 전 `docs/privacy-policy.html` 맨 위의 안내 상자·시행일·연락처(gloculartmedia@naver.com)를 실제 정보로 확인하고 필요하면 수정하세요. (파일을 고친 뒤 Commit하면 주소 내용도 자동으로 바뀝니다.)

---

## 8단계. 앞으로 앱 내용을 고칠 때

- **`www/index.html` 파일 하나만 바꾸면 됩니다.** 계산기 화면·데이터 전체가 이 파일 안에 들어 있습니다.
- 저장소에서 `www/index.html` 열기 → 오른쪽 위 연필 아이콘 → 수정 → **Commit changes** → main 브랜치에 올리면 자동 빌드가 다시 돌아 새 APK·AAB가 나옵니다.
- `versionCode`(스토어에 올린 횟수)는 Actions 실행 번호로 **자동 증가**하므로 따로 손댈 필요가 없습니다. `versionName`은 `1.0.0`으로 유지됩니다.
- 앱 이름을 바꾸려면: `capacitor.config.json`의 `"appName"` 수정
- 아이콘을 바꾸려면: `resources/icon.png` 교체 (권장 1024×1024 PNG)

---

## 파일 구조

```
gaseongbihaeng-android-capacitor/
├── .github/
│   └── workflows/
│       ├── build-android.yml      # 자동 빌드: 디버그 APK + 릴리스 AAB
│       └── create-keystore.yml    # (1회용) 서명 키스토어 생성
├── www/
│   └── index.html                 # 가성비행 앱 전체 (미니앱과 동일, 블로그 요소 0건)
├── resources/
│   └── icon.png                   # 앱 아이콘 (512×512)
├── docs/
│   └── privacy-policy.html        # 개인정보처리방침 (GitHub Pages용)
├── capacitor.config.json          # appId: com.gaseongbihaeng.app / appName: 가성비행 / webDir: www
├── package.json                   # Capacitor 7.6.11 · @capacitor/assets 4.0.0
├── BUILD_GUIDE_KO.md              # 이 안내문
└── README.md                      # 폴더 요약
```

**빌드가 하는 일 (`.github/workflows/build-android.yml`)**

1. Ubuntu 클라우드에 Node 20 · Java 21(Temurin) · Android SDK 설치
2. `npm install` → `npx cap add android` (Android 프로젝트 생성, `applicationId com.gaseongbihaeng.app`)
3. `npx capacitor-assets generate --android`로 아이콘·스플래시 생성 (실패하면 `resources/icon.png` 직접 복사 폴백)
4. `npx cap sync android` (www를 앱 안으로 복사)
5. `./gradlew assembleDebug` → **디버그 APK** (항상 빌드)
6. Secret 4개가 있으면 서명 설정을 추가하고 `./gradlew bundleRelease` → **서명된 AAB**, 없으면 **미서명 AAB**
7. 결과물을 Artifacts로 업로드: `gaseongbihaeng-debug-apk`, `gaseongbihaeng-release-aab`

---

## 자주 겪는 문제

| 증상 | 해결 |
|---|---|
| 파일을 올렸는데 Actions가 안 돌아감 | `.github` 폴더가 빠졌는지 확인 → Actions 탭 → Run workflow 로 수동 실행 |
| 빨간 X로 실패 | 빨간 단계 클릭 → 로그 확인. 실패 시 `build-logs` 아티팩트도 함께 저장됩니다 |
| `cap: command not found` / npm 오류 | Actions를 한 번 더 실행. 계속되면 5) npm 패키지 설치 단계 로그 확인 |
| 앱 아이콘이 Capacitor 기본 아이콘 | 7) 단계 로그에 "폴백" 메시지 확인 → `resources/icon.png`를 1024×1024로 바꿔 다시 올리기 |
| Artifacts가 안 보임 | 실행 페이지를 **아래로 스크롤** (실행이 끝났을 때만 표시) |
| Summary에 "미서명"이 뜸 | Secrets 4개(이름·값 대소문자) 다시 확인 후 Run workflow |
| Pages 주소가 404 | 저장 후 1~3분 기다려 새로고침, 파일명이 `privacy-policy.html`인지 확인 |
| 앱 설치 후 흰 화면 | `www/index.html`이 저장소에 있는지, 8) `cap sync` 로그에 복사 메시지가 나오는지 확인 |
| 폰에서 설치가 안 됨 | 설정 → 보안 → "출처를 알 수 없는 앱 설치" 허용 후 다시 시도 |
| 비밀번호·키를 실수로 올림 | 해당 파일 삭제 + 키스토어를 새로 만들어 Secrets 교체 |

## 보안 주의

- 키스토어 파일과 비밀번호는 **GitHub Secrets에만** 저장하세요. 저장소 파일로 올리지 마세요.
- `KEY_INFO.txt`, `release.keystore`는 공개 저장소·블로그·메신저에 올리지 마세요.
- 저장소를 Public으로 써도 비밀번호는 저장소에 없으므로 안전합니다.

## 부록 — 앱 정보

- 앱 ID: `com.gaseongbihaeng.app` / 앱 이름: `가성비행` / 웹 폴더: `www`
- 기술: Capacitor 7.6.11 (Node 20, Java 21, Android compileSdk/targetSdk 35, minSdk 23)
- 앱 동작: 휴대폰 안에서만 계산(서버 전송 없음), `localStorage` 저장, 인터넷 없이 동작, 광고·로그인 없음

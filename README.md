# 가성비행 — Android 패키지 (Capacitor + GitHub Actions)

「가성비행 - 일본 소도시 교통비 계산기」를 **Android 앱(.apk / .aab)**으로 빌드하는 패키지입니다.
PC에 Android Studio 없이, **GitHub에 올리기만 하면 무료 클라우드에서 자동 빌드**됩니다.

👉 **처음이라면 [`BUILD_GUIDE_KO.md`](BUILD_GUIDE_KO.md)를 1단계부터 따라 하세요.**

## 폴더 구조

```
gaseongbihaeng-android-capacitor/
├── .github/workflows/
│   ├── build-android.yml      # main push 또는 수동 실행 → 디버그 APK + 릴리스 AAB 빌드·업로드
│   └── create-keystore.yml    # (1회용) Play 업로드용 서명 키스토어 생성
├── www/index.html             # 앱 화면 전체 (미니앱과 동일, 블로그 요소 0건, 외부 의존 없음)
├── resources/icon.png         # 앱 아이콘 512×512 (gaseongbihaeng_icon_v1.png)
├── docs/privacy-policy.html   # 개인정보처리방침 (GitHub Pages로 HTTPS URL 게시)
├── capacitor.config.json      # appId com.gaseongbihaeng.app · appName 가성비행 · webDir www
├── package.json               # Capacitor 7.6.11 (core/cli/android) · @capacitor/assets 4.0.0
├── BUILD_GUIDE_KO.md          # 코딩 없는 단계별 가이드
└── README.md
```

## 한눈에 보기

| 항목 | 값 |
|---|---|
| 앱 ID | `com.gaseongbihaeng.app` |
| 앱 이름 | 가성비행 |
| 웹 자산 | `www/index.html` (단일 HTML, 오프라인 계산, localStorage 저장) |
| 빌드 환경 | Node 20 · Java 21 (Temurin) · Android SDK (compileSdk 35, minSdk 23) |
| 산출물 1 | `gaseongbihaeng-debug-apk` → `gaseongbihaeng-debug.apk` (폰 테스트용) |
| 산출물 2 | `gaseongbihaeng-release-aab` → `gaseongbihaeng-release.aab` (Play 업로드용) |
| 서명 | Secrets 4개(`ANDROID_KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`)가 있으면 서명, 없으면 미서명 AAB |
| 개인정보처리방침 | Settings → Pages → main /docs → `https://<아이디>.github.io/<저장소>/privacy-policy.html` |
| 버전 | `versionCode` = Actions 실행 번호(자동 증가), `versionName` = 1.0.0 |

## 빌드 트리거

- `main` 브랜치에 push → 자동 빌드
- Actions 탭 → **Build Android APK / AAB** → **Run workflow** → 수동 빌드
- Actions 탭 → **Create Release Keystore (1회용)** → 서명 키스토어 생성 (1회만)

## 참고

- 서명 키스토어와 비밀번호는 저장소가 아니라 **GitHub Secrets**에만 보관합니다.
- 앱 소스(계산 로직·요금 데이터)를 고칠 때는 `www/index.html`만 수정해 Commit하면 됩니다.

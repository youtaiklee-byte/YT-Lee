# YT Private Player

`youtube-nocookie.com` 보호 임베드를 사용하는 경량 Android WebView 플레이어 앱입니다.

## 기능
- **보호 임베드**: YouTube IFrame API를 `youtube-nocookie.com` 호스트로 재생 (youtube.com 본사이트 직접 방문 없음)
- **폴더 추가·삭제**: 기본 `음악 · 교양 · 주식` 폴더, localStorage에 저장
- **대기열·자동 다음 재생·최근 기록**
- **취침 타이머**: 종료 시 재생 중인 영상 자동 일시정지 (`pauseVideo()`)
- **Android 최적화**: 뒤로가기 처리, 전체화면 지원, 클립보드 붙여넣기, 화면 꺼짐 방지 토글(💡), `mediaPlaybackRequiresUserGesture=false`

## 한계 (정직하게)
- 공식 임베드 재생 시 Google 서버에서 영상을 받아오므로 **완전 무트래킹은 아닙니다**.
- **광고 우회·제거 기능은 포함하지 않습니다** (YouTube 약관 및 기술적 제약).

## 자동 빌드
`main` 브랜치에 push하면 GitHub Actions(`.github/workflows/build-apk.yml`)가
JDK 17 + Android SDK(platform 34) + Gradle 8.9로 `app-debug.apk`를 빌드합니다.

- **Actions 탭 → 최신 run → Artifacts → `yt-private-player-debug-apk`**
- 가능하면 **Releases**에도 같은 APK가 첨부됩니다.

## 직접 빌드
```bash
gradle assembleDebug
# 결과: app/build/outputs/apk/debug/app-debug.apk
```

## 구조
```
app/src/main/assets/index.html   # 플레이어 웹 UI (단일 HTML)
app/src/main/java/com/youtaiklee/ytprivateplayer/MainActivity.java
```

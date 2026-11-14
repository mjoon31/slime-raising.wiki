[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) · [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 📦 타깃 플랫폼 빌드 가이드

> **빌드 최적화 및 QA** · Slime Raising Wiki

## 현재 Android 설정

| 항목 | 설정 파일 값 |
|---|---|
| 앱 버전 | 1.1.1 |
| 버전 코드 | 8 |
| 최소 SDK API | 22 |
| 타깃 SDK API | 30 |
| 스크립팅 백엔드 | IL2CPP |
| 씬 | Title, Loading, Lobby, Battle |

위 값은 확인한 `ProjectSettings.asset` 기준이며, 스토어 출시 요건이나 최신 권장값을 의미하지 않습니다.

## 로컬 빌드 절차

1. [개발환경 구축 가이드](05-Development-Setup)에 따라 외부 의존성과 패키지를 준비합니다.
2. Unity의 File → Build Settings에서 Android로 플랫폼을 전환합니다.
3. Scenes In Build에 Title → Loading → Lobby → Battle 순서가 맞는지 확인합니다.
4. Player Settings의 버전·대상 SDK·백엔드를 검토합니다.
5. 개발용 빌드는 로컬 환경에서 Build 또는 Build And Run으로 생성합니다.

서명키 파일은 저장소 추적 대상에서 제외되어 있습니다. 기존 서명키가 필요한 배포 빌드에는 별도 로컬 설정이 필요합니다.

## 배포 APK / AAB

## 설치 및 배포 이력

## CI 빌드 파이프라인

### 근거 자료

[Player Settings](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/ProjectSettings/ProjectSettings.asset) · [Scenes In Build](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/ProjectSettings/EditorBuildSettings.asset) · [빌드 및 서명 파일 제외](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/.gitignore)

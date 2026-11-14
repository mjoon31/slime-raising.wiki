[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) · [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 🌿 Git 브랜치 및 커밋 규칙

> **규약 및 트러블슈팅** · Slime Raising Wiki

## 브랜치 운영 규칙

## 커밋 메시지 규칙

## PR 및 병합 규칙

## 현재 저장소의 추적 제외 설정

아래는 합의된 브랜치 규약이 아니라, 현재 `.gitignore`에서 확인되는 파일 관리 설정입니다.

| 대상 | 설정 |
|---|---|
| Unity 생성 파일 | Library, Temp, Obj, Logs, UserSettings 등 제외 |
| IDE 생성 파일 | .vs, csproj, sln 등 제외 |
| 빌드 산출물 | apk, aab, 빌드 폴더 등 제외 |
| 외부 에셋 | Assets/00_ThirdParty 제외 |
| 로컬 문서 | Docs 제외 |
| Android 서명 | keystore, jks 제외 |
| 빌드 디버그 | Burst 디버그 폴더 제외 |
| OAuth 클라이언트 설정 | Localization 설정의 해당 파일 패턴 제외 |

Wiki는 게임 코드 저장소와 별도의 `slime-raising.wiki.git` 저장소에서 관리합니다.

### 근거 자료

[현재 .gitignore](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/.gitignore)

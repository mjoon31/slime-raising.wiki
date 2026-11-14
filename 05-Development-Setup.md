[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) · [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 🛠️ 개발환경 구축 가이드

> **개발 및 아키텍처** · Slime Raising Wiki

## 환경

| 항목 | 프로젝트 확인 값 |
|---|---|
| Unity | 2022.3.60f1 |
| 언어 | C# |
| 대상 | Android |
| Input System | 1.11.2 |
| Localization | 1.5.13 |
| TextMeshPro | 3.0.9 |
| 2D Animation | 9.1.3 |
| 2D Tilemap Extras | 3.1.3 |

패키지 버전은 `Packages/manifest.json`, 엔진 버전은 `ProjectSettings/ProjectVersion.txt`를 기준으로 합니다.

## 프로젝트 열기

1. 저장소를 로컬에 복제합니다.
2. Unity Hub에서 Unity 2022.3.60f1과 Android Build Support를 준비합니다.
3. Unity Hub의 프로젝트 추가로 저장소 폴더를 선택합니다.
4. 패키지 복원과 에셋 임포트 후 Console을 확인합니다.
5. Build Settings에서 Title → Loading → Lobby → Battle 순서를 확인합니다.
6. Title 씬에서 시작 흐름을 확인합니다.

## 외부 에셋 의존성

`Assets/00_ThirdParty/`는 게임 저장소의 Git 추적 대상에서 제외되어 있습니다. 로컬 프로젝트에는 DOTween 관련 코드와 외부 이펙트·UI·타일맵 에셋이 있으므로, 새로 복제한 저장소만으로 동일 환경이 완전히 복원된다고 보장할 수 없습니다.

| 로컬에서 확인되는 의존 요소 | 사용 위치 예시 |
|---|---|
| DOTween | UI 열기·닫기 및 연출 코드 |
| FloatingTextEngineLite | 피해량 텍스트 |
| 외부 VFX·UI·TileMap | 로컬 ThirdParty 폴더 |

## 외부 에셋 설치 원본 및 라이선스

### 근거 자료

[패키지 목록](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Packages/manifest.json) · [Unity 버전](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/ProjectSettings/ProjectVersion.txt) · [빌드 씬](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/ProjectSettings/EditorBuildSettings.asset) · [추적 제외 규칙](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/.gitignore)

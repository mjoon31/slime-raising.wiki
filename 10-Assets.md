[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) · [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 🎨 에셋 파이프라인 및 명명 규칙

> **아트 및 에셋** · Slime Raising Wiki

## 현재 에셋 분류

| 경로 | 보관 대상 |
|---|---|
| Assets/00_ThirdParty | 외부 에셋 — 게임 저장소 추적 제외 |
| Assets/01_Scenes | 씬 |
| Assets/02_Scripts | 게임 코드 |
| Assets/03_Prefabs | 프리팹 |
| Assets/04_Images | 스프라이트·UI 이미지 |
| Assets/05_Animation | Animator Controller·Animation Clip |
| Assets/06_Data | ScriptableObject·Localization 데이터 |
| Assets/07_Audio | 오디오·믹서 |

이는 현재 폴더 구조를 정리한 내용이며, 별도로 합의된 에셋 명명 규칙을 의미하지 않습니다.

## 확인되는 데이터 연결

~~~mermaid
flowchart LR
    A[이미지 · 프리팹 · 오디오] --> B[Inspector 참조]
    C[ScriptableObject 에셋] --> B
    B --> D[캐릭터 · 매니저 · UI]
~~~

`ActiveSkillData`는 스킬 프리팹과 아이콘, `MonsterData`는 몬스터 프리팹, `AbilityData`는 아이콘을 참조합니다. 에셋 이름·위치를 바꿀 때 Unity의 .meta GUID 연결도 함께 관리해야 합니다.

## 에셋 제작 및 임포트 규격

## 공식 명명 규칙

## 외부 에셋 출처 및 라이선스 목록

### 근거 자료

[Assets 구조](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets) · [스킬 참조](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Data/ActiveSkillData.cs) · [몬스터 참조](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Data/MonsterData.cs) · [ThirdParty 제외](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/.gitignore)

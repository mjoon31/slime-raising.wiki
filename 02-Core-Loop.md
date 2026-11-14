[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) · [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 🔄 코어 루프 및 시스템 기획

> **게임 기획** · Slime Raising Wiki

## 플레이 흐름

~~~mermaid
flowchart TD
    A[Title] --> B[Lobby]
    B --> C[Loading]
    C --> D[Battle 시작 · 스킬 선택]
    D --> E[이동 · 몬스터 처치]
    E --> F[경험치 획득]
    F --> G[레벨업 · 스킬 선택]
    G --> E
    E --> H[웨이브 · 비석 이벤트 · 보스]
    H --> E
    E --> I[승리 또는 사망 처리]
    I --> J[결과 · 보상 UI]
    J --> B
    B --> K[영구 능력 강화]
    K --> C
~~~

씬 전환은 `SceneLoadManager`가 담당합니다. 결과와 보상은 `RewardUI`를 사용하며, 별도 End 씬은 현재 Build Settings에서  
비활성화되어 있습니다.

## 전투 안의 성장

1. 전투 시작 시 스킬 선택 UI가 열립니다.
2. 몬스터 처치 후 경험치 보석을 획득합니다.
3. 필요 경험치에 도달하면 전투 레벨이 오르고 스킬을 선택합니다.
4. 기존 액티브 스킬은 레벨업하고, 신규 스킬은 전용 매니저를 생성합니다.
5. 패시브 스킬은 능력치 보너스에 반영됩니다.

`SkillSelectUI`는 최대 3개 후보를 표시합니다. 코드상 전투 레벨이 5보다 클 때 패시브 후보를 추가하며, 최대 레벨에 도달한  
스킬은 후보에서 제외합니다. 선택 중에는 게임 시간이 정지하고, 선택 타이머는 `Time.unscaledDeltaTime`으로 진행합니다.  
제한시간 기본값은 30초이고, 시간이 끝나면 후보 중 하나를 자동 선택합니다.

## 전투 밖의 성장

| 단&#8288;계 | 구&#8288;현 |
|---|---|
| 전&#8288;투&nbsp;보&#8288;상 | 처&#8288;치 수&#8288;를 골&#8288;드&#8288;와 유&#8288;저 경&#8288;험&#8288;치&#8288;로 환&#8288;산 |
| 유&#8288;저&nbsp;성&#8288;장 | 유&#8288;저 경&#8288;험&#8288;치 누&#8288;적 및 유&#8288;저 레&#8288;벨 상&#8288;승 |
| 영&#8288;구&nbsp;강&#8288;화 | 요&#8288;구 레&#8288;벨·비&#8288;용·기&#8288;구&#8288;매 여&#8288;부 확&#8288;인 후 어&#8288;빌&#8288;리&#8288;티 구&#8288;매 |
| 다&#8288;음&nbsp;전&#8288;투 | 저&#8288;장&#8288;된 어&#8288;빌&#8288;리&#8288;티 보&#8288;너&#8288;스&#8288;를 플&#8288;레&#8288;이&#8288;어&#8288;에 적&#8288;용 |

전투 레벨은 `Player`, 유저 레벨은 `UserData`에서 별도로 관리합니다.

## 이벤트

`EventManager`의 이벤트 웨이브 기본값은 5, 제한시간 기본값은 45초입니다. 활성화된 비석을 제한시간 안에 파괴하면 이벤트  
스킬을 시작합니다. 실제 런타임 값은 씬 직렬화 설정을 따릅니다.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/screenshot_3.jpg" width="250" alt="스킬 선택"/><img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/screenshot_4.jpg" width="250" alt="비석 이벤트"/></p>

### 근거 자료

[스킬 선택](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/UI/SkillSlot/SkillSelectUI.cs) · [이벤트](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/EventManager.cs) · [보상 UI](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/UI/RewardUI.cs) · [씬 설정](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/ProjectSettings/EditorBuildSettings.asset)

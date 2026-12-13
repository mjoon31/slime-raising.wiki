[홈](https://github.com/mjoon31/slime-raising/wiki/Home) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 코어 루프 및 시스템 기획

> 게임 기획

- **한 판 안에서** — 몬스터를 처치해 경험치를 얻고 스킬을 선택합니다.
- **다음 판을 준비할 때** — 전투 보상으로 영구 능력을 강화합니다.

<p><br></p>

<p><br></p>

## 플레이 흐름

<div><br></div>

~~~mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 340}}}%%
flowchart TD
    A["Title"] --> B["Lobby"]
    B --> C["Loading"]
    C --> D["Battle 시작, 스킬 선택"]
    D --> E["이동, 몬스터 처치"]
    E --> F["경험치 획득"]
    F --> G["레벨업, 스킬 선택"]
    G --> E
    E --> H["웨이브, 비석 이벤트, 보스"]
    H --> E
    E --> I["승리 또는 사망 처리"]
    I --> J["결과, 보상 UI"]
    J --> B
    B --> K["영구 능력 강화"]
    K --> C
~~~

씬 전환은 `SceneLoadManager`가 담당합니다.  
결과와 보상은 `RewardUI`를 사용하며, 별도 End 씬은 현재 Build Settings에서 비활성화되어 있습니다.

<p><br></p>

<p><br></p>

## 전투 진행

<div><br></div>

로비에서 전투를 시작하면 로딩 씬을 거쳐 첫 스킬을 선택합니다.  
웨이브별로 등장하는 몬스터를 처치하면서 레벨을 올리고, 스킬을 추가하거나 강화합니다.

이벤트 웨이브에서는 비석 파괴에 도전하고, 라운드의 보스와 전투를 이어갑니다.  
승리하거나 사망하면 결과 화면에서 보상을 확인하고 로비로 돌아갑니다.

<p><br></p>

<p><br></p>

## 전투 안의 성장

<div><br></div>

1. 전투 시작 시 스킬 선택 UI가 열립니다.
2. 몬스터 처치 후 경험치 잼을 획득합니다.
3. 필요 경험치에 도달하면 전투 레벨이 오르고 스킬을 선택합니다.
4. 기존 액티브 스킬은 레벨업하고, 신규 스킬은 전용 매니저를 생성합니다.
5. 패시브 스킬은 능력치 보너스에 반영됩니다.

`SkillSelectUI`는 최대 3개 후보를 표시합니다.  
코드상 전투 레벨이 5보다 클 때 패시브 후보를 추가하며, 최대 레벨에 도달한 스킬은 후보에서 제외합니다.  
선택 중에는 게임 시간이 정지하고, 선택 타이머는 `Time.unscaledDeltaTime`으로 진행합니다.  
제한시간 기본값은 30초이고, 시간이 끝나면 후보 중 하나를 자동 선택합니다.

<p><br></p>

<p><br></p>

## 전투 밖의 성장

<div><br></div>

| 단계 | 구현 |
|---|---|
| 전투 보상 | 처치 수를 골드와 유저 경험치로 환산 |
| 유저 성장 | 유저 경험치 누적 및 유저 레벨 상승 |
| 영구 강화 | 요구 레벨, 비용, 기구매 여부 확인 후 어빌리티 구매 |
| 다음 전투 | 저장된 어빌리티 보너스를 플레이어에 적용 |

전투 레벨은 `Player`, 유저 레벨은 `UserData`에서 별도로 관리합니다.

<p><br></p>

<p><br></p>

## 이벤트

<div><br></div>

이벤트가 시작되면 WARNING 문구와 경고음이 나오고 비석 하나가 활성화됩니다.  
제한시간 안에 비석을 파괴하면 번개 스킬이 발동합니다.  
시간 안에 파괴하지 못하면 몬스터 무리가 화면 위쪽에 가로로 소환되어 아래로 내려옵니다.

| 시작 | 성공 | 실패 |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/event-warning-clean.png" width="220" alt="WARNING 문구와 남은 시간이 표시된 이벤트 시작 화면"/> | <img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/event-success-lightning-clean.png" width="220" alt="비석 파괴 후 푸른 번개가 떨어지는 화면"/> | <img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/event-failure-monsters.jpg" width="220" alt="이벤트 실패 후 몬스터 무리가 가로로 내려오는 화면"/> |
| 경고 표시와 함께 비석 활성화 | 번개로 주변 몬스터 공격 | 내려오는 몬스터 무리 회피 |

`EventManager`의 이벤트 웨이브 기본값은 5, 제한시간 기본값은 45초입니다.  
비석을 파괴하면 `Pillar`가 스킬 시작을 요청하고, 시간이 끝나면 `EventSpawnManager`가 몬스터를 소환합니다.  
실제 시간과 스킬 수치는 씬과 데이터 에셋의 설정을 따릅니다.

화면은 [플레이 영상](https://mjoon31.github.io/mjoon31/assets/resources/slime-raising/gameplay.mp4)에서 캡처했습니다.

<p><br></p>

<p><br></p>

### 근거자료 클래스

[SkillSelectUI](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/UI/SkillSlot/SkillSelectUI.cs) | [EventManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/EventManager.cs) | [RewardUI](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/UI/RewardUI.cs) | [Pillar](https://github.com/mjoon31/slime-raising/blob/96065b63ee846c686188bc33b9791392a41f4f78/Assets/02_Scripts/Map/Pillar.cs) | [EventSpawnManager](https://github.com/mjoon31/slime-raising/blob/96065b63ee846c686188bc33b9791392a41f4f78/Assets/02_Scripts/Manager/EventSpawnManager.cs) | [PlayerSkillManager](https://github.com/mjoon31/slime-raising/blob/96065b63ee846c686188bc33b9791392a41f4f78/Assets/02_Scripts/Manager/PlayerSkillManager.cs)

<p><br></p>

<p><br></p>

### 관련 설정 및 자료

[씬 설정](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/ProjectSettings/EditorBuildSettings.asset)


다음 문서 | [레벨 및 맵 구조 설계](https://github.com/mjoon31/slime-raising/wiki/03-Level-and-Map)

[홈](https://github.com/mjoon31/slime-raising/wiki/Home) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 전체 시스템 아키텍처

> 개발 및 아키텍처

웨이브가 끝나면 남아 있는 활성 몬스터와 다음 진행 상태를 함께 확인합니다.<br>
이 과정에서 전투 진행, 몬스터 생성, 보상 처리를 각각 어떤 클래스가 맡는지 정리했습니다.

**기술개발문서 PDF** | [미리보기](https://github.com/mjoon31/mjoon31/blob/main/docs/assets/resources/slime-raising/technical-development.pdf) | [다운로드](https://github.com/mjoon31/mjoon31/raw/refs/heads/main/docs/assets/resources/slime-raising/technical-development.pdf)

<p><br></p>

<p><br></p>

## 구성

<div><br></div>

아래 그림은 실제 클래스 참조와 책임을 요약한 구조도입니다.

~~~mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 340}}}%%
flowchart TD
    S["SceneLoadManager"] --> T["Title, Loading,<br/>Lobby, Battle"]
    U["UserManager"] --> UD["UserData"]
    U --> P["PlayerPrefs"]
    L["LanguageManager"] --> LS["LocalizationSettings"]
    SM["SoundManager"] --> AU["AudioSource,<br/>AudioMixer"]
    B["BattleManager"] --> PL["Player"]
    B --> SP["SpawnManager"]
    B --> SK["PlayerSkillManager"]
    B --> DR["DropManager"]
    B --> DT["DamageTextManager"]
    SP --> RD["RoundData,<br/>MonsterData"]
    SP --> M["Monster, MonsterAI"]
    PL --> SL["SkillSelectUI"]
    SL --> SK
    SL --> PS["PassiveSkillManager"]
    E["EventManager"] --> PI["PillarManager,<br/>Pillar"]
    E --> ES["EventSpawnManager"]
~~~

<p><br></p>

<p><br></p>

## 역할별 책임

<div><br></div>

| 영역 | 주요 클래스 | 책임 |
|---|---|---|
| 씬 | SceneLoadManager, SceneLoading | 씬 전환, 비동기 로딩, 팁 |
| 영속 데이터 | UserManager, UserData | 유저 정보, 골드, 옵션, 강화 저장 |
| 전투 제어 | BattleManager | 전투 시간, 처치 수, 종료 정리, 보상 계산 |
| 스폰 | SpawnManager | 라운드, 웨이브, 몬스터 풀, 보스 |
| 캐릭터 | Character, Player, Monster | 능력치, 피해, 생사 |
| 스킬 | PlayerSkillManager, BossSkillManager | 생성, 공격 주기, 레벨 |
| 이벤트 | EventManager, PillarManager, EventSpawnManager | 비석 이벤트 흐름 |
| 표시 | BattleUI, PlayerUI, RewardUI 등 | 전투, 상태, 결과 표시 |
| 공통 | SoundManager, LanguageManager | 오디오, 언어 |

<p><br></p>

<p><br></p>

## 씬을 넘어 유지되는 매니저

<div><br></div>

`UserManager`, `SceneLoadManager`, `SoundManager`는 `Instance`와 `DontDestroyOnLoad`를 사용합니다.  
전투 씬의 `BattleManager`는 전투 상태를 제어하고 파괴 시 정적 참조를 해제합니다.

<p><br></p>

<p><br></p>

## 데이터 저장 흐름

<div><br></div>

~~~mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 340}}}%%
flowchart LR
    A["UI, 보상, 강화 구매"] --> B["UserManager"]
    B --> C["UserData 갱신"]
    C --> D["PlayerPrefs 저장"]
    D --> E["다음 실행에서 로드"]
~~~

`UserManager`는 유저 이름, 레벨, 골드, 경험치와 표시 및 볼륨 옵션을 저장합니다.<br>
어빌리티 구매 여부는 종류와 단계별 키로 기록합니다.

<p><br></p>

<p><br></p>

### 근거자료 클래스

[UserManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/UserManager.cs) | [BattleManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/BattleManager.cs) | [SceneLoadManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Scene%20Manager/SceneLoadManager.cs) | [LanguageManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/LanguageManager.cs)


다음 문서 | [디자인 패턴 및 코드 구조](https://github.com/mjoon31/slime-raising/wiki/07-Patterns-and-Code)

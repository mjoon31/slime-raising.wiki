[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) | [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 🏗️ 전체 시스템 아키텍처

> **개발 및 아키텍처** | Slime Raising Wiki

**📄 기술개발문서 PDF** | [미리보기](https://github.com/mjoon31/mjoon31/blob/main/docs/assets/resources/slime-raising/technical-development.pdf) | [다운로드](https://github.com/mjoon31/mjoon31/raw/refs/heads/main/docs/assets/resources/slime-raising/technical-development.pdf)

## 구성

아래 그림은 실제 클래스 참조와 책임을 요약한 구조도입니다.

~~~mermaid
flowchart TD
    S[SceneLoadManager] --> T[Title, Loading, Lobby, Battle]
    U[UserManager] --> UD[UserData]
    U --> P[PlayerPrefs]
    L[LanguageManager] --> LS[LocalizationSettings]
    SM[SoundManager] --> AU[AudioSource, AudioMixer]
    B[BattleManager] --> PL[Player]
    B --> SP[SpawnManager]
    B --> SK[PlayerSkillManager]
    B --> DR[DropManager]
    B --> DT[DamageTextManager]
    SP --> RD[RoundData, MonsterData]
    SP --> M[Monster, MonsterAI]
    PL --> SL[SkillSelectUI]
    SL --> SK
    SL --> PS[PassiveSkillManager]
    E[EventManager] --> PI[PillarManager, Pillar]
    E --> ES[EventSpawnManager]
~~~

## 역할별 책임

| 영&#8288;역 | 주&#8288;요&nbsp;클&#8288;래&#8288;스 | 책&#8288;임 |
|---|---|---|
| 씬 | SceneLoadManager,&nbsp;SceneLoading | 씬&nbsp;전&#8288;환,&nbsp;비&#8288;동&#8288;기&nbsp;로&#8288;딩,&nbsp;팁 |
| 영&#8288;속&nbsp;데&#8288;이&#8288;터 | UserManager,&nbsp;UserData | 유&#8288;저&nbsp;정&#8288;보, 골&#8288;드, 옵&#8288;션, 강&#8288;화&nbsp;저&#8288;장 |
| 전&#8288;투&nbsp;제&#8288;어 | BattleManager | 전&#8288;투&nbsp;시&#8288;간,&nbsp;처&#8288;치&nbsp;수,&nbsp;종&#8288;료&nbsp;정&#8288;리,&nbsp;보&#8288;상&nbsp;계&#8288;산 |
| 스&#8288;폰 | SpawnManager | 라&#8288;운&#8288;드, 웨&#8288;이&#8288;브,&nbsp;몬&#8288;스&#8288;터&nbsp;풀,&nbsp;보&#8288;스 |
| 캐&#8288;릭&#8288;터 | Character,&nbsp;Player,&nbsp;Monster | 능&#8288;력&#8288;치, 피&#8288;해, 생&#8288;사 |
| 스&#8288;킬 | PlayerSkillManager,&nbsp;BossSkillManager | 생&#8288;성, 공&#8288;격&nbsp;주&#8288;기, 레&#8288;벨 |
| 이&#8288;벤&#8288;트 | EventManager,&nbsp;PillarManager,&nbsp;EventSpawnManager | 비&#8288;석&nbsp;이&#8288;벤&#8288;트&nbsp;흐&#8288;름 |
| 표&#8288;시 | BattleUI,&nbsp;PlayerUI,&nbsp;RewardUI&nbsp;등 | 전&#8288;투, 상&#8288;태, 결&#8288;과&nbsp;표&#8288;시 |
| 공&#8288;통 | SoundManager,&nbsp;LanguageManager | 오&#8288;디&#8288;오,&nbsp;언&#8288;어 |

## 씬을 넘어 유지되는 매니저

`UserManager`, `SceneLoadManager`, `SoundManager`는 `Instance`와 `DontDestroyOnLoad`를 사용합니다.  
전투 씬의 `BattleManager`는 전투 상태를 제어하고 파괴 시 정적 참조를 해제합니다.

## 데이터 저장 흐름

~~~mermaid
flowchart LR
    A[UI, 보상, 강화 구매] --> B[UserManager]
    B --> C[UserData 갱신]
    C --> D[PlayerPrefs 저장]
    D --> E[다음 실행에서 로드]
~~~

`UserManager`는 유저 이름, 레벨, 골드, 경험치와 표시 및 볼륨 옵션을 저장합니다.<br>
어빌리티 구매 여부는 종류와 단계별 키로 기록합니다.

### 근거 자료

[UserManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/UserManager.cs) | [BattleManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/BattleManager.cs) | [씬 매니저](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Scene%20Manager/SceneLoadManager.cs) | [언어 매니저](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/LanguageManager.cs)

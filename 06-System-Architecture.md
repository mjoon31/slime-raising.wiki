[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) · [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 🏗️ 전체 시스템 아키텍처

> **개발 및 아키텍처** · Slime Raising Wiki

**📄 기술개발문서 PDF** · [미리보기](https://github.com/mjoon31/mjoon31/blob/main/docs/assets/resources/slime-raising/technical-development.pdf) · [다운로드](https://github.com/mjoon31/mjoon31/raw/refs/heads/main/docs/assets/resources/slime-raising/technical-development.pdf)

## 구성

아래 그림은 실제 클래스 참조와 책임을 요약한 구조도입니다.

~~~mermaid
flowchart TD
    S[SceneLoadManager] --> T[Title · Loading · Lobby · Battle]
    U[UserManager] --> UD[UserData]
    U --> P[PlayerPrefs]
    L[LanguageManager] --> LS[LocalizationSettings]
    SM[SoundManager] --> AU[AudioSource · AudioMixer]
    B[BattleManager] --> PL[Player]
    B --> SP[SpawnManager]
    B --> SK[PlayerSkillManager]
    B --> DR[DropManager]
    B --> DT[DamageTextManager]
    SP --> RD[RoundData · MonsterData]
    SP --> M[Monster · MonsterAI]
    PL --> SL[SkillSelectUI]
    SL --> SK
    SL --> PS[PassiveSkillManager]
    E[EventManager] --> PI[PillarManager · Pillar]
    E --> ES[EventSpawnManager]
~~~

## 역할별 책임

| 영역 | 주요 클래스 | 책임 |
|---|---|---|
| 씬 | SceneLoadManager, SceneLoading | 씬 전환, 비동기 로딩, 팁 |
| 영속 데이터 | UserManager, UserData | 유저 정보·골드·옵션·강화 저장 |
| 전투 제어 | BattleManager | 전투 시간, 처치 수, 종료 정리, 보상 계산 |
| 스폰 | SpawnManager | 라운드·웨이브, 몬스터 풀, 보스 |
| 캐릭터 | Character, Player, Monster | 능력치·피해·생사 |
| 스킬 | PlayerSkillManager, BossSkillManager | 생성·공격 주기·레벨 |
| 이벤트 | EventManager, PillarManager, EventSpawnManager | 비석 이벤트 흐름 |
| 표시 | BattleUI, PlayerUI, RewardUI 등 | 전투·상태·결과 표시 |
| 공통 | SoundManager, LanguageManager | 오디오, 언어 |

## 씬을 넘어 유지되는 매니저

`UserManager`, `SceneLoadManager`, `SoundManager`는 `Instance`와 `DontDestroyOnLoad`를 사용합니다.  
전투 씬의 `BattleManager`는 전투 상태를 제어하고 파괴 시 정적 참조를 해제합니다.

## 데이터 저장 흐름

~~~mermaid
flowchart LR
    A[UI · 보상 · 강화 구매] --> B[UserManager]
    B --> C[UserData 갱신]
    C --> D[PlayerPrefs 저장]
    D --> E[다음 실행에서 로드]
~~~

`UserManager`는 유저 이름·레벨·골드·경험치와 표시·볼륨 옵션을 저장합니다.  
어빌리티 구매 여부는 종류와 단계별 키로 기록합니다.

### 근거 자료

[UserManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/UserManager.cs) · [BattleManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/BattleManager.cs) · [씬 매니저](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Scene%20Manager/SceneLoadManager.cs) · [언어 매니저](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/LanguageManager.cs)

[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) · [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 🧩 디자인 패턴 및 코드 구조

> **개발 및 아키텍처** · Slime Raising Wiki

## 코드 디렉터리

~~~text
Assets/02_Scripts/
├─ Camera/
├─ Characters/
│  ├─ Player/
│  └─ Monster/
├─ Data/
├─ Manager/
├─ Map/
├─ Scene Manager/
├─ Skill/
└─ UI/
~~~

## 구현에서 확인되는 구성 방식

| 방&#8288;식 | 적&#8288;용&nbsp;위&#8288;치 | 동&#8288;작 |
|---|---|---|
| 싱&#8288;글&#8288;턴&nbsp;형&#8288;태&#8288;의&nbsp;접&#8288;근 | UserManager,<br>SoundManager,<br>SceneLoadManager,<br>BattleManager | static Instance 제&#8288;공 |
| ScriptableObject<br>데&#8288;이&#8288;터 분&#8288;리 | Data,<br>Assets/06_Data | 수&#8288;치·프&#8288;리&#8288;팹 참&#8288;조&#8288;와 실&#8288;행 로&#8288;직 분&#8288;리 |
| 상&#8288;속 | Character → Player /<br>Monster,<br>Prop → Pillar | 공&#8288;통 상&#8288;태·피&#8288;해 처&#8288;리 재&#8288;사&#8288;용 |
| 상&#8288;태&nbsp;머&#8288;신 | MonsterAI,<br>Pillar | enum과 switch 기&#8288;반 상&#8288;태 처&#8288;리 |
| 오&#8288;브&#8288;젝&#8288;트&nbsp;풀 | SpawnManager,<br>DropManager,<br>DamageTextManager | 빈&#8288;번&#8288;하&#8288;게 쓰&#8288;는 객&#8288;체 재&#8288;사&#8288;용 |
| 이&#8288;벤&#8288;트&nbsp;알&#8288;림 | Character.StatBarChange | 스&#8288;탯 변&#8288;경&#8288;을 구&#8288;독&#8288;자&#8288;에&#8288;게 알&#8288;림 |
| partial&nbsp;클&#8288;래&#8288;스 | SoundManager /<br>SoundManager_AudioMixer | 재&#8288;생&#8288;과 믹&#8288;서 코&#8288;드&#8288;를 파&#8288;일&#8288;로 분&#8288;리 |

풀의 생성과 반환 흐름은 [메모리 및 오브젝트 풀링](12-Memory-and-Pooling)을 참고하세요.

## 변경 시 확인할 연결

| 변&#8288;경&nbsp;대&#8288;상 | 함&#8288;께&nbsp;확&#8288;인&#8288;할&nbsp;부&#8288;분 |
|---|---|
| 스&#8288;킬&nbsp;데&#8288;이&#8288;터&nbsp;필&#8288;드 | PlayerSkillManager,<br>PlayerSkillObject,<br>SkillSlotUI |
| 스&#8288;탯&nbsp;enum | Character,<br>Player,<br>PassiveSkillManager,<br>UI |
| 씬&nbsp;enum | Build Settings 순&#8288;서,<br>SceneLoading |
| 몬&#8288;스&#8288;터&nbsp;ID | MonsterData,<br>SpawnManager의 풀 사&#8288;전 |
| 로&#8288;컬&#8288;라&#8288;이&#8288;제&#8288;이&#8288;션&nbsp;키 | 데&#8288;이&#8288;터 에&#8288;셋&#8288;의 문&#8288;자&#8288;열 키,<br>String Tables |

### 근거 자료

[스크립트 폴더](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts) · [Character](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Character.cs) · [SoundManager partial](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SoundManager_AudioMixer.cs) · [풀 생성](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SpawnManager.cs)

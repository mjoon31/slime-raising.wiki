[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) | [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 🧩 디자인 패턴 및 코드 구조

> **개발 및 아키텍처** | Slime Raising Wiki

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
| 싱&#8288;글&#8288;턴&nbsp;형&#8288;태&#8288;의&nbsp;접&#8288;근 | UserManager,&nbsp;SoundManager,<br>SceneLoadManager,&nbsp;BattleManager | static&nbsp;Instance&nbsp;제&#8288;공 |
| ScriptableObject&nbsp;데&#8288;이&#8288;터&nbsp;분&#8288;리 | Data,&nbsp;Assets/06_Data | 수&#8288;치&#8288;, &#8288;프&#8288;리&#8288;팹&nbsp;참&#8288;조&#8288;와<br>실&#8288;행&nbsp;로&#8288;직&nbsp;분&#8288;리 |
| 상&#8288;속 | Character&nbsp;→&nbsp;Player&nbsp;/&nbsp;Monster,&nbsp;Prop&nbsp;→&nbsp;Pillar | 공&#8288;통&nbsp;상&#8288;태 &#124; 피&#8288;해&nbsp;처&#8288;리&nbsp;재&#8288;사&#8288;용 |
| 상&#8288;태&nbsp;머&#8288;신 | MonsterAI,&nbsp;Pillar | enum과&nbsp;switch&nbsp;기&#8288;반&nbsp;상&#8288;태&nbsp;처&#8288;리 |
| 오&#8288;브&#8288;젝&#8288;트&nbsp;풀 | SpawnManager,&nbsp;DropManager,&nbsp;DamageTextManager | 빈&#8288;번&#8288;하&#8288;게&nbsp;쓰&#8288;는&nbsp;객&#8288;체&nbsp;재&#8288;사&#8288;용 |
| 이&#8288;벤&#8288;트&nbsp;알&#8288;림 | Character.StatBarChange | 스&#8288;탯&nbsp;변&#8288;경&#8288;을&nbsp;구&#8288;독&#8288;자&#8288;에&#8288;게&nbsp;알&#8288;림 |
| partial&nbsp;클&#8288;래&#8288;스 | SoundManager&nbsp;/&nbsp;SoundManager_AudioMixer | 재&#8288;생&#8288;과&nbsp;믹&#8288;서&nbsp;코&#8288;드&#8288;를&nbsp;파&#8288;일&#8288;로&nbsp;분&#8288;리 |

풀의 생성과 반환 흐름은 [메모리 및 오브젝트 풀링](12-Memory-and-Pooling)을 참고하세요.

## 변경 시 확인할 연결

| 변&#8288;경&nbsp;대&#8288;상 | 함&#8288;께&nbsp;확&#8288;인&#8288;할&nbsp;부&#8288;분 |
|---|---|
| 스&#8288;킬&nbsp;데&#8288;이&#8288;터&nbsp;필&#8288;드 | PlayerSkillManager,&nbsp;PlayerSkillObject,&nbsp;SkillSlotUI |
| 스&#8288;탯&nbsp;enum | Character,&nbsp;Player,&nbsp;PassiveSkillManager,&nbsp;UI |
| 씬&nbsp;enum | Build&nbsp;Settings&nbsp;순&#8288;서,&nbsp;SceneLoading |
| 몬&#8288;스&#8288;터&nbsp;ID | MonsterData,&nbsp;SpawnManager의&nbsp;풀&nbsp;사&#8288;전 |
| 로&#8288;컬&#8288;라&#8288;이&#8288;제&#8288;이&#8288;션&nbsp;키 | 데&#8288;이&#8288;터&nbsp;에&#8288;셋&#8288;의&nbsp;문&#8288;자&#8288;열&nbsp;키,&nbsp;String&nbsp;Tables |

### 근거 자료

[스크립트 폴더](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts) | [Character](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Character.cs) | [SoundManager partial](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SoundManager_AudioMixer.cs) | [풀 생성](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SpawnManager.cs)

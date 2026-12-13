[홈](https://github.com/mjoon31/slime-raising/wiki/Home) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 디자인 패턴 및 코드 구조

> 개발 및 아키텍처

종류마다 달라지는 수치는 데이터에 두고 반복 등장하는 개체는 풀에서 가져옵니다.<br>
설정 변경과 런타임 객체 관리를 나눈 구조입니다.

<p><br></p>

<p><br></p>

## 코드 디렉터리

<div><br></div>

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

<p><br></p>

<p><br></p>

## 구현에서 확인되는 구성 방식

<div><br></div>

| 방식 | 적용 위치 | 동작 |
|---|---|---|
| 싱글턴 형태의 접근 | UserManager, SoundManager,<br>SceneLoadManager, BattleManager | static Instance 제공 |
| ScriptableObject 데이터 분리 | Data, Assets/06_Data | 수치, 프리팹 참조와<br>실행 로직 분리 |
| 상속 | Character → Player / Monster, Prop → Pillar | 공통 상태 &#124; 피해 처리 재사용 |
| 상태 머신 | MonsterAI, Pillar | enum과 switch 기반 상태 처리 |
| 오브젝트 풀 | SpawnManager, DropManager, DamageTextManager | 빈번하게 쓰는 객체 재사용 |
| 이벤트 알림 | Character.StatBarChange | 스탯 변경을 구독자에게 알림 |
| partial 클래스 | SoundManager / SoundManager_AudioMixer | 재생과 믹서 코드를 파일로 분리 |

풀의 생성과 반환 흐름은 [메모리 및 오브젝트 풀링](12-Memory-and-Pooling)을 참고하세요.

<p><br></p>

<p><br></p>

## 상태 변경과 자료구조

<div><br></div>

스탯 값은 캐릭터가 변경하고 체력 표시는 변경 이벤트를 구독합니다.<br>
피해 처리 코드가 UI를 직접 찾지 않아도 표시를 갱신할 수 있습니다.<br>
[캐릭터 상태와 알림](https://github.com/mjoon31/slime-raising/blob/main/Assets/02_Scripts/Characters/Character.cs#L121-L152)

몬스터는 ID로 풀을 찾고, 경험치 잼은 종류별 큐에서 꺼내고 되돌립니다.<br>
같은 재사용 목적이라도 종류별 조회와 인스턴스 대기에 필요한 자료구조가 다릅니다.<br>
[풀의 생성과 정리](12-Memory-and-Pooling)

<p><br></p>

<p><br></p>

## 데이터와 코드의 연결

<div><br></div>

| 설정 항목 | 연결된 코드와 데이터 |
|---|---|
| 스킬 데이터 필드 | PlayerSkillManager, PlayerSkillObject, SkillSlotUI |
| 스탯 enum | Character, Player, PassiveSkillManager, UI |
| 씬 enum | Build Settings 순서, SceneLoading |
| 몬스터 ID | MonsterData, SpawnManager의 풀 사전 |
| 로컬라이제이션 키 | 데이터 에셋의 문자열 키, String Tables |

<p><br></p>

<p><br></p>

### 근거자료 클래스

[Character](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Character.cs) | [SoundManager (AudioMixer)](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SoundManager_AudioMixer.cs) | [SpawnManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SpawnManager.cs)

<p><br></p>

<p><br></p>

### 관련 설정 및 자료

[스크립트 폴더](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts)


다음 문서 | [상태머신 FSM 구현 명세](https://github.com/mjoon31/slime-raising/wiki/08-FSM)

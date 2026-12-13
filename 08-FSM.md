[홈](https://github.com/mjoon31/slime-raising/wiki/Home) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 상태머신 FSM 구현 명세

> 개발 및 아키텍처

몬스터는 공격 거리와 사망 여부에 따라 상태를 바꿉니다.<br>
이동에서 공격으로 전환하는 조건은 아래 상태도와 AI 코드에서 확인할 수 있습니다.

<p><br></p>

<p><br></p>

## 몬스터 FSM

<div><br></div>

`MonsterAI`의 `MonsterState`는 Idle, Move, Attack, Dead로 구성됩니다.

~~~mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Move: 공격 범위 밖
    Idle --> Attack: 공격 범위 안
    Move --> Attack: 공격 범위 진입
    Attack --> Move: 공격 범위 이탈
    Idle --> Dead: 사망 판정
    Move --> Dead: 사망 판정
    Attack --> Dead: 사망 판정
~~~

| 상태 | 확인되는 처리 |
|---|---|
| `Idle` | 이동 정지, 공격 정지 |
| `Move` | 타깃 방향으로 Rigidbody2D 속도 적용 |
| `Attack` | 이동 정지, MonsterAttack.TryAttack 호출 |
| `Dead` | AI 중지, 사망 애니메이션 |

전투가 종료되거나 타깃이 없으면 이동을 중지합니다.<br>
상태 갱신은 타깃 거리와 `MonsterData.attackRange`를 사용합니다.

<p><br></p>

<p><br></p>

## 비석 FSM

<div><br></div>

~~~mermaid
stateDiagram-v2
    [*] --> Base
    Base --> RuneActive: ActivateRune
    RuneActive --> Broken: HP 소진
    RuneActive --> Base: 제한시간 초과
~~~

| 상태 | 표시와 동작 |
|---|---|
| `Base` | 기본 비석 표시, 체력 바 숨김 |
| `RuneActive` | 룬 비석과 체력 바 표시, 피해 허용 |
| `Broken` | 파괴 비석 표시, 성공 시 이벤트 스킬 시작 |

`Pillar.CanTakeDamage()`는 RuneActive 여부를 반환합니다.<br>
두 번째 라운드 인덱스에서 활성화할 때 최대 HP에 2.7배 보정을 적용하는 코드가 있습니다.

<p><br></p>

<p><br></p>

### 근거자료 클래스

[MonsterAI](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Monster/MonsterAi.cs) | [MonsterAttack](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Monster/MonsterAttack.cs) | [Pillar](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Map/Pillar.cs)


[플레이 영상에서 동작 확인](https://mjoon31.github.io/mjoon31/projects/slime-raising/#gameplay)

다음 문서 | [메모리 및 오브젝트 풀링](https://github.com/mjoon31/slime-raising/wiki/12-Memory-and-Pooling)

[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) · [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 🔀 상태머신 FSM 구현 명세

> **개발 및 아키텍처** · Slime Raising Wiki

## 몬스터 FSM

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

| 상&#8288;태 | 확&#8288;인&#8288;되&#8288;는&nbsp;처&#8288;리 |
|---|---|
| Idle | 이&#8288;동 정&#8288;지, 공&#8288;격 정&#8288;지 |
| Move | 타&#8288;깃 방&#8288;향&#8288;으&#8288;로 Rigidbody2D 속&#8288;도 적&#8288;용 |
| Attack | 이&#8288;동 정&#8288;지, MonsterAttack.TryAttack 호&#8288;출 |
| Dead | AI 중&#8288;지, 사&#8288;망 애&#8288;니&#8288;메&#8288;이&#8288;션 |

전투가 종료되거나 타깃이 없으면 이동을 중지합니다. 상태 갱신은 타깃 거리와 `MonsterData.attackRange`를 사용합니다.

## 비석 FSM

~~~mermaid
stateDiagram-v2
    [*] --> Base
    Base --> RuneActive: ActivateRune
    RuneActive --> Broken: HP 소진
    RuneActive --> Base: 제한시간 초과
~~~

| 상&#8288;태 | 표&#8288;시&#8288;와&nbsp;동&#8288;작 |
|---|---|
| Base | 기&#8288;본 비&#8288;석 표&#8288;시, 체&#8288;력 바 숨&#8288;김 |
| RuneActive | 룬 비&#8288;석&#8288;과 체&#8288;력 바 표&#8288;시, 피&#8288;해 허&#8288;용 |
| Broken | 파&#8288;괴 비&#8288;석 표&#8288;시, 성&#8288;공 시 이&#8288;벤&#8288;트 스&#8288;킬 시&#8288;작 |

`Pillar.CanTakeDamage()`는 RuneActive 여부를 반환합니다. 두 번째 라운드 인덱스에서 활성화할 때 최대 HP에 2.7배 보정을 적용하는 코드가 있습니다.

### 근거 자료

[MonsterAI](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Monster/MonsterAi.cs) · [MonsterAttack](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Monster/MonsterAttack.cs) · [Pillar](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Map/Pillar.cs)

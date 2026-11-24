[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) | [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 🎞️ 애니메이션

> **아트 및 에셋** | Slime Raising Wiki

## 애니메이션 구성

플레이어와 몬스터별 Animator Controller 및 Animation Clip이 `Assets/05_Animation/Characters`에 있습니다.  
스크립트 래퍼가 Animator 파라미터를 변경합니다.

| 대&#8288;상 | 스&#8288;크&#8288;립&#8288;트&nbsp;메&#8288;서&#8288;드 | Animator&nbsp;파&#8288;라&#8288;미&#8288;터 |
|---|---|---|
| 플&#8288;레&#8288;이&#8288;어 | SetMove | isMoving — bool |
| 플&#8288;레&#8288;이&#8288;어 | SetDead | isDead — bool |
| 플&#8288;레&#8288;이&#8288;어 | Hit | isHit — trigger |
| 몬&#8288;스&#8288;터 | SetMove | isMoving — bool |
| 몬&#8288;스&#8288;터 | Attack | attack — trigger |
| 몬&#8288;스&#8288;터 | Hit | hit — trigger |
| 몬&#8288;스&#8288;터 | Dead | Dead — trigger |

파라미터는 대소문자를 구분합니다. 플레이어와 몬스터의 피격, 사망 파라미터 이름이 서로 다릅니다.

## 몬스터 방향 반전

`MonsterAnimator.SetFlip`은 `scaleFlip` Transform의 X 스케일 부호를 이동 방향에 맞게 변경합니다.  
이동량이 작으면 방향 갱신을 생략합니다.

### 근거 자료

[애니메이션 폴더](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/05_Animation/Characters) | [PlayerAnimator](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Player/PlayerAnimator.cs) | [MonsterAnimator](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Monster/MonsterAnimator.cs)

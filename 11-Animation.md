[홈](https://github.com/mjoon31/slime-raising/wiki/Home) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 애니메이션

> 아트 및 에셋

이동과 공격에 따라 재생하는 애니메이션을 정리했습니다.<br>
몬스터가 이동 방향과 반대로 보이던 문제는 **몬스터 방향 반전**에서 다룹니다.

<p><br></p>

<p><br></p>

## 애니메이션 구성

<div><br></div>

플레이어와 몬스터별 Animator Controller 및 Animation Clip이 `Assets/05_Animation/Characters`에 있습니다.  
스크립트 래퍼가 Animator 파라미터를 변경합니다.

| 대상 | 스크립트 메서드 | Animator 파라미터 |
|---|---|---|
| 플레이어 | SetMove | isMoving — bool |
| 플레이어 | SetDead | isDead — bool |
| 플레이어 | Hit | isHit — trigger |
| 몬스터 | SetMove | isMoving — bool |
| 몬스터 | Attack | attack — trigger |
| 몬스터 | Hit | hit — trigger |
| 몬스터 | Dead | Dead — trigger |

파라미터는 대소문자를 구분합니다. 플레이어와 몬스터의 피격, 사망 파라미터 이름이 서로 다릅니다.

<p><br></p>

<p><br></p>

## 몬스터 방향 반전

<div><br></div>

`MonsterAnimator.SetFlip`은 `scaleFlip` Transform의 X 스케일 부호를 이동 방향에 맞게 변경합니다.  
이동량이 작으면 방향 갱신을 생략합니다.

<p><br></p>

<p><br></p>

### 근거자료 클래스

[PlayerAnimator](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Player/PlayerAnimator.cs) | [MonsterAnimator](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Monster/MonsterAnimator.cs)

<p><br></p>

<p><br></p>

### 관련 설정 및 자료

[애니메이션 폴더](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/05_Animation/Characters)


[플레이 영상에서 동작 확인](https://mjoon31.github.io/mjoon31/projects/slime-raising/#gameplay)

다음 문서 | [사운드 및 리소스 관리](https://github.com/mjoon31/slime-raising/wiki/13-Audio-and-Resources)

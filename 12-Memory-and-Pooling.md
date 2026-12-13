[홈](https://github.com/mjoon31/slime-raising/wiki/Home) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 메모리 및 오브젝트 풀링

> 개발 및 아키텍처

몬스터를 ID별로 나눠 재사용합니다.<br>
마지막 몬스터를 반환하는 도중에 풀이 비워지지 않도록 정리 시점을 **다음 프레임**으로 미룹니다.

<p><br></p>

<p><br></p>

## 몬스터 풀

<div><br></div>

`SpawnManager`는 몬스터 ID를 키로 `Dictionary<string, IObjectPool<Monster>>`를 관리합니다.

- **생성** — `ObjectPool<Monster>`의 생성 콜백에서 프리팹을 인스턴스화합니다.
- **사용** — `Get`으로 개체를 가져옵니다.
- **반환** — 개체를 비활성화합니다.
- **정리** — 풀을 비울 때 `Destroy`를 호출합니다.

~~~mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 340}}}%%
flowchart TD
    A["웨이브 시작"] --> B["필요한 몬스터 풀<br/>준비"]
    B --> C["Get, 데이터 및 타깃<br/>설정"]
    C --> D["활성 몬스터 등록"]
    D --> E["사망, 풀 반납"]
    E --> F["활성 수 감소"]
    F --> G{"생성 종료 및 활성 수<br/>0?"}
    G -->|아니오| C
    G -->|예| H["다음 프레임에 풀<br/>Clear 및 제거"]
~~~

풀 제거를 한 프레임 뒤로 미뤄 Release 처리 도중 Clear가 겹치는 것을 피하는 구조입니다.

생성이 끝난 ID와 활성 수를 함께 검사하므로 다른 종류의 몬스터가 전투에 남아 있어도 해당 풀만 정리할 수 있습니다.<br>
[종료 조건과 다음 프레임 재검사](https://github.com/mjoon31/slime-raising/blob/main/Assets/02_Scripts/Manager/SpawnManager.cs#L409-L459)

<p><br></p>

<p><br></p>

## 경험치 잼 및 피해량 표시

<div><br></div>

- **경험치 잼** — `DropManager`가 종류별 큐로 재사용하고 활성 잼 수를 제한합니다. 회수한 잼은 비활성화해 해당 큐에 다시 넣습니다.
- **피해량 표시** — `DamageTextManager`가 피해량 텍스트 풀을 관리합니다.

<p><br></p>

<p><br></p>

### 사망 효과의 반환 경로

몬스터가 죽으면 `SpawnDeathEffect`가 효과를 활성화합니다.

> **반환이 실행되지 않는 경로** — 이 메서드는 `ReleaseDeadEffect(effect)`가 반환한 열거자를 실행하거나 순회하지 않습니다. 이 경로에서는 대기 후 비활성화와 큐 재등록이 실행되지 않습니다.

[사망 시 호출](https://github.com/mjoon31/slime-raising/blob/main/Assets/02_Scripts/Characters/Monster/Monster.cs#L247) | [생성과 반환 코드](https://github.com/mjoon31/slime-raising/blob/main/Assets/02_Scripts/Manager/DropManager.cs#L66-L95)

<p><br></p>

<p><br></p>

### 근거자료 클래스

[SpawnManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SpawnManager.cs) | [DropManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/DropManager.cs) | [DamageTextManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/DamageTextManager.cs)


다음 문서 | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

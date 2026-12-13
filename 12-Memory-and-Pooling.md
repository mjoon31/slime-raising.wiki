[홈](https://github.com/mjoon31/slime-raising/wiki/Home) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 메모리 및 오브젝트 풀링

> 개발 및 아키텍처

몬스터는 ID별 풀에서 빌리고 반환합니다. 마지막 반환과 Clear가 겹치지 않도록 풀 정리를 다음 프레임으로 미룹니다.

<p><br></p>

<p><br></p>

## 몬스터 풀

<div><br></div>

`SpawnManager`는 몬스터 ID를 키로 `Dictionary<string, IObjectPool<Monster>>`를 관리합니다. `ObjectPool<Monster>` 생성 콜백에서 프리팹을 인스턴스화하고, 사용 시 Get, 반납 시 비활성화, 풀 정리 시 Destroy를 호출합니다.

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

생성이 끝난 ID와 활성 수를 함께 검사하므로 다른 종류의 몬스터가 전투에 남아 있어도 해당 풀만 정리할 수 있습니다. [종료 조건과 다음 프레임 재검사](https://github.com/mjoon31/slime-raising/blob/main/Assets/02_Scripts/Manager/SpawnManager.cs#L409-L459)

<p><br></p>

<p><br></p>

## 경험치 잼 및 피해량 표시

<div><br></div>

`DropManager`는 경험치 잼을 종류별 Queue로 재사용하고 활성 잼 수를 제한합니다. `DamageTextManager`는 피해량 텍스트 풀을 관리합니다. 경험치 잼은 회수 시 비활성화하고 종류별 큐에 다시 넣습니다.

<p><br></p>

<p><br></p>

### 사망 효과의 반환 경로

몬스터가 죽으면 `SpawnDeathEffect`가 효과를 활성화합니다. 이 메서드는 `ReleaseDeadEffect(effect)`가 돌려주는 열거자를 실행하거나 순회하지 않습니다. 따라서 이 경로에서는 대기 뒤 비활성화와 큐 재등록이 실행되지 않습니다. [사망 시 호출](https://github.com/mjoon31/slime-raising/blob/main/Assets/02_Scripts/Characters/Monster/Monster.cs#L247) | [생성과 반환 코드](https://github.com/mjoon31/slime-raising/blob/main/Assets/02_Scripts/Manager/DropManager.cs#L66-L95)

<p><br></p>

<p><br></p>

### 근거자료 클래스

[SpawnManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SpawnManager.cs) | [DropManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/DropManager.cs) | [DamageTextManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/DamageTextManager.cs)


다음 문서 | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

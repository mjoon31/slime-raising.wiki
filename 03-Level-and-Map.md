[홈](https://github.com/mjoon31/slime-raising/wiki/Home) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 레벨 및 맵 구조 설계

> 게임 기획

한 라운드는 웨이브와 비석 이벤트, 보스 전투로 구성됩니다.<br>
씬이 바뀌는 순서와 몬스터가 등장하는 위치를 구분해 설명합니다.

<p><br></p>

<p><br></p>

## 씬 구성

<div><br></div>

| 순서 | 씬 | 역할 | 빌드 포함 |
|---|---|---|---|
| 0 | Title | 타이틀, 버전, 시작 입력 | 포함 |
| 1 | Loading | 비동기 씬 로딩, 진행 바, 게임 팁 | 포함 |
| 2 | Lobby | 유저 정보, 전투 진입, 영구 강화 UI | 포함 |
| 3 | Battle | 전투, 스킬, 이벤트, 보스 | 포함 |
| 4 | End | 씬 파일 존재 | 비활성화 |

`SceneLoadManager`는 Build Settings에 등록된 씬 인덱스로 씬을 전환합니다.

<p><br></p>

<p><br></p>

## 라운드와 웨이브

<div><br></div>

`RoundData` 안에 `WaveData` 목록을 두며, 각 웨이브가 일반 몬스터 목록과 보스 정보를 참조합니다.<br>
데이터 폴더에는 Round Data 1, Round Data 2가 있습니다.<br>
Round Data 1에는 10개 웨이브가 기록되어 있고 마지막 웨이브에 보스가 설정되어 있습니다.

~~~mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 340}}}%%
flowchart LR
    A["RoundData"] --> B["WaveData 목록"]
    B --> C["일반 몬스터 목록"]
    B --> D["spawnBoss,<br/>bossMonster"]
    C --> E["SpawnManager"]
    D --> E
~~~

`SpawnManager`는 라운드 배열을 순회하며 마지막 라운드 이후 인덱스를 0으로 되돌립니다.<br>
보스는 마지막 웨이브이면서 `spawnBoss`가 참일 때 생성됩니다.

<p><br></p>

<p><br></p>

## 맵과 스폰 위치

<div><br></div>

- 스폰 범위는 `mapMinX / mapMaxX / mapMinY / mapMaxY`로 제한합니다.
- 플레이어와의 최소 거리 판정에 `safeRadius`를 사용합니다.
- 위치 재추첨 횟수에는 상한이 있으므로 안전 거리를 항상 보장하는 구조는 아닙니다.
- 비석은 `PillarManager`가 이벤트 대상으로 선택합니다.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/screenshot_5.jpg" width="280" alt="10번째 웨이브 보스 전투"/></p>

<p><br></p>

<p><br></p>

### 근거자료 클래스

[RoundData / WaveData](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Data/RoundData.cs) | [SpawnManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SpawnManager.cs) | [PillarManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/PillarManager.cs)

<p><br></p>

<p><br></p>

### 관련 설정 및 자료

[첫 라운드 데이터](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/06_Data/Round/Round%20Data%201.asset)


다음 문서 | [밸런싱 및 데이터 테이블 명세](https://github.com/mjoon31/slime-raising/wiki/04-Balance-and-Data)

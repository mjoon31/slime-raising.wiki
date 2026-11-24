[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) | [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 🗺️ 레벨 및 맵 구조 설계

> **게임 기획** | Slime Raising Wiki

## 씬 구성

| 순&#8288;서 | 씬 | 역&#8288;할 | 빌&#8288;드&nbsp;포&#8288;함 |
|---|---|---|---|
| 0 | Title | 타&#8288;이&#8288;틀, 버&#8288;전, 시&#8288;작 입&#8288;력 | 포&#8288;함 |
| 1 | Loading | 비&#8288;동&#8288;기 씬 로&#8288;딩, 진&#8288;행 바, 게&#8288;임 팁 | 포&#8288;함 |
| 2 | Lobby | 유&#8288;저 정&#8288;보, 전&#8288;투 진&#8288;입, 영&#8288;구 강&#8288;화 UI | 포&#8288;함 |
| 3 | Battle | 전&#8288;투, 스&#8288;킬, 이&#8288;벤&#8288;트, 보&#8288;스 | 포&#8288;함 |
| 4 | End | 씬 파&#8288;일 존&#8288;재 | 비&#8288;활&#8288;성&#8288;화 |

`SceneType` 열거형과 Build Settings의 씬 순서를 함께 확인해야 합니다. `SceneLoadManager`는 씬 인덱스를 사용합니다.

## 라운드와 웨이브

`RoundData` 안에 `WaveData` 목록을 두며, 각 웨이브가 일반 몬스터 목록과 보스 정보를 참조합니다. 데이터 폴더에는 Round Data 1, Round Data 2가 있습니다. Round Data 1에는 10개 웨이브가 기록되어 있고 마지막 웨이브에 보스가 설정되어 있습니다.

~~~mermaid
flowchart LR
    A[RoundData] --> B[WaveData 목록]
    B --> C[일반 몬스터 목록]
    B --> D[spawnBoss, bossMonster]
    C --> E[SpawnManager]
    D --> E
~~~

`SpawnManager`는 라운드 배열을 순회하며 마지막 라운드 이후 인덱스를 0으로 되돌립니다. 보스는 마지막 웨이브이면서 `spawnBoss`가 참일 때 생성됩니다.

## 맵과 스폰 위치

- 스폰 범위는 `mapMinX / mapMaxX / mapMinY / mapMaxY`로 제한합니다.
- 플레이어와의 최소 거리 판정에 `safeRadius`를 사용합니다.
- 위치 재추첨 횟수에는 상한이 있으므로 안전 거리를 항상 보장하는 구조는 아닙니다.
- 비석은 `PillarManager`가 이벤트 대상으로 선택합니다.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/screenshot_5.jpg" width="280" alt="10번째 웨이브 보스 전투"/></p>

### 근거 자료

[RoundData / WaveData](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Data/RoundData.cs) | [첫 라운드 데이터](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/06_Data/Round/Round%20Data%201.asset) | [SpawnManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SpawnManager.cs) | [PillarManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/PillarManager.cs)

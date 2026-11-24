[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) | [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# ⚡ 메모리 최적화

> **최적화** | Slime Raising Wiki

## 코드에서 확인되는 자원 관리

| 적&#8288;용&nbsp;위&#8288;치 | 구&#8288;현 |
|---|---|
| SpawnManager | 웨&#8288;이&#8288;브&#8288;에 필&#8288;요&#8288;한 몬&#8288;스&#8288;터 풀 준&#8288;비, 사&#8288;용 종&#8288;료 후 풀 제&#8288;거 |
| SpawnManager | 일&#8288;반 몬&#8288;스&#8288;터 생&#8288;성 시 활&#8288;성 개&#8288;체 수 제&#8288;한 검&#8288;사 |
| DropManager | 경&#8288;험&#8288;치 보&#8288;석 큐 재&#8288;사&#8288;용, 활&#8288;성 개&#8288;수 상&#8288;한 |
| DamageTextManager | 피&#8288;해&#8288;량 표&#8288;시 객&#8288;체 풀 |
| BattleManager | 전&#8288;투 종&#8288;료 시 스&#8288;폰, 스&#8288;킬, 드&#8288;롭, 피&#8288;해&#8288;량 정&#8288;리 호&#8288;출 |
| SoundManager | 효&#8288;과&#8288;음 호&#8288;출 간&#8288;격 제&#8288;한 |

## 코드 기본값

| 설&#8288;정 | 선&#8288;언&nbsp;기&#8288;본&#8288;값 | 의&#8288;미 |
|---|---:|---|
| SpawnManager.&#8288;maxActiveMonsterCount | 80 | 일&#8288;반 몬&#8288;스&#8288;터 스&#8288;폰 제&#8288;한 검&#8288;사&#8288;에 사&#8288;용&#8288;하&#8288;는 활&#8288;성 수 기&#8288;준 |
| SpawnManager.&#8288;poolSize | 5 | ObjectPool 기&#8288;본 용&#8288;량 인&#8288;수 |
| SpawnManager.&#8288;maxPoolSize | 30 | 풀&#8288;에 보&#8288;관&#8288;하&#8288;는 비&#8288;활&#8288;성 객&#8288;체&#8288;의 최&#8288;대 크&#8288;기 인&#8288;수 |
| DropManager.&#8288;startPoolSize | 25 | 초&#8288;기 보&#8288;석, 사&#8288;망 이&#8288;펙&#8288;트 생&#8288;성 수 |
| DropManager.&#8288;maxActiveGemCount | 60 | 활&#8288;성 경&#8288;험&#8288;치 보&#8288;석 제&#8288;한 |

Inspector에 직렬화된 값은 위 선언 기본값과 다를 수 있습니다. 풀의 최대 보관 크기는 전체 활성 몬스터 수 상한과 별개입니다.

### 근거 자료

[스폰 및 풀 설정](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SpawnManager.cs) | [보석 제한](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/DropManager.cs) | [전투 종료 정리](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/BattleManager.cs)

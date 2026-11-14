[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) · [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# ⚡ 프로파일러 및 메모리 최적화

> **빌드 최적화 및 QA** · Slime Raising Wiki

## 코드에서 확인되는 자원 관리

| 적용 위치 | 구현 |
|---|---|
| SpawnManager | 웨이브에 필요한 몬스터 풀 준비, 사용 종료 후 풀 제거 |
| SpawnManager | 일반 몬스터 생성 시 활성 개체 수 제한 검사 |
| DropManager | 경험치 보석 큐 재사용, 활성 개수 상한 |
| DamageTextManager | 피해량 표시 객체 풀 |
| BattleManager | 전투 종료 시 스폰·스킬·드롭·피해량 정리 호출 |
| SoundManager | 효과음 호출 간격 제한 |

## 코드 기본값

| 설정 | 선언 기본값 | 의미 |
|---|---:|---|
| SpawnManager.maxActiveMonsterCount | 80 | 일반 몬스터 스폰 제한 검사에 사용하는 활성 수 기준 |
| SpawnManager.poolSize | 5 | ObjectPool 기본 용량 인수 |
| SpawnManager.maxPoolSize | 30 | 풀에 보관하는 비활성 객체의 최대 크기 인수 |
| DropManager.startPoolSize | 25 | 초기 보석·사망 이펙트 생성 수 |
| DropManager.maxActiveGemCount | 60 | 활성 경험치 보석 제한 |

Inspector에 직렬화된 값은 위 선언 기본값과 다를 수 있습니다. 풀의 최대 보관 크기는 전체 활성 몬스터 수 상한과 별개입니다.

## Profiler 캡처

## 최적화 전후 비교

| 측정 항목 | 변경 전 | 변경 후 | 기기 및 조건 |
|---|---|---|---|
| FPS | | | |
| CPU frame time | | | |
| GC Alloc | | | |
| 메모리 사용량 | | | |

## 측정 결론

### 근거 자료

[스폰 및 풀 설정](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SpawnManager.cs) · [보석 제한](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/DropManager.cs) · [전투 종료 정리](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/BattleManager.cs)

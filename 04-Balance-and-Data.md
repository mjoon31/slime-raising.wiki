[홈](https://github.com/mjoon31/slime-raising/wiki/Home) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 밸런싱 및 데이터 테이블 명세

> 게임 기획

스킬의 레벨별 수치와 몬스터, 라운드, 영구 강화 데이터를 정리했습니다.

**데이터테이블 PDF** | [미리보기](https://github.com/mjoon31/mjoon31/blob/main/docs/assets/resources/slime-raising/data-tables.pdf) | [다운로드](https://github.com/mjoon31/mjoon31/raw/refs/heads/main/docs/assets/resources/slime-raising/data-tables.pdf)

<p><br></p>

<p><br></p>

## 데이터 구조

<div><br></div>

| 데이터 | 주요 필드 | 용도 |
|---|---|---|
| `ActiveSkillData` | skillType, skillPrefab, maxLevel, count, damage, range, radius, speed, hitInterval, duration, cooldown | 액티브 스킬 |
| `PassiveSkillData` | passiveType, maxLevel, valuePerLevel | 패시브 성장 |
| `MonsterData` | monsterID, monsterType, prefab, maxHp, atk, def, moveSpeed, attackRange, attackCooldown, rewardExp | 일반, 보스 몬스터 |
| RoundData / WaveData | roundNumber, waves, normalMonsters, spawnBoss, bossMonster | 라운드, 웨이브 |
| `AbilityData` | abilityType, unlockLevel, unlockCost, bonusValue | 영구 강화 |
| `PropData` | propID, propType, prefab, maxHp | 맵 오브젝트 |
| `ExpGemData` | prefab, minExp | 경험치 잼 구간 |
| `UserData` | userName, userLevel, userExp, userMaxExp, gold | 유저 상태 |

`UserData`는 직렬화 가능한 일반 클래스이며 나머지 표의 데이터 에셋은 ScriptableObject 기반입니다.

<p><br></p>

<p><br></p>

## 스킬 레벨 데이터 예시

<div><br></div>

아래는 `ActiveSkillData_Electric Ball.asset`에 저장된 값입니다.<br>
패시브, 어빌리티 등으로 보정되기 전 데이터입니다.

| 항목 | Lv.1 | Lv.2 | Lv.3 | Lv.4 | Lv.5 |
|---|---:|---:|---:|---:|---:|
| `count` | 1 | 2 | 3 | 4 | 5 |
| `damage` | 45 | 50 | 65 | 80 | 95 |
| `range` | 7 | 7.5 | 8 | 8.5 | 9 |
| `radius` | 2 | 2.25 | 2.5 | 2.75 | 3 |
| `speed` | 180 | 190 | 200 | 210 | 220 |
| `hitInterval` | 0.25 | 0.22 | 0.2 | 0.15 | 0.1 |

`PlayerSkillManager`는 레벨별 배열에 `currentLevel - 1` 인덱스로 접근합니다.

<p><br></p>

<p><br></p>

## 코드에서 확인되는 성장과 보상 수식

<div><br></div>

| 항목 | 처리 |
|---|---|
| 기본 피해 | max(1, 입력 피해 − 방어력) |
| 플레이어 최종 피해 | 기본 피해 × (1 − 피해 감소율), 이후 최소 1 보장 |
| 전투 레벨업 | 최대 HP +250, 증가한 최대 HP의 절반만큼 회복 |
| 전투 필요 경험치 | 이전 필요 경험치 × 1.5 |
| 유저 필요 경험치 | 이전 필요 경험치 × 1.5 |
| 보상 골드 | 처치 수 |
| 보상 유저 경험치 | 처치 수 ÷ 5의 정수 몫 |

이 수식은 확인한 코드 기준입니다.<br>
Inspector에 저장된 시작 능력치와 스킬 데이터가 실제 플레이 값에 영향을 줍니다.

<p><br></p>

<p><br></p>

### 근거자료 클래스

[Character](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Character.cs) | [Player](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Player/Player.cs) | [UserData](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Data/UserData.cs) | [BattleManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/BattleManager.cs)

<p><br></p>

<p><br></p>

### 관련 설정 및 자료

[데이터 클래스](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Data) | [Electric Ball 에셋](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/06_Data/Skill/Player/Active/ActiveSkillData_Electric%20Ball.asset)


다음 문서 | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

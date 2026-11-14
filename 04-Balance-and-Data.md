[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) · [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 📊 밸런싱 및 데이터 테이블 명세

> **게임 기획** · Slime Raising Wiki

**📄 데이터테이블 PDF** · [미리보기](https://github.com/mjoon31/mjoon31/blob/main/docs/assets/resources/slime-raising/data-tables.pdf) · [다운로드](https://github.com/mjoon31/mjoon31/raw/refs/heads/main/docs/assets/resources/slime-raising/data-tables.pdf)

## 데이터 구조

| 데이터 | 주요 필드 | 용도 |
|---|---|---|
| ActiveSkillData | skillType, skillPrefab, maxLevel, count, damage, range, radius, speed, hitInterval, duration, cooldown | 액&#8288;티&#8288;브&nbsp;스&#8288;킬 |
| PassiveSkillData | passiveType, maxLevel, valuePerLevel | 패&#8288;시&#8288;브&nbsp;성&#8288;장 |
| MonsterData | monsterID, monsterType, prefab, maxHp, atk, def, moveSpeed, attackRange, attackCooldown, rewardExp | 일&#8288;반&#8288;·&#8288;보&#8288;스&nbsp;몬&#8288;스&#8288;터 |
| RoundData / WaveData | roundNumber, waves, normalMonsters, spawnBoss, bossMonster | 라&#8288;운&#8288;드&#8288;·&#8288;웨&#8288;이&#8288;브 |
| AbilityData | abilityType, unlockLevel, unlockCost, bonusValue | 영&#8288;구&nbsp;강&#8288;화 |
| PropData | propID, propType, prefab, maxHp | 맵&nbsp;오&#8288;브&#8288;젝&#8288;트 |
| ExpGemData | prefab, minExp | 경&#8288;험&#8288;치&nbsp;보&#8288;석&nbsp;구&#8288;간 |
| UserData | userName, userLevel, userExp, userMaxExp, gold | 유&#8288;저&nbsp;상&#8288;태 |

`UserData`는 직렬화 가능한 일반 클래스이며 나머지 표의 데이터 에셋은 ScriptableObject 기반입니다.

## 스킬 레벨 데이터 예시

아래는 `ActiveSkillData_Electric Ball.asset`에 저장된 값입니다. 패시브·어빌리티 등으로 보정되기 전 데이터입니다.

| 항목 | Lv.1 | Lv.2 | Lv.3 | Lv.4 | Lv.5 |
|---|---:|---:|---:|---:|---:|
| count | 1 | 2 | 3 | 4 | 5 |
| damage | 45 | 50 | 65 | 80 | 95 |
| range | 7 | 7.5 | 8 | 8.5 | 9 |
| radius | 2 | 2.25 | 2.5 | 2.75 | 3 |
| speed | 180 | 190 | 200 | 210 | 220 |
| hitInterval | 0.25 | 0.22 | 0.2 | 0.15 | 0.1 |

`PlayerSkillManager`는 레벨별 배열에 `currentLevel - 1` 인덱스로 접근합니다.

## 코드에서 확인되는 성장·보상 수식

| 항목 | 처리 |
|---|---|
| 기본 피해 | max(1, 입력 피해 − 방어력) |
| 플레이어 최종 피해 | 기본 피해 × (1 − 피해 감소율), 이후 최소 1 보장 |
| 전투 레벨업 | 최대 HP +250, 증가한 최대 HP의 절반만큼 회복 |
| 전투 필요 경험치 | 이전 필요 경험치 × 1.5 |
| 유저 필요 경험치 | 이전 필요 경험치 × 1.5 |
| 보상 골드 | 처치 수 |
| 보상 유저 경험치 | 처치 수 ÷ 5의 정수 몫 |

이 수식은 확인한 코드 기준입니다. Inspector에 저장된 시작 능력치와 스킬 데이터가 실제 플레이 값에 영향을 줍니다.

### 근거 자료

[데이터 클래스](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Data) · [Electric Ball 에셋](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/06_Data/Skill/Player/Active/ActiveSkillData_Electric%20Ball.asset) · [피해 계산](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Character.cs) · [전투 성장](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Player/Player.cs) · [유저 성장](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Data/UserData.cs) · [보상 계산](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/BattleManager.cs)

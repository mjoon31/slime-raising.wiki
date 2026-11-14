[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) · [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# ♻️ 메모리 및 팩토리 패턴구조

> **개발 및 아키텍처** · Slime Raising Wiki

## 몬스터 풀

`SpawnManager`는 몬스터 ID를 키로 `Dictionary<string, IObjectPool<Monster>>`를 관리합니다. `ObjectPool<Monster>` 생성 콜백에서 프리팹을 인스턴스화하고, 사용 시 Get, 반납 시 비활성화, 풀 정리 시 Destroy를 호출합니다.

~~~mermaid
flowchart TD
    A[웨이브 시작] --> B[필요한 몬스터 풀 준비]
    B --> C[Get · 데이터 및 타깃 설정]
    C --> D[활성 몬스터 등록]
    D --> E[사망 · 풀 반납]
    E --> F[활성 수 감소]
    F --> G{생성 종료 및 활성 수 0?}
    G -->|아니오| C
    G -->|예| H[다음 프레임에 풀 Clear 및 제거]
~~~

풀 제거를 한 프레임 뒤로 미뤄 Release 처리 도중 Clear가 겹치는 것을 피하는 구조입니다.

## 생성과 초기화

| 대상 | 생성 책임 |
|---|---|
| 몬스터 | SpawnManager의 CreateMonsterPool / SpawnMonster |
| 신규 플레이어 스킬 | SkillSelectUI에서 GameObject와 PlayerSkillManager 생성 |
| 스킬 오브젝트 | PlayerSkillManager.CreateSkill |
| 이벤트 스킬 매니저 | EventManager.CreateSkillManager |

현재 구현은 매니저 내부 메서드와 생성 콜백을 사용합니다. 별도 Factory 인터페이스나 팩토리 클래스 계층의 명세는 아래에 비워 두었습니다.

## 경험치 보석 및 피해량 표시

`DropManager`는 경험치 보석을 종류별 Queue로 재사용하고 활성 보석 수를 제한합니다. `DamageTextManager`는 피해량 텍스트 풀을 관리합니다. 모든 스킬·이펙트에 같은 풀 구현이 적용된 것은 아닙니다.

## 팩토리 클래스 설계 명세

### 근거 자료

[몬스터 풀](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SpawnManager.cs) · [보석 큐](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/DropManager.cs) · [피해량 표시](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/DamageTextManager.cs) · [스킬 생성](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/UI/SkillSlot/SkillSelectUI.cs)

[홈](https://github.com/mjoon31/slime-raising/wiki/Home) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 트러블슈팅 및 이슈 해결

> 트러블슈팅

첫 전투 진입, 몬스터의 표시 방향, 전투 종료 시 풀 정리 문제를 수정 코드와 연결했습니다.<br>
아래 이력 표에서 날짜별 커밋과 이슈를 확인할 수 있습니다.

<p><br></p>

<p><br></p>

## 첫 실행의 씬 전환

<div><br></div>

- **현상** — 첫 설치 후 전투에 들어갈 때 로딩 화면을 건너뛰었습니다.
- **수정** — 로딩 코루틴에서 안내 문구를 준비하는 순서와 비동기로 불러온 씬을 활성화하는 순서를 조정했습니다.

[변경 코드](https://github.com/mjoon31/slime-raising/commit/cb94828abd37adfc49d1c7e11b77d157d4ae0343)

<p><br></p>

<p><br></p>

## 몬스터 좌우 반전

<div><br></div>

- **현상** — 몬스터의 이동 방향과 화면에 보이는 방향이 달랐습니다.
- **수정** — `MonsterAnimator`에서 좌우 방향을 결정하는 스케일 부호를 바꿨습니다.

[수정 내역](https://github.com/mjoon31/slime-raising/commit/8f75674664926a8bc33aed58921a5398cf2843c6)

<p><br></p>

<p><br></p>

## 전투 종료 시 몬스터 풀 정리

<div><br></div>

- **원인** — 마지막 개체를 반환하는 콜백 안에서 풀을 비우면 반환과 정리가 겹칩니다.
- **수정** — 생성이 끝난 ID를 한 번만 예약합니다. 다음 프레임에 활성 개체 수를 다시 확인한 뒤 풀을 비웁니다.

[풀 정리 코드](https://github.com/mjoon31/slime-raising/blob/main/Assets/02_Scripts/Manager/SpawnManager.cs#L409-L459)

<p><br></p>

<p><br></p>

## 커밋에서 확인되는 수정 이력

<div><br></div>

문제별 수정 내용과 해당 커밋입니다.

| 기록일 | 현상과 수정 | 근거 |
| --- | --- | --- |
| 2026.11.06 | 몬스터 좌우 반전 → scale 방향 반전 수정 | [8f75674](https://github.com/mjoon31/slime-raising/commit/8f75674664926a8bc33aed58921a5398cf2843c6) &#124; [#5](https://github.com/mjoon31/slime-raising/issues/5) |
| 2026.10.05 | 첫 실행 시 로딩 씬을 거치지 않고 배틀 진입 → 씬 진입 흐름 수정 | [cb94828](https://github.com/mjoon31/slime-raising/commit/cb94828abd37adfc49d1c7e11b77d157d4ae0343) &#124; [#4](https://github.com/mjoon31/slime-raising/issues/4) |
| 2026.09.30 | 웨이브 UI에 11이 표시됨 → 10으로 표기 수정 | [cc71fac](https://github.com/mjoon31/slime-raising/commit/cc71fac72e4ee8fb3823d13159ab6fff5cc42113) &#124; [#1](https://github.com/mjoon31/slime-raising/issues/1) |
| 2026.09.30 | 보상 UI 잘림, 타이틀 로고 늘어짐 → 표시 수정 기록 | [cc71fac](https://github.com/mjoon31/slime-raising/commit/cc71fac72e4ee8fb3823d13159ab6fff5cc42113) &#124; [#2](https://github.com/mjoon31/slime-raising/issues/2) |
| 2026.09.30 | 배틀 시작 전 스킬 선택 시 BGM 미재생 → 재생 문제 수정 기록 | [cc71fac](https://github.com/mjoon31/slime-raising/commit/cc71fac72e4ee8fb3823d13159ab6fff5cc42113) &#124; [#3](https://github.com/mjoon31/slime-raising/issues/3) |

<p><br></p>

<p><br></p>

## GitHub 이슈

<div><br></div>

[이슈 목록](https://github.com/mjoon31/slime-raising/issues) | [버그 제보](https://github.com/mjoon31/slime-raising/issues/new)


다음 문서 | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

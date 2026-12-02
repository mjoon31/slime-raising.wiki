[홈](https://github.com/mjoon31/slime-raising/wiki/Home) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 전체 목차

## 게임 기획

- [기획서](https://github.com/mjoon31/slime-raising/wiki/01-Game-Design) | 한 판의 생존과 다음 판의 영구 성장을 연결한 모바일 액션 로그라이크입니다.
- [코어 루프 및 시스템 기획](https://github.com/mjoon31/slime-raising/wiki/02-Core-Loop) | 전투 중 스킬 선택과 전투 후 영구 강화는 서로 다른 시간 단위로 성장 선택을 제공합니다.
- [레벨 및 맵 구조 설계](https://github.com/mjoon31/slime-raising/wiki/03-Level-and-Map) | 웨이브와 비석 이벤트, 보스 전투가 한 라운드의 진행을 나눕니다.
- [밸런싱 및 데이터 테이블 명세](https://github.com/mjoon31/slime-raising/wiki/04-Balance-and-Data) | 아래 수치는 데이터에 기록한 설정값입니다. 난이도나 성장 속도의 실측 결과는 별도로 확인해야 합니다.

## 개발 및 아키텍처

- [전체 시스템 아키텍처](https://github.com/mjoon31/slime-raising/wiki/06-System-Architecture) | 전투 진행과 생성, 보상 처리를 나눠 웨이브가 끝날 때 활성 몬스터와 다음 상태를 함께 확인합니다.
- [디자인 패턴 및 코드 구조](https://github.com/mjoon31/slime-raising/wiki/07-Patterns-and-Code) | 종류마다 달라지는 수치는 데이터에 두고 반복 등장하는 개체는 풀에서 가져옵니다. 설정 변경과 런타임 객체 관리를 나눈 구조입니다.
- [상태머신 FSM 구현 명세](https://github.com/mjoon31/slime-raising/wiki/08-FSM) | 몬스터는 공격 거리와 사망 여부에 따라 상태를 전환합니다. 이동에서 공격으로 바뀌는 조건을 실제 AI 코드와 함께 확인할 수 있습니다.
- [메모리 및 오브젝트 풀링](https://github.com/mjoon31/slime-raising/wiki/12-Memory-and-Pooling) | 몬스터는 ID별 풀에서 빌리고 반환합니다. 마지막 반환과 Clear가 겹치지 않도록 풀 정리를 다음 프레임으로 미룹니다.

## 아트 및 에셋

- [에셋 폴더 구성](https://github.com/mjoon31/slime-raising/wiki/10-Assets) | 폴더별 에셋 구성과 프로젝트 안에서 사용하는 위치를 설명합니다. 폴더 경로만으로 개별 에셋 제작자를 판정할 수 없습니다.
- [애니메이션](https://github.com/mjoon31/slime-raising/wiki/11-Animation) | 이동과 공격에 맞춰 재생하는 동작과 몬스터 좌우 방향의 수정 기록을 확인합니다.
- [사운드 및 리소스 관리](https://github.com/mjoon31/slime-raising/wiki/13-Audio-and-Resources) | 씬의 진행 시점에 맞춰 BGM을 재생하고 설정을 유지하는 구조입니다.

## 최적화

- [전투 자원 관리](https://github.com/mjoon31/slime-raising/wiki/14-Profiling-and-Optimization) | 활성 개체 수를 제한하고 전투 종료 때 자원을 회수하는 전략을 다룹니다. 프레임 시간이나 메모리의 전후 측정치는 공개 기록에 없습니다.

## 트러블슈팅

- [트러블슈팅 및 이슈 해결](https://github.com/mjoon31/slime-raising/wiki/19-Troubleshooting) | 첫 실행 씬과 몬스터 방향 등 실제 이슈를 해당 수정 커밋과 연결했습니다.

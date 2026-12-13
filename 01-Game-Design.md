[홈](https://github.com/mjoon31/slime-raising/wiki/Home) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 기획서

> 게임 기획

한 판의 생존과 다음 판의 영구 성장을 연결한 모바일 액션 로그라이크입니다.

**기획서 PDF** | [미리보기](https://github.com/mjoon31/mjoon31/blob/main/docs/assets/resources/slime-raising/game-design.pdf) | [다운로드](https://github.com/mjoon31/mjoon31/raw/refs/heads/main/docs/assets/resources/slime-raising/game-design.pdf)

<p><br></p>

<p><br></p>

## 게임 개요

<div><br></div>

| 항목 | 내용 |
|---|---|
| 프로젝트 | 슬라임키우기, Slime Raising |
| 장르 | 2D 모바일 뱀서라이크 / 액션 로그라이크 RPG |
| 플랫폼 | Android |
| 개발 형태 | 개인 프로젝트 |
| 개발 기간 | 2026.03.18 ~ 2026.09.30 — README 기재 |
| 엔진 / 언어 | Unity 2022.3.60f1 / C# |

슬라임이 몬스터를 처치하고 경험치를 모으며, 무작위로 제시되는 액티브 스킬과 패시브 능력을 선택해 성장하는 게임입니다.   
전투에서 획득한 보상은 로비의 영구 능력 강화로 이어집니다.

<p><br></p>

<p><br></p>

## 구현된 콘텐츠

<div><br></div>

| 콘텐츠 | 확인되는 구현 |
|---|---|
| 전투 | 플레이어 이동, 피격, 몬스터 AI, 자동 스킬 공격 |
| 전투 중 성장 | 경험치 획득, 레벨업, 스킬 선택 |
| 진행 | 라운드, 웨이브, 비석 이벤트, 보스 |
| 전투 밖 성장 | 유저 레벨, 골드, 어빌리티 구매 및 저장 |
| 편의 기능 | 일시정지, 사운드 설정, 조이스틱, 피해량 표시 설정, 한국어, 영어 |

<p><br></p>

<p><br></p>

## 게임 화면

<div><br></div>

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/screenshot_1.jpg" width="230" alt="로비"/>
<img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/screenshot_2.jpg" width="230" alt="전투"/>
<img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/screenshot_6.jpg" width="230" alt="영구 능력 강화"/>
</p>

<p><br></p>

<p><br></p>

### 근거자료 클래스

[Player](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Characters/Player/Player.cs) | [UserManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/UserManager.cs)

<p><br></p>

<p><br></p>

### 관련 설정 및 자료

[프로젝트 README](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/README.md)


다음 문서 | [코어 루프 및 시스템 기획](https://github.com/mjoon31/slime-raising/wiki/02-Core-Loop)

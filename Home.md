<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/AppIcon.png" width="150" alt="슬라임키우기 앱 아이콘"/>
</p>

<h1 align="center">슬라임키우기</h1>
<p align="center"><strong>SLIME RAISING · PROJECT WIKI</strong></p>
<p align="center">작은 슬라임의 전투, 선택, 그리고 성장.</p>
<p align="center"><strong>Unity 2022.3.60f1 &nbsp; · &nbsp; C# &nbsp; · &nbsp; Android &nbsp; · &nbsp; 개인 개발</strong></p>

<p align="center">
<a href="https://github.com/mjoon31/slime-raising">저장소</a> &nbsp; / &nbsp;
<a href="https://github.com/mjoon31/slime-raising/wiki/Contents">전체 목차</a> &nbsp; / &nbsp;
<a href="https://github.com/mjoon31/slime-raising/wiki/06-System-Architecture">시스템 구조</a> &nbsp; / &nbsp;
<a href="https://github.com/mjoon31/slime-raising/wiki/19-Troubleshooting">트러블슈팅</a>
</p>

---

## 🎮 프로젝트 소개

**슬라임키우기**는 슬라임을 조작해 몬스터를 처치하고, 무작위 스킬 조합으로 성장하는 **2D 모바일 뱀서라이크 액션 로그라이크 RPG**입니다. 웨이브와 비석 이벤트, 보스 전투를 거치며 얻은 보상은 다음 전투를 위한 영구 능력 강화로 이어집니다.

기획부터 캐릭터·전투·스킬·진행·UI·사운드·로컬 저장까지 직접 구현한 개인 프로젝트입니다.

| 장르 | 플랫폼 | 개발 형태 | 개발 기간 |
|---|---|---|---|
| 2D 액션 로그라이크 RPG | Android | 개인 프로젝트 | 2026.03.18 ~ 2026.09.30 |

개발 기간은 [README](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/README.md) 기재 기준입니다. 이후 수정 이력은 저장소 커밋에서 확인할 수 있습니다.

## 🖼️ 게임 미리보기

<table>
<tr>
<th align="center">로비</th>
<th align="center">전투</th>
<th align="center">스킬 선택</th>
</tr>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/screenshot_1.jpg" width="210" alt="로비 화면"/></td>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/screenshot_2.jpg" width="210" alt="전투 화면"/></td>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/screenshot_3.jpg" width="210" alt="스킬 선택 화면"/></td>
</tr>
<tr>
<th align="center">비석 이벤트</th>
<th align="center">보스 전투</th>
<th align="center">영구 능력 강화</th>
</tr>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/screenshot_4.jpg" width="210" alt="비석 이벤트 화면"/></td>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/screenshot_5.jpg" width="210" alt="보스 전투 화면"/></td>
<td align="center"><img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/screenshot_6.jpg" width="210" alt="능력 강화 화면"/></td>
</tr>
</table>

**플레이 영상**
[▶ 영상 01](https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/videos/Gameplay_Video_1.mp4) · [▶ 영상 02](https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/videos/Gameplay_Video_2.mp4) · [▶ 영상 03](https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/videos/Gameplay_Video_3.mp4) · [▶ 영상 04](https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/videos/Gameplay_Video_4.mp4)

## 🔄 게임 진행 흐름

~~~mermaid
flowchart LR
    A[로비] --> B[전투 · 스킬 선택]
    B --> C[몬스터 처치 · 경험치]
    C --> D[레벨업 · 스킬 조합]
    D --> B
    B --> E[이벤트 · 보스]
    E --> F[결과 · 보상]
    F --> G[영구 강화]
    G --> A
~~~

## 📖 프로젝트 문서

| 분야 | 살펴볼 내용 | 바로가기 |
|---|---|---|
| 🎮 게임 기획 | 게임 개요, 코어 루프, 맵·라운드, 밸런스 데이터 | [기획서](https://github.com/mjoon31/slime-raising/wiki/01-Game-Design) |
| 🏗️ 개발 및 아키텍처 | 환경, 시스템 구성, 코드 구조, FSM, 메모리, UI 아키텍처 | [시스템 구조](https://github.com/mjoon31/slime-raising/wiki/06-System-Architecture) |
| 🎨 아트 및 에셋 | 폴더 분류, 애니메이션, 사운드, 로컬라이제이션 | [에셋](https://github.com/mjoon31/slime-raising/wiki/10-Assets) |
| 📦 빌드 최적화 및 QA | 풀링·활성 수 제한, Android 빌드, 테스트 기록 | [최적화](https://github.com/mjoon31/slime-raising/wiki/14-Profiling-and-Optimization) |
| 📐 규약 및 트러블슈팅 | 코딩 규약, Git 관리, 실제 수정 이력 | [수정 이력](https://github.com/mjoon31/slime-raising/wiki/19-Troubleshooting) |

[📚 전체 목차 열기](https://github.com/mjoon31/slime-raising/wiki/Contents)

## 🔍 구현에서 살펴볼 지점

- **데이터 분리** — ScriptableObject로 몬스터·스킬·라운드·강화 정보를 관리합니다.
- **상태 기반 동작** — 몬스터의 이동·공격·사망과 비석 이벤트 상태를 구분합니다.
- **객체 재사용** — 몬스터·경험치 보석·피해량 텍스트에 풀 구조를 적용합니다.
- **반복 성장** — 전투 레벨과 유저 레벨을 구분하고, 보상과 영구 강화를 연결합니다.
- **공통 기능** — 씬 전환, 사운드 설정, 한국어·영어, PlayerPrefs 저장을 구현합니다.

## 📌 문서 기준

이 위키는 프로젝트 README, 코드, 데이터 에셋, 커밋 기록과 로컬 게임 화면·영상을 바탕으로 작성했습니다. 코드 설명의 기준은 [main · 8f75674](https://github.com/mjoon31/slime-raising/commit/8f75674664926a8bc33aed58921a5398cf2843c6)입니다. 코드 구조도는 확인된 구현을 요약해 작성했습니다.

자료가 없는 항목은 제목 또는 빈 표로 남겨 두었습니다. 선언 기본값과 Inspector 설정값은 구분하며, 성능 측정치·QA 통과 결과·미확인 기능은 작성하지 않았습니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/AppIcon.png" width="150" alt="슬라임키우기 앱 아이콘"/>
</p>

<h1 align="center">슬라임키우기</h1>
<p align="center"><strong>SLIME RAISING, PROJECT WIKI</strong></p>
<p align="center">작은 슬라임의 전투, 선택, 그리고 성장.</p>
<p align="center"><strong>Unity 2022.3.60f1 &nbsp;, &nbsp; C# &nbsp;, &nbsp; Android &nbsp;, &nbsp; 개인 개발</strong></p>

<p align="center">
<a href="https://github.com/mjoon31/slime-raising">저장소</a> &nbsp; / &nbsp;
<a href="https://github.com/mjoon31/slime-raising/wiki/Contents">전체 목차</a> &nbsp; / &nbsp;
<a href="https://github.com/mjoon31/slime-raising/wiki/06-System-Architecture">시스템 구조</a> &nbsp; / &nbsp;
<a href="https://github.com/mjoon31/slime-raising/wiki/19-Troubleshooting">트러블슈팅</a>
</p>

---

## 🎮 프로젝트 소개

**슬라임키우기**는 슬라임을 조작해 몬스터를 처치하고, 무작위 스킬 조합으로 성장하는 **2D 모바일 뱀서라이크 액션 로그라이크 RPG**입니다. 웨이브와 비석 이벤트, 보스 전투를 거치며 얻은 보상은 다음 전투를 위한 영구 능력 강화로 이어집니다.

기획부터 캐릭터, 전투, 스킬, 진행, UI, 사운드, 로컬 저장까지 직접 구현한 개인 프로젝트입니다.

**📄 소개문서 PDF** | [미리보기](https://github.com/mjoon31/mjoon31/blob/main/docs/assets/resources/slime-raising/introduction.pdf) | [다운로드](https://github.com/mjoon31/mjoon31/raw/refs/heads/main/docs/assets/resources/slime-raising/introduction.pdf)

| 장&#8288;르 | 플&#8288;랫&#8288;폼 | 개&#8288;발&nbsp;형&#8288;태 | 개&#8288;발&nbsp;기&#8288;간 |
|---|---|---|---|
| 2D&nbsp;액&#8288;션&nbsp;로&#8288;그&#8288;라&#8288;이&#8288;크&nbsp;RPG | Android | 개&#8288;인 프&#8288;로&#8288;젝&#8288;트 | 2026.03.18 ~ 2026.09.30 |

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
[▶ 영상 01](https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/videos/Gameplay_Video_1.mp4) | [▶ 영상 02](https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/videos/Gameplay_Video_2.mp4) | [▶ 영상 03](https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/videos/Gameplay_Video_3.mp4) | [▶ 영상 04](https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/videos/Gameplay_Video_4.mp4)

## 🔄 게임 진행 흐름

~~~mermaid
flowchart TD
    A[로비] --> B[전투, 스킬 선택]
    B --> C[몬스터 처치, 경험치]
    C --> D[레벨업, 스킬 조합]
    D --> B
    B --> E[이벤트, 보스]
    E --> F[결과, 보상]
    F --> G[영구 강화]
    G --> A
~~~

## 📖 프로젝트 문서

| 분&#8288;야 | 살&#8288;펴&#8288;볼&nbsp;내&#8288;용 | 바&#8288;로&#8288;가&#8288;기 |
|---|---|---|
| 🎮&nbsp;게&#8288;임&nbsp;기&#8288;획 | 게&#8288;임 개&#8288;요, 코&#8288;어 루&#8288;프, 맵, 라&#8288;운&#8288;드, 밸&#8288;런&#8288;스 데&#8288;이&#8288;터 | [기&#8288;획&#8288;서](https://github.com/mjoon31/slime-raising/wiki/01-Game-Design) |
| 🏗️&nbsp;개&#8288;발&nbsp;및&nbsp;아&#8288;키&#8288;텍&#8288;처 | 시&#8288;스&#8288;템 구&#8288;성, 코&#8288;드 구&#8288;조, FSM, 메&#8288;모&#8288;리 및 풀&#8288;링 | [시&#8288;스&#8288;템 구&#8288;조](https://github.com/mjoon31/slime-raising/wiki/06-System-Architecture) |
| 🎨&nbsp;아&#8288;트&nbsp;및&nbsp;에&#8288;셋 | 폴&#8288;더 분&#8288;류, 애&#8288;니&#8288;메&#8288;이&#8288;션, 사&#8288;운&#8288;드, 로&#8288;컬&#8288;라&#8288;이&#8288;제&#8288;이&#8288;션 | [에&#8288;셋](https://github.com/mjoon31/slime-raising/wiki/10-Assets) |
| 📦&nbsp;최&#8288;적&#8288;화 | 풀&#8288;링, 활&#8288;성 개&#8288;체 수 제&#8288;한, 자&#8288;원 정&#8288;리 | [최&#8288;적&#8288;화](https://github.com/mjoon31/slime-raising/wiki/14-Profiling-and-Optimization) |
| 📐&nbsp;트&#8288;러&#8288;블&#8288;슈&#8288;팅 | 커&#8288;밋&#8288;에&#8288;서 확&#8288;인&#8288;되&#8288;는 실&#8288;제 수&#8288;정 이&#8288;력 | [수&#8288;정 이&#8288;력](https://github.com/mjoon31/slime-raising/wiki/19-Troubleshooting) |

[📚 전체 목차 열기](https://github.com/mjoon31/slime-raising/wiki/Contents)

## 🔍 구현에서 살펴볼 지점

- **데이터 분리** — ScriptableObject로 몬스터, 스킬, 라운드, 강화 정보를 관리합니다.
- **상태 기반 동작** — 몬스터의 이동, 공격, 사망과 비석 이벤트 상태를 구분합니다.
- **객체 재사용** — 몬스터, 경험치 보석, 피해량 텍스트에 풀 구조를 적용합니다.
- **반복 성장** — 전투 레벨과 유저 레벨을 구분하고, 보상과 영구 강화를 연결합니다.
- **공통 기능** — 씬 전환, 사운드 설정, 한국어, 영어, PlayerPrefs 저장을 구현합니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/AppIcon.png" width="150" height="150" alt="슬라임키우기 앱 아이콘"/>
</p>

<div align="center">

# 슬라임키우기 | Slime Raising

### 전투 중에는 스킬 선택, 전투 후에는 영구 강화

**몬스터 처치 | 스킬 선택 | 보스 전투 | 영구 강화**

Unity 2022.3.60f1 | C# | Android | 개인 개발

[저장소](https://github.com/mjoon31/slime-raising) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents) | [시스템 구조](https://github.com/mjoon31/slime-raising/wiki/06-System-Architecture) | [트러블슈팅](https://github.com/mjoon31/slime-raising/wiki/19-Troubleshooting)

</div>

---

<p><br></p>

## 처음 읽는 순서

<div><br></div>

<p><a href="https://github.com/mjoon31/slime-raising/wiki/02-Core-Loop"><img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/navigation/slime-02-Core-Loop-main-a766793d.svg" alt="코어 루프 및 시스템 기획"></a><br>
　전투 중 스킬 선택부터 전투 후 보상과 영구 강화까지 이어지는 흐름입니다.</p>

<p><a href="https://github.com/mjoon31/slime-raising/wiki/12-Memory-and-Pooling"><img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/navigation/slime-12-Memory-and-Pooling-main-46e1e92e.svg" alt="메모리 및 오브젝트 풀링"></a><br>
　몬스터, 경험치 잼, 피해량 표시의 생성과 반환, 풀 정리 과정을 설명합니다.</p>

<p><a href="https://github.com/mjoon31/slime-raising/wiki/19-Troubleshooting"><img src="https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/images/navigation/slime-19-Troubleshooting-main-cfa86a73.svg" alt="트러블슈팅 및 이슈 해결"></a><br>
　첫 실행의 씬 전환과 몬스터 방향, 풀 정리 문제의 수정 이력입니다.</p>


<p><br></p>

<p><br></p>

<a id="-프로젝트-소개"></a>

## 프로젝트 소개

<div><br></div>

**슬라임키우기**는 슬라임을 조작해 몬스터를 처치하고 무작위로 제시되는 스킬을 조합하는 2D 모바일 액션 로그라이크 RPG입니다.

- **전투 중** — 스킬을 선택하며 웨이브, 비석 이벤트, 보스 전투를 진행합니다.
- **전투 후** — 획득한 보상으로 능력치를 영구 강화해 다음 전투를 준비합니다.

기획부터 캐릭터, 전투, 스킬, 진행, UI, 사운드, 로컬 저장까지 직접 구현한 개인 프로젝트입니다.

**소개문서 PDF** | [미리보기](https://github.com/mjoon31/mjoon31/blob/main/docs/assets/resources/slime-raising/introduction.pdf) | [다운로드](https://github.com/mjoon31/mjoon31/raw/refs/heads/main/docs/assets/resources/slime-raising/introduction.pdf)

| 장르 | 플랫폼 | 개발 형태 | 개발 기간 |
|---|---|---|---|
| 2D 액션 로그라이크 RPG | Android | 개인 프로젝트 | 2026.03.18 ~ 2026.09.30 |

개발 기간은 [README](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/README.md) 기재 기준입니다. 이후 수정 이력은 저장소 커밋에서 확인할 수 있습니다.

<p><br></p>

<p><br></p>

<a id="-게임-미리보기"></a>

## 게임 미리보기

<div><br></div>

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
[초반 전투](https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/videos/Gameplay_Video_1.mp4) | [웨이브 전투](https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/videos/Gameplay_Video_2.mp4) | [보스 전투](https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/videos/Gameplay_Video_3.mp4) | [로비와 성장](https://raw.githubusercontent.com/wiki/mjoon31/slime-raising/videos/Gameplay_Video_4.mp4)

<p><br></p>

<p><br></p>

<a id="-게임-진행-흐름"></a>

## 게임 진행 흐름

<div><br></div>

~~~mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 340}}}%%
flowchart TD
    A["로비"] --> B["전투, 스킬 선택"]
    B --> C["몬스터 처치, 경험치"]
    C --> D["레벨업, 스킬 조합"]
    D --> B
    B --> E["이벤트, 보스"]
    E --> F["결과, 보상"]
    F --> G["영구 강화"]
    G --> A
~~~


<p><br></p>

<p><br></p>

<a id="-구현에서-살펴볼-지점"></a>

## 구현에서 살펴볼 지점

<div><br></div>

- **데이터 분리** — ScriptableObject로 몬스터, 스킬, 라운드, 강화 정보를 관리합니다.
- **상태 기반 동작** — 몬스터의 이동, 공격, 사망과 비석 이벤트 상태를 구분합니다.
- **객체 재사용** — 몬스터, 경험치 잼, 피해량 텍스트에 풀 구조를 적용합니다.
- **반복 성장** — 전투 레벨과 유저 레벨을 구분하고, 보상과 영구 강화를 연결합니다.
- **공통 기능** — 씬 전환, 사운드 설정, 한국어, 영어, PlayerPrefs 저장을 구현합니다.

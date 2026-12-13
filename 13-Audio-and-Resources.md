[홈](https://github.com/mjoon31/slime-raising/wiki/Home) | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 사운드 및 리소스 관리

> 아트 및 에셋

씬의 진행 시점에 맞춰 BGM을 재생하고 설정을 유지하는 구조입니다.

<p><br></p>

<p><br></p>

## 재생 구조

<div><br></div>

`SoundManager`는 씬 전환 후에도 유지되며 배경음악과 효과음에 각각 별도의 `AudioSource`를 사용합니다.

- **배경음악** — 씬의 종류에 따라 곡을 교체합니다.
- **효과음** — `PlayOneShot`으로 재생합니다.

| 분류 | 확인되는 예 |
|---|---|
| `BGM` | Title, Lobby, Battle |
| `UI` | 버튼 클릭 |
| 전투 | 경고, 경험치 획득, 플레이어 피격, 사망, 몬스터 사망, 비석 파괴 |
| 플레이어 스킬 | Sun Area, Explosion, Crystal Wave, Poison Cloud, Electric Ball, Lightning Strike |
| 보스 스킬 | Dust Puff, Slash Ball, Energy Explosion |

`PlaySFX`는 마지막 재생 시각과 간격을 확인해 효과음 호출을 제한합니다.<br>
여러 효과음이 공통 마지막 재생 시각을 사용합니다.

<p><br></p>

<p><br></p>

## AudioMixer

<div><br></div>

| 노출 파라미터 | 담당 |
|---|---|
| `MasterVolume` | 전체 볼륨 |
| `BGMVolume` | 배경음 |
| `SFXVolume` | 효과음 |

볼륨 입력은 0.0001~1로 제한한 뒤 `20 × log10(value)`로 데시벨 값에 반영합니다.<br>
음소거는 -80dB를 사용합니다.<br>
사용자 볼륨 값은 `UserManager`에서 PlayerPrefs로 저장합니다.

<p><br></p>

<p><br></p>

## 로컬라이제이션 리소스

<div><br></div>

`Assets/06_Data/Localization`에 언어 설정과 문자열 테이블이 있습니다.<br>
`LanguageManager`가 Locale을 전환하며, 스킬, 어빌리티 데이터의 이름, 설명 필드는 로컬라이제이션 키로 사용됩니다.

<p><br></p>

<p><br></p>

### 근거자료 클래스

[SoundManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SoundManager.cs) | [SoundManager (AudioMixer)](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SoundManager_AudioMixer.cs) | [LanguageManager](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/LanguageManager.cs)

<p><br></p>

<p><br></p>

### 관련 설정 및 자료

[믹서 에셋](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/07_Audio/GameAudioMixer.mixer)


[플레이 영상에서 동작 확인](https://mjoon31.github.io/mjoon31/projects/slime-raising/#gameplay)

다음 문서 | [전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

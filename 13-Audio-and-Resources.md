[🏠 홈](https://github.com/mjoon31/slime-raising/wiki) · [📚 전체 목차](https://github.com/mjoon31/slime-raising/wiki/Contents)

# 🔊 사운드 및 리소스 관리

> **아트 및 에셋** · Slime Raising Wiki

## 재생 구조

`SoundManager`는 씬 전환 후에도 유지되며 BGM용·SFX용 AudioSource를 구분합니다. BGM은 씬 종류에 따라 교체하고, 효과음은 `PlayOneShot`을 사용합니다.

| 분&#8288;류 | 확&#8288;인&#8288;되&#8288;는&nbsp;예 |
|---|---|
| BGM | Title, Lobby, Battle |
| UI | 버&#8288;튼 클&#8288;릭 |
| 전&#8288;투 | 경&#8288;고, 경&#8288;험&#8288;치 획&#8288;득, 플&#8288;레&#8288;이&#8288;어 피&#8288;격·사&#8288;망,<br>몬&#8288;스&#8288;터 사&#8288;망, 비&#8288;석 파&#8288;괴 |
| 플&#8288;레&#8288;이&#8288;어&nbsp;스&#8288;킬 | Sun Area, Explosion, Crystal Wave,<br>Poison Cloud, Electric Ball, Lightning Strike |
| 보&#8288;스&nbsp;스&#8288;킬 | Dust Puff, Slash Ball, Energy Explosion |

`PlaySFX`는 마지막 재생 시각과 간격을 확인해 효과음 호출을 제한합니다. 여러 효과음이 공통 마지막 재생 시각을 사용합니다.

## AudioMixer

| 노&#8288;출&nbsp;파&#8288;라&#8288;미&#8288;터 | 담&#8288;당 |
|---|---|
| MasterVolume | 전&#8288;체 볼&#8288;륨 |
| BGMVolume | 배&#8288;경&#8288;음 |
| SFXVolume | 효&#8288;과&#8288;음 |

볼륨 입력은 0.0001~1로 제한한 뒤 `20 × log10(value)`로 데시벨 값에 반영합니다. 음소거는 -80dB를 사용합니다. 사용자 볼륨 값은 `UserManager`에서 PlayerPrefs로 저장합니다.

## 로컬라이제이션 리소스

`Assets/06_Data/Localization`에 언어 설정과 문자열 테이블이 있습니다. `LanguageManager`가 Locale을 전환하며, 스킬·어빌리티 데이터의 이름·설명 필드는 로컬라이제이션 키로 사용됩니다.

### 근거 자료

[사운드 재생](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SoundManager.cs) · [믹서](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/SoundManager_AudioMixer.cs) · [믹서 에셋](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/07_Audio/GameAudioMixer.mixer) · [언어 전환](https://github.com/mjoon31/slime-raising/blob/8f75674664926a8bc33aed58921a5398cf2843c6/Assets/02_Scripts/Manager/LanguageManager.cs)

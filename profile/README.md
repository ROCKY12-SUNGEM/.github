<div align="center">

<img src="https://raw.githubusercontent.com/ROCKY12-SUNGEM/.github/main/assets/sungem-banner.svg" width="100%" alt="SUNGEM · 쌍봉벌새"/>

<br>

**ROKEY 12기 스터디 팀** — *손짓 하나로 로봇을 움직입니다*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![PyBullet](https://img.shields.io/badge/PyBullet-1F2937?style=for-the-badge&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---

## 🐦 쌍봉벌새, 우리의 이름에 대하여

### 🐫 첫 번째 이야기 — 두 개의 혹

개발자에게 낙타는 익숙한 동물입니다. 단어가 바뀔 때마다 대문자가 혹처럼 솟아오르는 **camelCase** 표기법 덕분이죠.
우리 팀 이름을 camelCase로 적어 봤습니다.

<div align="center">

### ssang**B**ong**B**eolsae

</div>

솟아오른 혹은 정확히 **두 개**. 혹이 둘인 낙타, **쌍봉**낙타처럼요.
코드를 쓰는 사람들이 모였다는 뜻을 이름에 새겼습니다.

### 🕊️ 두 번째 이야기 — 공중에 멈추는 새

벌새는 제자리에 멈춰 떠 있는 **정지비행(호버링)** 을 자유자재로 하는 새입니다.
1초에 수십 번 날갯짓하면서도 꽃 앞 한 점에 정확히 머무르고, 앞뒤·위아래로 미세하게 자세를 고칩니다.
우리가 만들고 싶은 로봇팔도 같습니다. **원하는 위치에, 정확하게, 흔들림 없이.**
그래서 **정밀 제어의 상징**, 벌새를 이름에 더했습니다.

**쌍봉** + **벌새** = **쌍봉벌새**. 코드와 정밀 제어를 함께 담은, 우리가 지어낸 이름이었습니다.

### ✨ 세 번째 이야기 — 그런데, 진짜 있었다

이름을 정하고 찾아보니, **쌍봉벌새는 실제로 존재하는 새**였습니다.

> **Horned Sungem** · *Heliactin bilophus*
> 학명 *bilophus* 는 라틴어 *bi*(둘)와 그리스어 *lophos*(볏)를 합친 말, 곧 **"두 개의 볏"** 입니다.

| | 쌍봉벌새 수컷의 모습 |
|:---:|---|
| 👑 두 갈래 깃털 | 눈 위로 솟은 두 다발의 깃털 — 뿌리는 붉게, 가운데는 금빛으로, 끝은 초록빛으로 빛남 |
| 💎 파란 볏 | 머리 꼭대기를 덮은 푸른빛 볏 |
| 🖤 검은 수염 | 목 아래로 길고 뾰족하게 늘어진 검은 깃털 |
| 🤍 흰 가슴 | 검은 수염을 감싸는 하얀 깃 |
| 🪶 크기 | 몸길이 약 10cm, 몸무게 2g 남짓 |
| 🌎 사는 곳 | 브라질 중부의 사바나(세하두·카칭가)와 초원 |

우리가 상상으로 붙인 "두 개의 혹"이, 이 새에게는 "두 개의 볏"으로 이미 있었던 셈입니다.
조직 이름 **SUNGEM** 은 이 새의 영어 이름에서 가져왔습니다.

### 🧩 쌍봉벌새와 우리

| 🐦 쌍봉벌새 | 🤖 SUNGEM |
|---|---|
| 두 개의 볏 (*bilophus*) | camelCase의 두 혹, 코드로 이야기하는 팀 |
| 2g의 몸으로 해내는 정지비행 | 웹캠 하나로 해내는 로봇팔 정밀 제어 |
| 붉은색·금색·파란색·초록색이 섞인 깃털 | 항공우주 · 컴퓨터공학 · 전자공학 · 항해, 서로 다른 배경 |
| 작지만 영역을 당차게 지키는 새 | 작은 팀, 날카로운 집중 |

---

## 🦾 Project — HandBot

> **비전 기반 손 제스처 로봇팔 제어 시뮬레이션**

| 단계 | 내용 |
|:---:|---|
| 👁️ Perceive | MediaPipe로 손 랜드마크 21개 추출 |
| 🧠 Classify | 정규화 + MLP로 손 제스처 분류 |
| 🎯 Map | 손 위치·자세 → 로봇팔 목표 좌표 (역기구학) |
| 🤖 Act | PyBullet 시뮬레이션에서 로봇팔 제어 |

## 📚 How we study

- 매주 1회 온라인 스터디, 주간 기록은 레포에 정리
- 이슈로 할 일 관리 → 브랜치 → PR → 리뷰 → Merge
- 배운 내용을 프로젝트에 바로 적용

<div align="center">
<br>

*Two crests, one hover — precision in every move.* ✦

</div>

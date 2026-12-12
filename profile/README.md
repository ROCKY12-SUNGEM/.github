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

> **비전 기반 손 제스처 로봇팔 제어 시뮬레이션**<br>
> 웹캠 하나로 손을 읽고, 제스처로 가상 로봇팔을 조종합니다. ROS 없이 **Python + PyBullet** 만으로.

![Period](https://img.shields.io/badge/Period-2026.12.14_~_2027.01.31-3fd0ff?style=flat-square)
![Robot](https://img.shields.io/badge/Robot-Franka_Panda_(sim)-ff8a00?style=flat-square)
![Input](https://img.shields.io/badge/Input-Single_Webcam-ffe14a?style=flat-square)

### 🔁 Pipeline

> 📝 **예시** — 현재 구상한 처리 흐름이며, 진행하면서 바뀔 수 있습니다.

```mermaid
flowchart LR
    A[📷 Webcam] --> B[✋ MediaPipe<br/>손 관절 21개]
    B --> C[📐 정규화<br/>손목 원점 · 크기 · 좌우]
    C --> D[🧠 MLP<br/>제스처 분류]
    B --> E[🎯 손 위치 · 핀치 거리]
    D --> F[🧽 안정화<br/>다수결 · One Euro]
    E --> F
    F --> G[🕹️ 모드 관리자<br/>명령 / 추종 / 클러치]
    G --> H[🦿 역기구학 IK]
    H --> I[🤖 PyBullet<br/>로봇팔 · 그리퍼]
```

| 단계 | 하는 일 | 핵심 기술 |
|:---:|---|---|
| 👁️ **Perceive** | 웹캠 영상에서 손 관절 21개의 3D 좌표 추출 | MediaPipe Hand Landmarker |
| 🧠 **Classify** | 좌표를 정규화해 63차원 벡터로 만든 뒤 제스처 분류 | PyTorch MLP (63→128→64→C) |
| 🎯 **Map** | 제스처는 명령으로, 손 위치·핀치는 끝점 좌표·그리퍼 개폐로 변환 | 다수결, One Euro 필터, 작업 범위 제한 |
| 🤖 **Act** | 목표 좌표를 관절 각도로 풀어 로봇팔 구동 | PyBullet `calculateInverseKinematics` |

### 🕹️ Control Modes

> 📝 **예시** — 제스처와 동작의 매핑은 실험 결과에 따라 바뀔 수 있습니다.

| 모드 | 입력 | 동작 |
|---|---|---|
| **A. 명령 모드** | 정해진 손 제스처 | 👍 위 · 👎 아래 · ☝️ 왼쪽 · ✌️ 오른쪽 · ✊ 그리퍼 닫기 · ✋ 정지 |
| **B. 추종 모드** | 손 위치 + 엄지·검지 거리 | 손을 움직이는 만큼 끝점이 따라가고, 엄지와 검지를 오므리면 그리퍼가 닫힘 |
| **클러치** | 특정 손동작을 유지 | 유지하는 동안만 팔이 손을 따라감. 놓으면 그 자리에 정지 |
| 🛑 **안전 규칙** | 손이 사라지거나 신뢰도가 낮을 때 | 항상 즉시 정지 |

### 🧪 Tasks & Experiments

> 📝 **예시** — 과제와 실험 항목은 진행 상황에 맞춰 조정합니다.

| 작업 과제 | 내용 | 측정 |
|---|---|---|
| **T1 도달** | 목표점 5개에 끝점을 차례로 가져가기 | 완료 시간, 위치 오차 |
| **T2 집기** | 큐브를 집어 상자에 넣기 | 성공률, 완료 시간 |
| **T3 분류** | 큐브 3개를 색깔별 상자에 나누기 | 성공 개수, 떨어뜨린 횟수 |
| **T4 시연 · 반복** | 손으로 한 번 시연한 궤적을 로봇이 자동 반복 | 반복 성공률 |

| 실험 | 비교 | 지표 |
|---|---|---|
| **E1 인식** | MediaPipe 기본 제스처 / 좌표 규칙 / 우리 MLP | 처음 보는 사람 기준 정확도, macro F1 |
| **E2 안정화** | 없음 / 다수결 / One Euro / 둘 다 | 끝점 떨림, 반응 지연 |
| **E3 조작 모드** | 키보드 / 명령 모드 / 추종 모드 | T1~T3 완료 시간, 성공률, 만족도 |
| **E4 지연** | 카메라 입력 → 팔 움직임 | 단계별 처리 시간 |

### 👥 Team Roles

> 📝 **예시** — 역할 분담은 팀 회의에서 확정합니다.

| 파트 | 인원 | 담당 |
|---|:---:|---|
| 👁️ 인식 | 2 | 데이터 수집, MLP 학습 · 평가, 실시간 추론 |
| 🤖 시뮬레이션 | 1 | PyBullet 장면, IK 제어, 그리퍼, 과제 판정 |
| 🔗 통합 · 평가 | 1 | 모드 관리자, 필터, 지연 측정, 실험 진행 |

> 4주마다 파트를 바꿔서 모두가 인식과 제어를 한 번씩 경험합니다.

## 📚 How we study

- 매주 1회 온라인 스터디, 주간 기록은 레포에 정리
- 이슈로 할 일 관리 → 브랜치 → PR → 리뷰 → Merge
- 배운 내용을 프로젝트에 바로 적용

<div align="center">
<br>

*Two crests, one hover — precision in every move.* ✦

</div>

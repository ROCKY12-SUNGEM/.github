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

| 모드 | 입력 | 동작 |
|---|---|---|
| **A. 명령 모드** | 정해진 손 제스처 | 👍 위 · 👎 아래 · ☝️ 왼쪽 · ✌️ 오른쪽 · ✊ 그리퍼 닫기 · ✋ 정지 |
| **B. 추종 모드** | 손 위치 + 엄지·검지 거리 | 손을 움직이는 만큼 끝점이 따라가고, 엄지와 검지를 오므리면 그리퍼가 닫힘 |
| **클러치** | 특정 손동작을 유지 | 유지하는 동안만 팔이 손을 따라감. 놓으면 그 자리에 정지 |
| 🛑 **안전 규칙** | 손이 사라지거나 신뢰도가 낮을 때 | 항상 즉시 정지 |

### 🗓️ Weekly Roadmap

```mermaid
gantt
    title HandBot Roadmap
    dateFormat YYYY-MM-DD
    axisFormat %m/%d
    section 👁️ 인식
    랜드마크 추출 · 정규화        :v1, 2026-12-14, 7d
    데이터 수집 · MLP 학습        :v2, 2026-12-21, 7d
    실시간 추론 · 인식 방식 비교   :v3, 2026-12-28, 7d
    section 🤖 시뮬레이션
    PyBullet · 키보드 IK         :s1, 2026-12-14, 7d
    작업 장면 · 그리퍼            :s2, 2026-12-21, 7d
    작업 범위 · 과제 판정         :s3, 2026-12-28, 7d
    section 🔗 통합
    Lv1 명령 모드               :crit, i1, 2027-01-04, 7d
    Lv2 추종 모드 · 클러치       :crit, i2, 2027-01-11, 7d
    AI 정기평가 대비            :done, p1, 2027-01-18, 7d
    Lv3 실험 · 발표             :crit, i3, 2027-01-25, 7d
```

| 주차 | 기간 | 연계 수업 | 👁️ 인식 | 🤖 시뮬레이션 | 🎯 결과물 |
|:---:|:---:|---|---|---|---|
| **W4** | 12/14 ~ 12/20 | 경사하강법 · 손실함수 · 회귀 · 이진분류 | 웹캠 + MediaPipe 랜드마크 시각화, 좌표 정규화, ✋/✊ 이진분류 (로지스틱 회귀) | PyBullet 설치, Panda 로드, 키보드로 끝점 이동 (IK 확인) | 기획서, 개발 환경 통일, `landmark_demo.py`, `sim_keyboard.py` |
| **W5** | 12/21 ~ 12/27 | 다중분류 · Softmax · CNN · 과적합 대응 | 제스처 6종 데이터 수집 (1인 200장 이상), MLP 학습, 사람 단위 평가, 드롭아웃·증강 실험 | 테이블 · 큐브 · 상자 장면 구성, 그리퍼 개폐 | 좌표 CSV, 정확도 · 혼동 행렬, `scene.py` |
| **W6** | 12/28 ~ 1/3 | 사전학습 모델 · 전이학습 | 실시간 추론 + 다수결 + 신뢰도 임계값, 인식 방식 비교 (MediaPipe 기본 / 규칙 / MLP) | 작업 범위 · 속도 제한, 과제 T1 · T2 자동 판정 | `realtime.py`, `tasks.py`, E1 결과표 |
| **W7** | 1/4 ~ 1/10 | AI 응용 | 🔗 인식 ↔ 시뮬레이션 연결 | **명령 모드로 큐브 집기** | 🏁 **Lv1 데모 영상** |
| **W8** | 1/11 ~ 1/17 | AI 응용 | 핀치 거리 · 손 위치 추출, One Euro 필터 | **추종 모드 + 클러치** | 🏁 **Lv2 데모 영상**, E2 결과 |
| **W9** | 1/18 ~ 1/24 | — | ⏸️ **AI 정기평가 대비로 정지** | ⏸️ | 모의고사 |
| **W10** | 1/25 ~ 1/31 | AI 정기평가 (1/25) | 조작 모드 비교 실험 (키보드 / 명령 / 추종) | 시연 · 반복 (teach & replay) | 🏁 **Lv3 최종 보고서 · 발표** |

> 인식과 시뮬레이션은 **W4~W6 동안 따로** 만들고 W7에 합칩니다. 문제가 생겼을 때 어느 쪽 문제인지 바로 구분하기 위해서입니다.

### 🏁 Milestones

| 레벨 | 목표 | 완료 조건 | 상태 |
|:---:|---|---|:---:|
| **Lv1** | 명령 모드 MVP | 제스처만으로 끝점 이동 + 큐브 1개 집기 | ⬜ |
| **Lv2** | 직관적인 조작 | 추종 모드 · 핀치 그리퍼 · 클러치 · 떨림 필터 | ⬜ |
| **Lv3** | 검증과 확장 | 작업 과제 T1~T3 평가, 조작 모드 비교, 시연 · 반복 | ⬜ |
| ✨ 선택 | 더 나아가기 | 두산 로봇 모델로 교체, 스와이프 같은 동적 제스처, 양손 조작 | ⬜ |

### 🧪 Tasks & Experiments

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

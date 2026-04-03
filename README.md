# 경계시스템 자동화 구현 프로젝트 (Eye-in-Hand Camera)
> **Vision(Detect+Track) → 정규화 가이던스(error_norm) → TCP Follow(speedl) → 인증(Auth Action) → Task(Shoot/Salute)**  
> 카메라는 **로봇팔 말단(End-Effector)에 장착(Eye-in-Hand)** 된 구성을 전제로 합니다.

---

## 1. 프로젝트 개요
본 프로젝트는 카메라로 **대상 객체를 탐지(Detection)** 하고 **동일 객체를 추적(Tracking)** 한 뒤,  
추적 결과를 **정규화 오차(error_norm)** 로 변환하여 로봇 TCP가 목표를 실시간 추종하는 **Image-Based Visual Servoing(IBVS)** 방식의 협동로봇 시스템입니다.  

또한 작업 전 **인증(Action 기반 Auth Gate)** 를 통해 승인된 경우에만 **Shoot / Salute 작업 노드**를 실행하도록 설계되었습니다.

- Vision 노드: **YOLO(Ultralytics) + ByteTrack + OpenCV / NumPy**
- Control 노드: **speedl 기반 TCP Follow (Doosan DSR_ROBOT2)**
- Coordination: **orchestrator**가 전체 흐름(Enable / LockDone / Task)을 제어
- Auth Gate: **auth_action (ROS2 Action)** 로 승인/인증 흐름 제공
- UI: **PyQt 기반 모니터링/제어**
- Logging: **SQLite 기반 세션/이벤트 로깅**

---

## 2. 실행 엔트리포인트 (setup.py)
```text
tcp_follow          = cobot2.tcp_follow_node:main
yolo_camera         = cobot2.yolo_camera_node:main
auth_action         = cobot2.auth_action_server:main
salute              = cobot2.salute_node:main
shoot               = cobot2.shoot_node:main
orchestrator        = cobot2.orchestrator:main
follow_ui_node      = cobot2.follow_ui_node:main
follow_logger_node  = cobot2.follow_logger_node:main
```

---

## 3. 전체 아키텍처 (실구동 기준)
```text
[follow_ui_node (PyQt)]
          |
          |  /follow/enable
          v
+-----------------------+
|    orchestrator       |
|  (ROS2, Python)       |
+-----------------------+
          |
          |  trigger
          v
+-----------------------+        +--------------------+
|   auth_action         | <----> |  승인 / 인증       |
| (ROS2 Action)         |        +--------------------+
+-----------------------+
          |
          v
+-----------------------+        +--------------------+
|   shoot_node          | -----> |   로봇 동작        |
+-----------------------+        +--------------------+
|   salute_node         |
+-----------------------+

----------------------------------------------

[yolo_camera_node]
(YOLO + ByteTrack)
          |
          |  /follow/error_norm
          v
[tcp_follow_node]
(speedl TCP Follow)
          |
          v
[Doosan Robot Arm]

----------------------------------------------

[follow_logger_node]
(SQLite / Session Log)
```

---

## 4. 노드별 핵심 역할 요약

### 4.1 yolo_camera_node
- YOLO + ByteTrack 기반 객체 탐지/추적
- Aim point 계산 및 **error_norm(-1 ~ +1)** 정규화
- lock_on / lock_done 판단
- UI용 annotated image 및 이벤트 publish
- `/follow/enable = False` 시 추론/락 상태 리셋

### 4.2 tcp_follow_node
- `/follow/error_norm` 수신 → deadzone + EMA 필터
- error → TCP 속도(speedl) 매핑
- 안전 제한:
  - enable off 즉시 정지
  - target timeout
  - Base Y/Z 제한
  - J4 하한 + hold

### 4.3 orchestrator
- 시스템 상위 상태 제어
- Follow enable / disable 관리
- lock_done 이후 Auth → Task 흐름 제어

### 4.4 auth_action_server
- ROS2 Action 기반 인증/승인 게이트
- 음성(STT) + 키워드 기반 승인 입력
- 승인 결과를 orchestrator에 전달

### 4.5 shoot_node / salute_node
- orchestrator 트리거 기반 작업(Task) 수행
- 로봇 제어 SDK 호출 모듈

### 4.6 follow_ui_node (PyQt)
- 시스템 상태 시각화
- annotated image / 이벤트 로그 표시
- Follow enable 및 작업 버튼 제공

### 4.7 follow_logger_node
- SQLite 기반 세션/이벤트 로깅
- 디버깅/재현 가능한 타임라인 데이터 제공

---

## 5. 핵심 통신 토픽

### Control
- `/follow/error_norm` (Float32MultiArray)
- `/follow/enable` (Bool)
- `/follow/lock_done` (Bool, transient local 권장)

### UI / Monitoring
- `/follow/annotated_image` (sensor_msgs/Image)
- `/follow/ui_event` (String)

---

## 6. 제어 방식 설명 (IBVS)
본 시스템은 **좌표 변환 기반 Position Control**이 아닌,  
**Image-Based Visual Servoing(IBVS)** 방식으로 동작합니다.

- 카메라 영상 내 목표의 **픽셀 위치 오차**
- 화면 중심 대비 **정규화 오차(error_norm)**
- error_norm → TCP 속도 명령(speedl) 직접 매핑

이로 인해:
- 카메라 해상도 변화에 강인
- 별도 3D 포즈 추정 없이 실시간 반응 가능

---

## 7. 상태 흐름 요약
```text
IDLE → SEARCH → TRACK → ALIGN → LOCK_DONE
LOCK_DONE → AUTH → TASK(SHOOT / SALUTE) → IDLE
```

---

## 8. Eye-in-Hand 캘리브레이션 (확장 설계 개념)

⚠ **현재 구현에는 직접 사용되지 않습니다. (설계 개념 / 향후 확장)**

본 프로젝트는 Eye-in-Hand 구조를 전제로 하지만,
현재 구현은 **픽셀 오차 기반 IBVS 방식**으로,
다음 항목들은 **향후 확장 설계 대상**입니다.

- Hand–Eye 캘리브레이션 (`T_ee_camera`)
- `base → ee → camera` 좌표 변환(TF)
- Depth 기반 3D 타겟 포즈 추정
- Position-based Visual Servoing(PBVS)

> 현재는 TF 계산 없이도 안정적인 추종이 가능하도록
> **단순하고 강인한 구조**를 우선 채택했습니다.

---

## 9. 권장 MVP 파라미터 가이드 (실제 구현 기준)

아래 값들은 현재 코드 구조를 기준으로 한 **초기 튜닝 가이드**입니다.

- Detection confidence: `0.6 ~ 0.7`
- Target lost timeout: `0.2 ~ 0.5 s`
- Deadzone (error_norm): `0.02 ~ 0.05`
- EMA alpha: `0.2 ~ 0.4`
- lock_done 조건:
  - `|ex|, |ey| < 0.05`
  - 유지 시간 `0.2 ~ 0.5 s`

> 실제 환경(FPS, 조명, 카메라 FOV)에 따라 조정 필요

---

## 10. 기술 스택
- OS: Ubuntu 22.04
- Middleware: ROS 2 Humble
- Language: Python 3.10
- Vision: YOLO(Ultralytics), ByteTrack, OpenCV, NumPy
- UI: PyQt
- Robot: Doosan DSR_ROBOT2, speedl
- Voice(Auth): STT + Keyword + TTS (OpenAI API)
- Logging: SQLite

---

## 11. Hardware Configuration (사용 장비)

### Robot
- Doosan Collaborative Robot (DSR Series)

### Camera
- Intel RealSense D435i (Eye-in-Hand Mount)

### Computing
- Laptop PC (RTX 4060 Laptop GPU)
- Ubuntu 22.04 / ROS2 Humble

### Peripheral Devices
- Microphone (Voice Authentication Input)
- Speaker (TTS Feedback Output)
- Arduino Uno (External I/O Control)

---

## 12. 설계 원칙
- Vision / Control 완전 분리
- error_norm 기반 제어 추상화
- UI 비침투 설계 (UI ≠ Robot Control)
- 인증 기반 Task 게이트
- 확장 가능한 Orchestrator 구조


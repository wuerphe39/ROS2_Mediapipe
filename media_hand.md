# shkim_media 패키지 - MediaPipe Hand Detection

- **OS**: Ubuntu 24.04 (Noble Numbat)
- **ROS2**: Jazzy Jalisco
- **MediaPipe**: 0.10.33 (Tasks API)
- **작성일**: 2026-04-26

---

## 목차

1. [개요](#1-개요)
2. [사전 준비 및 의존성 설치](#2-사전-준비-및-의존성-설치)
3. [패키지 생성](#3-패키지-생성)
4. [파일 구조 및 설정](#4-파일-구조-및-설정)
5. [노드 코드 상세 설명](#5-노드-코드-상세-설명)
6. [빌드](#6-빌드)
7. [실행 및 사용법](#7-실행-및-사용법)
8. [발행 토픽 상세](#8-발행-토픽-상세)
9. [트러블슈팅](#9-트러블슈팅)

---

## 1. 개요

`shkim_media` 패키지는 USB 카메라(`/dev/video0`)로부터 영상을 받아 MediaPipe Hand Landmarker로 손을 검출하고, 검출 결과를 ROS2 토픽으로 발행하는 노드입니다.

```
USB 카메라 (/dev/video0)
        ↓  OpenCV VideoCapture
  프레임 캡처 (30fps)
        ↓  mediapipe.tasks.vision.HandLandmarker
  손 랜드마크 검출 (21개 관절)
        ↓
  ┌─────────────────────────────────────────┐
  │  ROS2 토픽 발행                          │
  │  /camera/image_raw        (원본 영상)    │
  │  /hand_detection/image    (주석 영상)    │
  │  /hand_detection/landmarks (랜드마크)   │
  │  /hand_detection/detected  (감지 여부)  │
  │  /hand_detection/hand_count (손 개수)   │
  └─────────────────────────────────────────┘
        ↓
  cv2.imshow() 로 실시간 화면 표시
```

### MediaPipe API 버전 주의

| 버전 | API 스타일 | 비고 |
|------|-----------|------|
| 0.9.x 이하 | `mp.solutions.hands` | Legacy API |
| **0.10.x 이상** | `mediapipe.tasks.python.vision` | **현재 사용** |

0.10.x부터 `mp.solutions` 속성이 완전히 제거되었으므로 반드시 Tasks API를 사용해야 합니다.

---

## 2. 사전 준비 및 의존성 설치

### 2-1. MediaPipe 설치

```bash
pip install mediapipe --break-system-packages
```

> Ubuntu 24.04는 PEP 668에 의해 시스템 Python에 pip 설치 시 `--break-system-packages` 옵션이 필요합니다.

### 2-2. NumPy 버전 조정

mediapipe 0.10.x는 NumPy 2.x와 호환되지 않습니다. 반드시 1.x로 다운그레이드합니다.

```bash
pip install "numpy<2.0" --break-system-packages
```

설치 후 확인:

```bash
python3 -c "import mediapipe as mp; print(mp.__version__)"
# 출력: 0.10.33
```

### 2-3. Hand Landmarker 모델 파일 다운로드

mediapipe 0.10.x Tasks API는 외부 모델 파일(`.task`)이 필요합니다.

```bash
mkdir -p ~/.mediapipe_models
wget -O ~/.mediapipe_models/hand_landmarker.task \
  https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task
```

확인:

```bash
ls -lh ~/.mediapipe_models/hand_landmarker.task
# 출력: -rw-rw-r-- 1 shkim shkim 7.5M ... hand_landmarker.task
```

### 2-4. cv_bridge 확인

```bash
source /opt/ros/jazzy/setup.bash
python3 -c "from cv_bridge import CvBridge; print('cv_bridge OK')"
```

cv_bridge는 `ros-jazzy-desktop` 설치 시 포함됩니다. 없는 경우:

```bash
sudo apt install ros-jazzy-cv-bridge
```

---

## 3. 패키지 생성

```bash
cd ~/ros2_ws/src
source /opt/ros/jazzy/setup.bash
ros2 pkg create --build-type ament_python shkim_media
```

옵션 설명:
- `--build-type ament_python`: Python 기반 ROS2 패키지
- `shkim_media`: 패키지 이름

---

## 4. 파일 구조 및 설정

### 4-1. 전체 파일 구조

```
~/ros2_ws/src/shkim_media/
├── shkim_media/
│   ├── __init__.py
│   └── hand_detection_node.py   ← 메인 노드 코드
├── test/
│   ├── test_copyright.py
│   ├── test_flake8.py
│   └── test_pep257.py
├── package.xml                   ← 패키지 메타정보 및 ROS 의존성
├── setup.cfg
├── setup.py                      ← 빌드 설정 및 실행 명령 등록
└── resource/
    └── shkim_media
```

모델 파일 위치 (패키지 외부):
```
~/.mediapipe_models/
└── hand_landmarker.task          ← MediaPipe 모델 파일 (7.5MB)
```

### 4-2. package.xml

ROS2 의존성을 선언합니다.

```xml
<?xml version="1.0"?>
<package format="3">
  <name>shkim_media</name>
  <version>0.0.0</version>
  <description>Hand detection using MediaPipe with USB camera</description>
  <maintainer email="shkim@todo.todo">shkim</maintainer>
  <license>Apache-2.0</license>

  <!-- ROS2 런타임 의존성 -->
  <depend>rclpy</depend>           <!-- ROS2 Python 클라이언트 -->
  <depend>sensor_msgs</depend>     <!-- sensor_msgs/Image 메시지 -->
  <depend>std_msgs</depend>        <!-- Bool, Int32, String 메시지 -->
  <depend>cv_bridge</depend>       <!-- OpenCV ↔ ROS2 이미지 변환 -->

  <test_depend>ament_copyright</test_depend>
  <test_depend>ament_flake8</test_depend>
  <test_depend>ament_pep257</test_depend>
  <test_depend>python3-pytest</test_depend>

  <export>
    <build_type>ament_python</build_type>
  </export>
</package>
```

### 4-3. setup.py

`console_scripts`에 노드 실행 진입점을 등록합니다.

```python
from setuptools import find_packages, setup

package_name = 'shkim_media'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='shkim',
    maintainer_email='shkim@todo.todo',
    description='TODO: Package description',
    license='TODO: License declaration',
    entry_points={
        'console_scripts': [
            # '실행명령 = 패키지명.파일명:함수명'
            'hand_detection_node = shkim_media.hand_detection_node:main',
        ],
    },
)
```

---

## 5. 노드 코드 상세 설명

`~/ros2_ws/src/shkim_media/shkim_media/hand_detection_node.py`

### 5-1. 임포트

```python
import json
import os

import cv2                          # OpenCV - 카메라 캡처 및 그리기
import mediapipe as mp              # MediaPipe Tasks API
import rclpy
from cv_bridge import CvBridge      # OpenCV 이미지 → ROS2 메시지 변환
from mediapipe.tasks.python import BaseOptions
from mediapipe.tasks.python.vision import (
    HandLandmarker,
    HandLandmarkerOptions,
    HandLandmarksConnections,       # 손 관절 연결 정보 (선 그리기용)
    RunningMode,
)
from rclpy.node import Node
from sensor_msgs.msg import Image
from std_msgs.msg import Bool, Int32, String
```

### 5-2. 파라미터 선언 및 초기화

```python
class HandDetectionNode(Node):
    def __init__(self):
        super().__init__('hand_detection_node')

        # ROS2 파라미터 선언 (실행 시 외부에서 변경 가능)
        self.declare_parameter('camera_index', 0)               # /dev/video0
        self.declare_parameter('max_num_hands', 2)              # 최대 2개 손 감지
        self.declare_parameter('min_detection_confidence', 0.7) # 감지 임계값
        self.declare_parameter('min_tracking_confidence', 0.5)  # 추적 임계값
        self.declare_parameter('model_path', DEFAULT_MODEL)     # 모델 파일 경로
```

### 5-3. MediaPipe HandLandmarker 설정

```python
        options = HandLandmarkerOptions(
            base_options=BaseOptions(model_asset_path=model_path),
            running_mode=RunningMode.VIDEO,   # 연속 프레임 처리 모드
            num_hands=max_hands,
            min_hand_detection_confidence=det_conf,
            min_tracking_confidence=trk_conf,
        )
        self.landmarker = HandLandmarker.create_from_options(options)
```

`RunningMode`는 3가지가 있습니다:

| RunningMode | 용도 |
|-------------|------|
| `IMAGE` | 단일 이미지 처리 |
| `VIDEO` | 연속 프레임 처리 (타임스탬프 필요) |
| `LIVE_STREAM` | 비동기 스트림 처리 (콜백 필요) |

카메라 스트림에는 `VIDEO` 모드를 사용합니다.

### 5-4. 퍼블리셔 및 타이머 설정

```python
        self.pub_raw       = self.create_publisher(Image,  'camera/image_raw', 10)
        self.pub_annotated = self.create_publisher(Image,  'hand_detection/image', 10)
        self.pub_landmarks = self.create_publisher(String, 'hand_detection/landmarks', 10)
        self.pub_detected  = self.create_publisher(Bool,   'hand_detection/detected', 10)
        self.pub_count     = self.create_publisher(Int32,  'hand_detection/hand_count', 10)

        # 30fps 타이머
        self.timer = self.create_timer(1.0 / 30.0, self.timer_callback)
        self.frame_ts_ms = 0    # VIDEO 모드에 필요한 단조증가 타임스탬프 (ms)
        self.frame_count = 0
```

### 5-5. 타이머 콜백 - 프레임 처리 흐름

```python
    def timer_callback(self):
        # 1. 카메라에서 프레임 읽기
        ret, frame = self.cap.read()

        # 2. 원본 이미지 ROS 토픽 발행
        raw_msg = self.bridge.cv2_to_imgmsg(frame, encoding='bgr8')
        self.pub_raw.publish(raw_msg)

        # 3. BGR → RGB 변환 후 MediaPipe 이미지로 래핑
        rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
        mp_image = mp.Image(image_format=mp.ImageFormat.SRGB, data=rgb)

        # 4. 손 랜드마크 검출 (VIDEO 모드: 타임스탬프 ms 단위로 전달)
        result = self.landmarker.detect_for_video(mp_image, self.frame_ts_ms)
        self.frame_ts_ms += 33  # 약 30fps → 33ms 간격

        # 5. 검출 결과를 이미지에 그리기 + 토픽 발행
        for hand_lm, handedness in zip(result.hand_landmarks, result.handedness):
            label = handedness[0].category_name  # 'Left' or 'Right'
            score = handedness[0].score

            # 21개 랜드마크 좌표를 픽셀 좌표로 변환
            px = [(int(lm.x * w), int(lm.y * h)) for lm in hand_lm]

            # 관절 연결선 (초록)
            for start, end in HAND_CONNECTIONS:
                cv2.line(annotated, px[start], px[end], (0, 255, 0), 2)
            # 관절 점 (빨강)
            for x, y in px:
                cv2.circle(annotated, (x, y), 4, (0, 0, 255), -1)

        # 6. OpenCV 화면 표시 (q키로 종료)
        cv2.imshow('Hand Detection', annotated)
        cv2.waitKey(1)

        # 7. 나머지 토픽 발행
        self.pub_annotated.publish(...)
        self.pub_landmarks.publish(...)   # JSON
        self.pub_detected.publish(...)    # Bool
        self.pub_count.publish(...)       # Int32
```

### 5-6. 손 랜드마크 21개 관절 구조

```
              8   12  16  20
              |   |   |   |
              7   11  15  19
              |   |   |   |
              6   10  14  18
              |   |   |   |
        4     5   9   13  17
        |     |
        3     |
        |   (손바닥)
        2
        |
        1
        |
        0 (손목)
```

| ID | 위치 |
|----|------|
| 0 | 손목 |
| 1~4 | 엄지 |
| 5~8 | 검지 |
| 9~12 | 중지 |
| 13~16 | 약지 |
| 17~20 | 소지 |

---

## 6. 빌드

### 6-1. 일반 빌드

```bash
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --packages-select shkim_media
```

### 6-2. symlink-install 빌드 (권장)

Python 파일을 수정한 후 **재빌드 없이 바로 반영**됩니다.

```bash
colcon build --packages-select shkim_media --symlink-install
```

빌드 성공 출력:
```
Starting >>> shkim_media
Finished <<< shkim_media [2.1s]
Summary: 1 package finished [2.4s]
```

### 6-3. 워크스페이스 환경 로드

빌드 후 반드시 실행해야 노드를 인식합니다.

```bash
source ~/ros2_ws/install/setup.bash
```

`.bashrc`에 추가하면 터미널 시작 시 자동 적용:

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 7. 실행 및 사용법

### 7-1. 기본 실행

```bash
source ~/ros2_ws/install/setup.bash
ros2 run shkim_media hand_detection_node
```

정상 실행 시 출력:
```
[INFO] [hand_detection_node]: HandDetectionNode started
[INFO] [hand_detection_node]: Camera: /dev/video0 | Model: /home/shkim/.mediapipe_models/hand_landmarker.task
[INFO] [hand_detection_node]: Running... frame=90        ← 3초마다 출력
[INFO] [hand_detection_node]: Hand detected: Right (conf=0.98)  ← 손 감지 시
```

화면: OpenCV 창 `Hand Detection`이 열리며 실시간 영상 표시

| 상태 | 화면 표시 |
|------|----------|
| 손 없음 | 상단 `No hand detected` (빨간 글씨) |
| 손 감지 | 상단 `Hands: 1` (초록 글씨) + 랜드마크 선/점 |
| 종료 | 영상 창에서 `q` 키 |

### 7-2. 파라미터 변경 실행

```bash
ros2 run shkim_media hand_detection_node --ros-args \
  -p camera_index:=0 \
  -p max_num_hands:=1 \
  -p min_detection_confidence:=0.8 \
  -p min_tracking_confidence:=0.6 \
  -p model_path:=/home/shkim/.mediapipe_models/hand_landmarker.task
```

### 7-3. 토픽 확인 (별도 터미널)

```bash
source ~/ros2_ws/install/setup.bash

# 활성 토픽 목록
ros2 topic list

# 손 감지 여부 실시간 확인
ros2 topic echo /hand_detection/detected

# 손 개수 확인
ros2 topic echo /hand_detection/hand_count

# 랜드마크 좌표 확인
ros2 topic echo /hand_detection/landmarks

# 발행 주기 확인 (30Hz 근처여야 정상)
ros2 topic hz /camera/image_raw
```

---

## 8. 발행 토픽 상세

| 토픽 이름 | 메시지 타입 | 내용 |
|-----------|-----------|------|
| `/camera/image_raw` | `sensor_msgs/Image` | USB 카메라 원본 영상 (bgr8) |
| `/hand_detection/image` | `sensor_msgs/Image` | 랜드마크 그려진 주석 영상 (bgr8) |
| `/hand_detection/landmarks` | `std_msgs/String` | 손 관절 21개 좌표 JSON |
| `/hand_detection/detected` | `std_msgs/Bool` | 손 감지 여부 (true/false) |
| `/hand_detection/hand_count` | `std_msgs/Int32` | 감지된 손 개수 (0~2) |

### landmarks JSON 형식

```json
[
  {
    "hand_index": 0,
    "handedness": "Right",
    "confidence": 0.9823,
    "landmarks": [
      {"id": 0,  "x": 0.512, "y": 0.743, "z": 0.001},
      {"id": 1,  "x": 0.498, "y": 0.681, "z": -0.023},
      {"id": 2,  "x": 0.480, "y": 0.612, "z": -0.045},
      ...
      {"id": 20, "x": 0.390, "y": 0.520, "z": -0.089}
    ]
  }
]
```

- `x`, `y`: 0.0 ~ 1.0 정규화 좌표 (이미지 너비/높이 기준)
- `z`: 상대 깊이 (손목 기준, 음수 = 카메라 방향)
- 손이 없을 때: 빈 배열 `[]`

---

## 9. 트러블슈팅

### `AttributeError: module 'mediapipe' has no attribute 'solutions'`

mediapipe 0.10.x에서 legacy API(`mp.solutions`)가 제거됐습니다.
Tasks API로 코드를 변경해야 합니다.

```python
# ❌ 구버전 (0.9.x 이하)
mp_hands = mp.solutions.hands
mp_draw  = mp.solutions.drawing_utils

# ✅ 신버전 (0.10.x 이상)
from mediapipe.tasks.python.vision import HandLandmarker, HandLandmarkerOptions
```

### `NumPy 2.x` 충돌 오류

```
A module that was compiled using NumPy 1.x cannot be run in NumPy 2.x
```

해결:
```bash
pip install "numpy<2.0" --break-system-packages
```

### `FileNotFoundError: hand_landmarker.task`

모델 파일이 없는 경우:
```bash
mkdir -p ~/.mediapipe_models
wget -O ~/.mediapipe_models/hand_landmarker.task \
  https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task
```

### `Cannot open /dev/video0`

카메라 연결 확인:
```bash
ls /dev/video*          # 카메라 장치 목록 확인
v4l2-ctl --list-devices # 상세 정보
```

다른 번호로 실행:
```bash
ros2 run shkim_media hand_detection_node --ros-args -p camera_index:=2
```

### `WARNING: landmark_projection_calculator.cc`

mediapipe 내부 경고로 동작에 영향 없습니다. 무시해도 됩니다.

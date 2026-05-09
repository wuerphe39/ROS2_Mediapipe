# ROS2 Jazzy + MediaPipe Hand Detection 설정 가이드

- **OS**: Ubuntu 24.04 (Noble Numbat) on VMware Workstation 17 Player
- **ROS2**: Jazzy Jalisco
- **MediaPipe**: 0.10.35 (Tasks API)
- **사용자**: wuerphe39
- **작성일**: 2026-05-09

---

## 시스템 구성도

```mermaid
flowchart TD
    subgraph HOST["Windows 호스트"]
        CAM["노트북 내장 웹캠"]
        VIDEO["손 제스처 영상 파일\n(WIN_*.mp4)"]
    end

    subgraph VM["Ubuntu 24.04 (VMware Player)"]
        subgraph VIRTUAL["가상 카메라 레이어"]
            V4L2LB["/dev/video10\nv4l2loopback"]
            FFMPEG["ffmpeg\n-stream_loop -1"]
        end

        subgraph ROS2["ROS2 Jazzy 워크스페이스 (~/ros2_ws)"]
            subgraph PKG1["shkim1 패키지"]
                NODE1["my_node\n(Publisher + Subscriber\n+ Timer)"]
                TOPIC1["/chatter\nstd_msgs/String"]
            end

            subgraph PKG2["shkim_media 패키지"]
                NODE2["hand_detection_node"]
                MP["MediaPipe\nHandLandmarker\n(VIDEO mode)"]

                subgraph TOPICS["ROS2 토픽 발행"]
                    T1["/camera/image_raw\nsensor_msgs/Image"]
                    T2["/hand_detection/image\nsensor_msgs/Image"]
                    T3["/hand_detection/landmarks\nstd_msgs/String (JSON)"]
                    T4["/hand_detection/detected\nstd_msgs/Bool"]
                    T5["/hand_detection/hand_count\nstd_msgs/Int32"]
                end
            end
        end

        DISPLAY["cv2.imshow()\nHand Detection 창"]
    end

    CAM -->|"USB 직접 패스스루\n(실패: V4L2 버퍼 손상)"| VM
    VIDEO -->|"드래그 앤 드롭"| FFMPEG
    FFMPEG -->|"rawvideo yuv420p"| V4L2LB
    V4L2LB -->|"camera_index:=10"| NODE2
    NODE2 --> MP
    MP --> TOPICS
    NODE2 --> DISPLAY
    NODE1 --> TOPIC1
```

---

## 전체 진행 순서

```mermaid
flowchart LR
    A["1. ROS2 Jazzy\n설치"] --> B["2. 환경변수\n설정"]
    B --> C["3. ros2_ws\n워크스페이스 생성"]
    C --> D["4. shkim1\n패키지 생성 및 테스트"]
    D --> E["5. MediaPipe\n의존성 설치"]
    E --> F["6. shkim_media\n패키지 생성"]
    F --> G["7. 웹캠 문제\n해결"]
    G --> H["8. v4l2loopback\n가상 카메라 설정"]
    H --> I["9. 노드 실행\n및 테스트"]
```

---

## 1. ROS2 Jazzy 설치

### 1-1. 로케일 설정
```bash
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
```

### 1-2. Universe 저장소 및 GPG 키
```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg
```

### 1-3. APT 저장소 추가 (반드시 한 줄)
```bash
sudo python3 -c "
with open('/etc/apt/sources.list.d/ros2.list', 'w') as f:
    f.write('deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu noble main\n')
"
```

### 1-4. 패키지 설치
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ros-jazzy-desktop
sudo apt install -y ros-dev-tools
```

### 1-5. 환경변수 등록
```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

설치 확인:
```bash
printenv ROS_DISTRO   # jazzy 출력
```

---

## 2. 워크스페이스 및 shkim1 패키지

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python --node-name my_node shkim1
```

빌드 및 실행:
```bash
cd ~/ros2_ws
colcon build --packages-select shkim1
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
ros2 run shkim1 my_node
```

---

## 3. MediaPipe 의존성 설치

```bash
sudo apt install python3-pip -y
pip install mediapipe --break-system-packages
pip install "numpy<2.0" --break-system-packages   # numpy 2.x 비호환
```

확인:
```bash
python3 -c "import mediapipe as mp; print(mp.__version__)"   # 0.10.35
```

Hand Landmarker 모델 다운로드:
```bash
mkdir -p ~/.mediapipe_models
wget -O ~/.mediapipe_models/hand_landmarker.task \
  https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task
```

---

## 4. shkim_media 패키지

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python shkim_media
```

### 파일 구조
```
~/ros2_ws/src/shkim_media/
├── shkim_media/
│   ├── __init__.py
│   └── hand_detection_node.py
├── package.xml
├── setup.py
└── resource/shkim_media
```

빌드:
```bash
cd ~/ros2_ws
colcon build --packages-select shkim_media --symlink-install
source ~/ros2_ws/install/setup.bash
```

---

## 5. 웹캠 문제 및 v4l2loopback 해결

### 가상 카메라 생성
```bash
sudo apt install v4l2loopback-dkms ffmpeg -y
sudo modprobe v4l2loopback devices=1 video_nr=10 card_label="VirtualCam"
```

### 영상 스트리밍 (터미널 1)
```bash
ffmpeg -re -stream_loop -1 -i ~/Desktop/ROS2_Mediapipe/WIN_20260509_17_39_35_Pro.mp4 \
  -f v4l2 -vcodec rawvideo -pix_fmt yuv420p /dev/video10
```

### 노드 실행 (터미널 2)
```bash
export DISPLAY=:0
source ~/ros2_ws/install/setup.bash
ros2 run shkim_media hand_detection_node --ros-args -p camera_index:=10
```

---

## 6. 발행 토픽 확인

```bash
ros2 topic list
ros2 topic echo /hand_detection/detected
ros2 topic echo /hand_detection/hand_count
ros2 topic hz /camera/image_raw
```

---

## 문제점 및 해결 방법

```mermaid
flowchart TD
    P1["❌ ros2 --version\n오류"] -->|"해결"| S1["✅ printenv ROS_DISTRO\n사용"]
    P2["❌ pip not found"] -->|"해결"| S2["✅ sudo apt install\npython3-pip -y"]
    P3["❌ NumPy 2.x 충돌\n(mediapipe 임포트 실패)"] -->|"해결"| S3["✅ pip install 'numpy<2.0'\n--break-system-packages"]
    P4["❌ VMware 가상 카메라\n프레임 손상 (초록 화면)"] -->|"해결 시도"| S4["MJPG/YUYV 포맷 변경\n해상도 낮추기\nV4L2 백엔드 명시"]
    S4 -->|"실패"| P5["❌ USB 직접 패스스루\n(V4L2 버퍼 손상)"]
    P5 -->|"해결"| S5["✅ v4l2loopback\n가상 카메라 + 영상 파일"]
    P6["❌ qt.qpa.xcb\n디스플레이 없음 오류"] -->|"해결"| S6["✅ export DISPLAY=:0\n설정 후 실행"]
```

### 상세 문제 분석

---

### 문제 1: `ros2 --version` 오류

**증상**
```
ros2: error: unrecognized arguments: --version
```

**원인**: ROS2 Jazzy는 `--version` 플래그를 지원하지 않음

**해결**
```bash
printenv ROS_DISTRO   # 출력: jazzy
```

---

### 문제 2: pip not found

**증상**
```
Command 'pip' not found, but can be installed with: sudo apt install python3-pip
```

**원인**: Ubuntu 24.04 최소 설치 시 pip가 기본 포함되지 않음

**해결**
```bash
sudo apt install python3-pip -y
```

---

### 문제 3: NumPy 2.x 호환 오류

**증상**
```
A module that was compiled using NumPy 1.x cannot be run in NumPy 2.4.4
```

**원인**: mediapipe 0.10.x 내부 바이너리가 NumPy 1.x 기준으로 컴파일됨.
pip가 의존성으로 NumPy 2.4.4를 자동 설치하면서 충돌 발생.

**해결**
```bash
pip install "numpy<2.0" --break-system-packages
```

---

### 문제 4: VMware 웹캠 프레임 손상 (핵심 문제)

**증상**
- OpenCV 창에서 화면 상단 일부만 실제 영상, 나머지는 초록색
- 저장된 단일 프레임도 동일하게 손상됨
- ffplay 실행 시: `Dequeued v4l2 buffer contains corrupted data` 반복 출력
- 픽셀 값 분석: `mean BGR = [0.87, 153.2, 0.58]` (순수 초록)

**원인 분석**

| 시도 | 결과 |
|------|------|
| MJPG 포맷 설정 | `Corrupt JPEG data` 오류 |
| YUYV 포맷 명시 | 동일하게 손상 |
| 해상도 320x240 | 동일하게 손상 |
| FPS 15로 낮춤 | 동일하게 손상 |
| USB 직접 패스스루 | V4L2 커널 레벨에서 데이터 손상 |
| USB 2.0 모드 변경 | 동일하게 손상 |

VMware Workstation 17 Player의 웹캠 패스스루가 해당 노트북 내장캠(720p HD Camera)과 호환되지 않음. USB 전송 중 YUYV 데이터의 크로마(UV) 채널이 손상되어 전체 프레임이 초록으로 렌더링됨.

**해결**: v4l2loopback 가상 카메라 사용

```bash
# 가상 카메라 생성
sudo modprobe v4l2loopback devices=1 video_nr=10 card_label="VirtualCam"

# Windows에서 녹화한 손 영상을 가상 카메라로 공급
ffmpeg -re -stream_loop -1 -i [영상파일] \
  -f v4l2 -vcodec rawvideo -pix_fmt yuv420p /dev/video10

# 노드를 가상 카메라로 실행
ros2 run shkim_media hand_detection_node --ros-args -p camera_index:=10
```

---

### 문제 5: SSH 환경에서 OpenCV 창 오류

**증상**
```
qt.qpa.xcb: could not connect to display
qt.qpa.plugin: Could not load the Qt platform plugin "xcb"
```

**원인**: SSH 접속 시 디스플레이 서버가 없음

**해결**
```bash
export DISPLAY=:0
ros2 run shkim_media hand_detection_node
```

---

## 참고: MediaPipe API 버전 주의

| 버전 | API | 비고 |
|------|-----|------|
| 0.9.x 이하 | `mp.solutions.hands` | Legacy, 사용 불가 |
| **0.10.x 이상** | `mediapipe.tasks.python.vision` | **현재 사용** |

```python
# ❌ 구버전
mp_hands = mp.solutions.hands

# ✅ 신버전 (0.10.x)
from mediapipe.tasks.python.vision import HandLandmarker, HandLandmarkerOptions
```

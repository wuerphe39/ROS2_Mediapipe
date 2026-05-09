# ROS2 Jazzy 설치 및 shkim1 패키지 설정 가이드

- **OS**: Ubuntu 24.04 (Noble Numbat)
- **ROS2 배포판**: Jazzy Jalisco
- **작성일**: 2026-04-26

---

## 목차

1. [ROS2 Jazzy 설치](#1-ros2-jazzy-설치)
2. [환경 변수 설정](#2-환경-변수-설정)
3. [워크스페이스 생성](#3-워크스페이스-생성)
4. [shkim1 패키지 생성](#4-shkim1-패키지-생성)
5. [노드 코드 작성](#5-노드-코드-작성)
6. [빌드 및 실행](#6-빌드-및-실행)
7. [패키지 구조 설명](#7-패키지-구조-설명)
8. [자주 쓰는 명령어](#8-자주-쓰는-명령어)

---

## 1. ROS2 Jazzy 설치

### 1-1. 로케일 설정

```bash
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
```

### 1-2. Universe 저장소 활성화

```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
```

### 1-3. ROS2 GPG 키 등록

```bash
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg
```

### 1-4. ROS2 APT 저장소 추가

> **주의**: 반드시 한 줄로 작성해야 합니다. 줄바꿈이 들어가면 `Malformed entry` 오류가 발생합니다.

```bash
sudo python3 -c "
with open('/etc/apt/sources.list.d/ros2.list', 'w') as f:
    f.write('deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu noble main\n')
"
```

파일 내용 확인 (한 줄로 표시되어야 함):

```bash
cat /etc/apt/sources.list.d/ros2.list
# 출력 예시:
# deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu noble main
```

### 1-5. 패키지 설치

```bash
sudo apt update && sudo apt upgrade -y

# 데스크탑 풀 설치 (RViz2, 데모 포함)
sudo apt install -y ros-jazzy-desktop

# 개발 도구 설치 (colcon, rosdep 등)
sudo apt install -y ros-dev-tools
```

---

## 2. 환경 변수 설정

매 터미널마다 수동으로 `source`하지 않도록 `.bashrc`에 추가합니다.

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

설치 확인:

```bash
ros2 --version
# 출력 예시: ros2 jazzy
```

---

## 3. 워크스페이스 생성

ROS2에서는 작업 공간(workspace)을 별도로 만들어 패키지를 관리합니다.

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
```

디렉토리 구조:

```
~/ros2_ws/
├── src/        ← 패키지 소스 코드를 여기에 저장
├── build/      ← colcon 빌드 시 자동 생성
├── install/    ← colcon 빌드 시 자동 생성
└── log/        ← colcon 빌드 시 자동 생성
```

---

## 4. shkim1 패키지 생성

`ros2 pkg create` 명령으로 Python 패키지를 생성합니다.

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python --node-name my_node shkim1
```

옵션 설명:
- `--build-type ament_python`: Python 기반 패키지
- `--node-name my_node`: 기본 노드 파일 `my_node.py` 자동 생성
- `shkim1`: 패키지 이름

생성된 파일 구조:

```
~/ros2_ws/src/shkim1/
├── shkim1/
│   ├── __init__.py
│   └── my_node.py      ← 노드 소스 코드
├── test/
│   ├── test_copyright.py
│   ├── test_flake8.py
│   └── test_pep257.py
├── package.xml          ← 패키지 메타정보 및 의존성
├── setup.cfg
├── setup.py             ← 빌드 설정 (entry_points 포함)
└── resource/
    └── shkim1
```

---

## 5. 노드 코드 작성

`~/ros2_ws/src/shkim1/shkim1/my_node.py` 파일:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class MyNode(Node):
    def __init__(self):
        super().__init__('my_node')
        # 퍼블리셔: 'chatter' 토픽에 String 메시지 발행 (큐 크기 10)
        self.publisher_ = self.create_publisher(String, 'chatter', 10)
        # 서브스크라이버: 'chatter' 토픽 구독
        self.subscription = self.create_subscription(
            String, 'chatter', self.listener_callback, 10)
        # 1초마다 timer_callback 실행
        self.timer = self.create_timer(1.0, self.timer_callback)
        self.count = 0

    def timer_callback(self):
        msg = String()
        msg.data = f'Hello from shkim1: {self.count}'
        self.publisher_.publish(msg)
        self.get_logger().info(f'Published: "{msg.data}"')
        self.count += 1

    def listener_callback(self, msg):
        self.get_logger().info(f'Received: "{msg.data}"')


def main(args=None):
    rclpy.init(args=args)
    node = MyNode()
    rclpy.spin(node)         # 노드가 종료될 때까지 대기
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

### 주요 개념

| 개념 | 설명 |
|------|------|
| `Node` | ROS2의 기본 단위. 통신의 주체 |
| `Publisher` | 토픽에 메시지를 **발행**하는 객체 |
| `Subscription` | 토픽의 메시지를 **구독**하는 객체 |
| `Timer` | 일정 주기로 콜백 함수를 **반복 실행** |
| `rclpy.spin()` | 노드를 계속 실행 상태로 유지 |

### setup.py의 entry_points 확인

노드를 `ros2 run` 명령으로 실행하려면 `setup.py`에 진입점이 등록되어 있어야 합니다.

`~/ros2_ws/src/shkim1/setup.py`:

```python
entry_points={
    'console_scripts': [
        'my_node = shkim1.my_node:main'
        #  ↑실행명령  ↑패키지명.파일명:함수명
    ],
},
```

---

## 6. 빌드 및 실행

### 빌드

```bash
cd ~/ros2_ws
colcon build --packages-select shkim1
```

- `--packages-select shkim1`: shkim1 패키지만 빌드 (전체 빌드 시 옵션 생략)
- 빌드 성공 시 `install/` 폴더에 결과물 생성

### 워크스페이스 환경 로드

빌드 후 반드시 실행해야 노드를 인식합니다.

```bash
source ~/ros2_ws/install/setup.bash
```

`.bashrc`에 추가하면 터미널 시작 시 자동 적용:

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### 노드 실행

```bash
ros2 run shkim1 my_node
```

정상 실행 시 출력 예시:

```
[INFO] [my_node]: Published: "Hello from shkim1: 0"
[INFO] [my_node]: Received: "Hello from shkim1: 0"
[INFO] [my_node]: Published: "Hello from shkim1: 1"
[INFO] [my_node]: Received: "Hello from shkim1: 1"
```

`Ctrl+C`로 종료합니다.

---

## 7. 패키지 구조 설명

### package.xml

패키지 이름, 버전, 의존성을 정의합니다.

```xml
<package format="3">
  <name>shkim1</name>
  <version>0.0.0</version>
  <description>TODO: Package description</description>
  <maintainer email="shkim@todo.todo">shkim</maintainer>
  <license>TODO: License declaration</license>

  <!-- 테스트 의존성 -->
  <test_depend>ament_copyright</test_depend>
  <test_depend>ament_flake8</test_depend>
  <test_depend>ament_pep257</test_depend>
  <test_depend>python3-pytest</test_depend>

  <export>
    <build_type>ament_python</build_type>
  </export>
</package>
```

새로운 ROS2 메시지 패키지 의존성 추가 예시:

```xml
<depend>std_msgs</depend>
<depend>sensor_msgs</depend>
```

### setup.py

Python 패키지 빌드 설정 파일입니다. 새 노드를 추가할 때 `console_scripts`에 등록해야 합니다.

```python
entry_points={
    'console_scripts': [
        'my_node = shkim1.my_node:main',
        # 새 노드 추가 시:
        # 'new_node = shkim1.new_node:main',
    ],
},
```

---

## 8. 자주 쓰는 명령어

### 토픽 관련

```bash
# 현재 활성화된 토픽 목록
ros2 topic list

# 특정 토픽 메시지 실시간 출력
ros2 topic echo /chatter

# 토픽 발행 주기 확인
ros2 topic hz /chatter

# 토픽에 직접 메시지 발행 (테스트용)
ros2 topic pub /chatter std_msgs/String "data: 'test message'"
```

### 노드 관련

```bash
# 실행 중인 노드 목록
ros2 node list

# 특정 노드 정보 확인
ros2 node info /my_node
```

### 빌드 관련

```bash
# 전체 워크스페이스 빌드
cd ~/ros2_ws && colcon build

# 특정 패키지만 빌드
colcon build --packages-select shkim1

# 심볼릭 링크로 빌드 (Python 코드 수정 시 재빌드 불필요)
colcon build --packages-select shkim1 --symlink-install
```

> **팁**: `--symlink-install` 옵션을 사용하면 Python 파일 수정 후 재빌드 없이 바로 반영됩니다.

### 패키지 관련

```bash
# 새 Python 패키지 생성
ros2 pkg create --build-type ament_python --node-name <노드명> <패키지명>

# 설치된 패키지 목록 확인
ros2 pkg list | grep shkim1
```

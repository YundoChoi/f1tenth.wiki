# ROS/명령어

## ROS 쉘 명령어

- `roscd` /ros+cd(changes directory): ROS 패키지 또는 스택의 디렉토리 변경 명령어
- `rospd` /ros+pushd: ROS 디렉토리 인덱스에 디렉토리 추가
- `rosd` /ros+directory: ROS 디렉토리 인덱스 확인 명령어
- `rosls` /ros+ls(lists files): ROS 패키지의 파일 리스트를 확인하는 명령어
- `rosed` /ros+ed(editor): ROS 패키지의 파일을 편집하는 명령어
- `roscp` /ros+cp(copies files): ROS 패키지의 파일 복사하는 명령어

## ROS 실행 명령어

- `roscore` /ros+core : matser (ROS 네임 서비스) + rosout (stdout/stderr) + parameter server (매개변수관리)
- `rosrun` /ros+run : 패키지의 노드를 실행하는 명령어
- `roslaunch` /ros+launch : 패키지의 노드를 복수개 실행하는 명령어
- `rosclean` /ros+clean : ROS 로그 파일을 체크하거나 삭제하는 명령어

## ROS 정보 명령어

- `rostopic` /ros+topic : ROS 토픽 정보를 확인하는 명령어
- `rosservice` /ros+service : ROS 서비스 정보를 확인하는 명령어
- `rosnode` /ros+node  : ROS의 노드 정보를 얻는 명령어
- `rosparam` /ros+param(parameter) : ROS 파라미터 정보를 확인, 수정 가능한 명령어
- `rosmsg` /ros+msg : ROS 메시지 선언 정보를 확인하는 명령어
- `rossrv` /ros+srv : ROS 서비스 선언 정보를 확인하는 명령어
- `roswtf` /ros+wtf : ROS 시스템 선언 정보를 확인하는 명령어
- `rosversion` /ros+version : ROS 패키지 및 배포 릴리즈 버전의 정보를 확인하는 명령어
- `rosbag` /ros+bag : ROS 메세지를 기록, 재생하는 명령어
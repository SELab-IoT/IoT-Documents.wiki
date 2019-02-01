# IoT Access Control Project Document

## PEP(Policy Entry Point)

### Overview
- XACML에서 PEP는 유저로부터 XACML 접근제어 요청을 받아 PDP(Policy Decision Point)로 전달하고 PDP에서 반환하는 결과(Permit/Deny/Indeterminate/NA)에 따라 유저의 요청을 수행하거나 거부하는 포인트를 지칭한다.
- 본 프로젝트의 PEP는 사물 인터넷 자원에 접근하기 위한 요청을 받고 결과에 따라 접근제어를 수행하는 엔티티이다.

### Constraints(Environment - Raspberry PI)
- 블루투스가 켜져있어야 한다.
- resources/profile/pep.profile 파일이 작성되어 있어야 한다.
  - 즉, 자신의 ip 주소를 이미 알고있으며 변하지 않는다는 것을 가정한다.
- 외부에서 ip를 통해 접속할 수 있어야 한다.
  - 즉, 공인, 고정 아이피가 할당되어 있어야 한다.

### Architecture
![PEP 아키텍처](/pictures/PEP/PEP_Architecture.png)

### Bluetooth API
#### 1. Get PEP Profile
- Description: PEP 프로필을 파일을 읽고 반환한다.  C로 작성된 별도의 프로그램에서 처리한다[[Note 1](PEP#notes)].
- Request: **"profile"** 문자열을 시리얼로 전송
- Response: **'resources/profile/pep.profile'** 파일을 시리얼로 반환

#### 2. Close
- Description: PEP Profile을 얻어온 후 블루투스 연결을 닫기 위한 명령이다.
- Request: **"close"** 문자열을 시리얼로 전송


### REST API

#### 1. Login to PEP
- Description: 유저 ID와 플랫폼 매니저로부터 발급받은 세션키로 PEP에 로그인한다.
- URL: /login (POST)
- Parameters

| Param Name | Description |
|--|--|
|userId | 유저의 ID |
|sessionKey | 유저가 플랫폼 매니저로부터 발급받은 세션키 |

#### 2.  Access Control
- Description: 유저로부터 받은 접근제어 요청을 플랫폼 매니저로 리퀘스트를 보내고 결과에 따라 유저가 요청한 디바이스 액션을 수행한다.
- URL: /devices/{deviceId}  (POST)
- Parameters 

| Param Name | Description | Example | 
|--|--|--|
| deviceId | 사용하고자 하는 디바이스의 식별자 | dev_1 |
| deviceName | 사용하고자 하는 디바이스의 이름 | aircon |
| macAddress | 사용하고자 하는 디바이스의 맥주소 | AA:BB:CC:DD:EE:FF |
| actionId | 디바이스에 대해 요청한 액션의 식별자 | act_1 |
| actionName | 디바이스에 대해 요청한 액션의 이름 | setTemperature |
| params | 액션에 필요한 파라미터. <br/>타입과 값을 json 포맷으로 포함한다. | {"name" : "temp", "type" : "integer", "value" : 30} |
| userId, sessionKey | 유저 인증을 위한 정보이다. | - |

#### 3. Device Scan
- Description: PEP 주변의 블루투스가 가능한 디바이스를 스캔하여 이름 목록을 반환한다. 스캔한 디바이스 목록은 PEP가 임시로 저장한다.
- URL: /devices/scan (GET)
- Result Example: ["speaker", "aircon"]

#### 4. Connect to Device
- Description: 디바이스와 연결하여 디바이스로부터 프로필을 받아오고 이를 Platform Manager에 업데이트한다.
- URL: /devices (POST)
- Parameters

| Param Name | Description | Example |
|--|--|--|
| deviceList | 연결하고자 하는 디바이스들의 이름 목록 | ["speaker", "aircon"] |
| userId, sessionKey | 유저 인증을 위한 정보이다. | - |


### Architecture
![PEP 아키텍처](pictures/PEP/architecture.png)
 #### Package Description
 - bluetooth-server - PEP 프로필만을 반환하는 블루투스 서버이다.
 - http-server - 실질적으로 PEP 역할을 수행하는 서버이다.
   - application - REST API의 첫 진입점이다. 비즈니스 로직을 구현한다.
   - service - 도메인 로직을 구현한다.
   - util - 유틸리티를 구현한다.
 - resources - 각종 리소스를 보관한다. 현재는 PEP Profile만을 보관하고 있다.

### Getting Started

#### GitHub 
- https://github.com/SELab-IoT/IoT-PEP

#### Usage
- 실행 명령어: **sudo ./server.sh** [[Note 5](PEP#notes)]

### Notes
- Note 1 
  > C로 먼저 짜다가 Flask로 옮겨가서 이미 짜놓은 것만 쉘 스크립트 사용해서 별도로 돌리게 되었습니다.
- Note 2. 실수로라도 지우면 안되는 것들
  1. __init\__.py를 지우지 마세요.
  2. resources 디렉토리를 지우지 마세요
  3. server.sh를 지우지 마세요.
- Note 3. 반드시 README를 읽어주세요.
- Note 4. 프로젝트 종료시 main.py의 debug=True를 debug=False로 바꿔주세요.
- Note 5. 서버 종료 커맨드를 만들지 않아 강제종료밖에 안되는데 강제종료 후 서버 재시작시 **"Socket Already Used"** 에러가 발생합니다.
  - 라즈베리 파이를 재부팅하는게 제일 빠른 해결책입니다.
- Note 6. 서버 실행은 반드시 server.sh를 사용해서 해주세요. 자세한 내용은 README에 적어놓았습니다.

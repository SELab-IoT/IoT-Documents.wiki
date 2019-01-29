# IoT Access Control Project Document

## Android Application

### Overview
- Android Application은 유저가 IoT 플랫폼에 PEP와 디바이스를 등록하고 사용하기 위한 안드로이드 애플리케이션이다. 
- 유저에게 PEP 등록 기능, Device 등록 기능, Device 사용 기능, 정책 편집기 기능을 제공한다.
  - 현재 정책 편집기는 구현되지 않은 상태이다(2019/01).

### Constraints(Environment - Android Device)
- 안드로이드 기기의 블루투스가 켜져있는 상태여야 한다.
- PEP 등록 기능을 사용하기 위해서는 PEP와 사전에 페어링 되어있어야 한다.
- PEP 등록 기능을 사용하기 위해서는 PEP가 안드로이드 주변에 있어야 한다.
- PEP에서 디바이스 등록/사용 기능은 블루투스와 관계없다.
- Platform Manager의 IP는 하드코딩 되어있다.
  - IP가 바뀔 경우 HttpUtil 클래스에서 바꿔줄 것.

### Architecture
![안드로이드 애플리케이션 아키텍처](pictures/AndroidApplication/architecture.png)
 - presentation
   - 액티비티 클래스들의 패키지
 - presentation.adapter
   - 액티비티의 RecyclerView(*구 ListView)를 위한 어댑터 클래스들의 패키지
 - controller
   - 각 액티비티에서 비즈니스 로직을 구현하는 Controller 클래스들의 패키지
 - domain
   - 도메인 클래스들의 패키지
 - util
   - Http, 블루투스 통신, 다이어로그 UI, 해시 등 편의상 구현한 클래스들의 패키지
 - layout
   - 안드로이드 액티비티 레이아웃 xml 파일들

### Getting Started

#### GitHub 
- https://github.com/SELab-IoT/IoT-Application

#### Usage

#### Main Menu
<img width="33%" height="33%" alt="메인 메뉴" src="pictures/AndroidApplication/MainMenuActivity.jpg" />

애플리케이션 시작시의 첫 화면이다.  
유저는 '새 PEP 등록', '등록된 PEP 목록', '정책 작성' 중 하나의 메뉴를 선택할 수 있다.  
앱 실행시 미리 등록해둔 유저로 자동 로그인되도록 만들어놓은 상태이다.

#### 새 PEP 등록
<img width="33%" height="33%" alt="새 PEP 등록 : 페어링 된 기기 목록" src="pictures/AndroidApplication/PEPRegistrationActivity.jpg" />  

새 PEP 등록 메뉴이다.  
휴대폰의 블루투스가 켜져있어야 하며 휴대폰과 페어링된 기기의 목록을 보여준다.  
PEP와 미리 페어링 되어있어야 한다(연결되어 있을 필요는 없다).  
아래 '페어링 된 기기 목록' 버튼을 누르면 페어링 목록이 새로고침된다.  

<img width="33%" height="33%" alt="새 PEP 등록 : PEP 선택" src="pictures/AndroidApplication/PEPRegistrationActivity_OnSelectedPEPHasNoGroup.jpg" />  

목록에서 PEP를 선택하면 PEP가 플랫폼에 등록되어있는지 여부에 따라 다른 동작을 수행한다.  

1. PEP가 아직 플랫폼에 등록되어있지 않다면, 아래 둘 중 하나의 선택지를 보여준다.

| 새 PEP Group을 생성하고 PEP를 등록 | 기존에 생성한 PEP Group에 PEP를 등록 |
|--|--|
|<img width=49% alt="새 PEP 등록 : 새 PEP Group 생성" src="pictures/AndroidApplication/NewPEPGroupActivity.jpg" /> <img width=49% alt="새 PEP 등록 : 새 PEP Group 생성 성공" src="pictures/AndroidApplication/NewPEPGroupActivity_OnSuccess.jpg" />|<img alt="새 PEP 등록 : 유저의 PEP Group 목록" src="pictures/AndroidApplication/PEPGroupListActivity.jpg" />|

	
2. PEP가 이미 플랫폼에 등록되어 있다면, 유저가 해당 PEP가 속한 PEP Group에 가입하기 위한 패스워드를 입력받는다.
<img width="33%" height="33%" alt="PEP Group 가입을 위한 패스워드 입력" src="pictures/AndroidApplication/PEPRegistrationActivity_AddUserToGroup.jpg" />  

적법한 유저는 PEP Group의 패스워드를 알고 있다고 가정한다.

새 PEP 등록 과정을 거친 후, 유저와 PEP, PEP Group간의 관계가 Platform Manager에 업데이트 된다.

#### PEP 사용
<img width="33%" height="33%" alt="등록된 PEP 목록" src="pictures/AndroidApplication/PEPListActivity.jpg" />  

Platform Manager로부터 유저가 속한 모든 PEP Group의 PEP 목록을 가져와 보여준다.  
'등록된 PEP 목록 조회' 버튼 클릭시 목록을 새로고침 한다.  

<img width="33%" height="33%" alt="등록된 PEP 목록 : 선택지" src="pictures/AndroidApplication/PEPListActivity_OnPEPSelected.jpg" />  

PEP 목록 선택시 2개의 선택지를 보여준다.

1. Device 등록
PEP 주변의 디바이스를 등록한다.  
1.1. PEP 주변 블루투스 디바이스 검색
<img width="33%" height="33%" alt="Device 등록" src="pictures/AndroidApplication/DeviceRegistrationActivity.jpg" />  

PEP 주변의 블루투스 디바이스 목록을 검색하여 보여준다(약 6초정도 소요).  
'PEP 주변의 연결 가능한 DEVICE 검색' 버튼 클릭시 다시 검색하여 목록을 새로고침한다.

1.2. 디바이스 등록 완료  
<img width="33%" height="33%" alt="Device 등록 완료" src="pictures/AndroidApplication/DeviceRegistrationActivity_OnSuccess.jpg" />  

사용자는 등록하기 원하는 디바이스를 선택한다.  
선택한 디바이스에 문제가 없다면(전원 혹은 블루투스가 꺼져있거나, 플랫폼에 적합한 디바이스가 아닌 경우) 등록이 완료된다.  


2. Device 사용
해당 PEP에 등록된 디바이스를 사용한다(* 실제 등록 정보는 PEP가 아닌 Platform Manager에 저장되어 있다.).  
2.1. 사용 가능한 디바이스 목록
<img width="33%" height="33%" alt="Device 사용" src="pictures/AndroidApplication/DeviceListActivity.jpg" />  

등록된 Device 목록을 보여준다.  
해당 정보는 Platform Manager로부터 가져온다.

2.2. 선택한 디바이스의 액션 목록  
<img width="33%" height="33%" alt="Device 사용 : 액션 목록" src="pictures/AndroidApplication/ActionListActivity.jpg" />  

선택한 Device에서 사용 가능한 행동(액션)들의 목록을 보여준다.  

2.3. 선택한 액션 수행

| 파라미터 입력 | 액션 성공 |
| -- | -- |
|<img width="50%" alt="Device 사용 : 액션 목록 : 파라미터 입력" src="pictures/AndroidApplication/ActionExecuteActivity.jpg" />|<img width="50%" alt="Device 사용 : 액션 목록 : 성공" src="pictures/AndroidApplication/ActionExecuteActivity_OnSuccess.jpg" />|

선택한 행동(액션)의 파라미터를 입력하는 액티비티이다.  
구현의 편의상 문자열로 직접 입력받는다.  
**값과 타입의 도메인이 불일치(e.g. true->True, Boolean -> boolean)하는 이슈가 있다.**  
현재는 XACML 리퀘스트를 보낼 때 PEP에서  **XACML 도메인 맵퍼**를 구현했으므로 Device 쪽의 도메인에 맞춰서 입력하도록 한다(**util/xacml_request_builder.py 참조**).  
> 필요하다면 Device쪽을 전면적으로 수정하거나, PEP에 **Device 도메인 맵퍼**를 구현할 것.
> 혹시 **Device 도메인 맵퍼**를 구현한다면 **XACML 도메인 맵퍼** 구현을 참고하는 것을 추천

정책 편집기 액티비티는 현재 미구현 상태이다.  
> 차후 구현하게 된다면 PolicyEditorActivity에 구현하도록 한다.

### Notes
- 액티비티를 하나 구현할 때마다 해당 액티비티에서의 비즈니스 로직을 담당하는 컨트롤러 클래스를 하나씩 구현하였다.
  - 차후 **정책 편집기 액티비티**를 구현할 때도 설계상의 일관성을 유지하기 위해 가급적 이 방식을 따르는 것을 권장한다.
- HTTP 통신 사용시 util.http 패키지의 클래스들을 활용할 수 있다.
  - 사용법은 DeviceRegistrationController 클래스의 requestDevicesRegistration 메서드를 참고.
- DialogUtil 클래스로 프로그래스 바나 간단한 다이어로그 메시지들을 보여줄 수 있다.

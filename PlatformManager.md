# IoT Access Control Project Document

## Platform Manager

### Overview
- 프로젝트의 사물 인터넷 플랫폼 및 접근제어를 관장하는 서버

### Constraint
- 고정, 공인 아이피가 할당되어 있어야 한다.
- MySQL, Java8(JRE 1.8) 이상이 설치되어 있어야 한다.
  - JPA를 사용하므로 설정을 변경하여 MySQL외의 DB를 사용할 수도 있다.
  - DB 변경시 application.properties 파일 수정 후 리빌드 할 것
 

### Architecture

#### Packages

![Platform Manager 아키텍처](pictures/PlatformManager/architecture.png)
 - controller
   - REST API와 로직을 담당한다.
   - 로직 부분은 분리하여 차후 service 패키지로 이전할 것을 권장한다[[Note 1](PlatformManager#notes)].
 - service
   - 로직을 담당하는 패키지이다.
 - util
   - 유틸리티 클래스들을 모아놓은 패키지이다.
 - database
   - SpringBoot JPA에 맞게 모델과 레포지터리 인터페이스를 작성하여 모아놓은 패키지이다.
 - pdp
    - PDP 엔진을 생성, 사용하고 관련 로직을 구현하는 패키지이다.
    - PEP로부터 받은 접근제어 리퀘스트를 XACML 리퀘스트 변환하는 클래스를 포함한다.
    - 외부에서 접근할 필요가 있을 시 controller 패키지에서 일부 PDPInterface API를 REST API로 딸 것.

#### Database

![Platform Manager DB Schema](pictures/PlatformManager/db-schema.png)
 - User - 유저의 기본 정보를 저장한다.(id, pw 등)
 - UserProfile - 유저의 상세 프로필을 저장한다. 쉽게 확장할 수 있도록 별도의 모델로 분리하였다.
 - PEPGroup - PEP의 그룹을 관리한다. N명의 유저와 M개의 PEP를 가정하여 PEP Group의 개념을 도입하였으나 현재는 1개의 PEP만을 사용하므로 큰 의미를 갖지 못한다. 
 - GroupMember - 각 PEP 그룹에 속하는 유저들의 목록을 저장한다.
 - PEP - PEP의 정보를 저장한다.
 - Device - 사물 인터넷 디바이스 정보를 저장한다. 해당 디바이스를 관리하는 PEP를 외래키로 가진다.
 - DeviceAction - 디바이스별 수행 가능한 액션을 저장한다.
 - PDP[[Note 3](PlatformManager#notes)] - config.xml에 작성된 PDP의 목록을 저장한다.
   - 현재는 1개의 PDP만을 사용하지만, 정책 집합 분류에 따라 여러 개의 PDP를 사용하게 될 수 있다.
 
### REST API
### 1. Login

#### 1) Login
- Description
  - 플랫폼 매니저에 로그인하여 세션키를 발급받는다. 
  - 세션키의 유효 시간은 1시간이며 만료된 후에는 다시 로그인하여 새 세션키를 발급받아야 한다.
- URL: /login (POST)
- Parameters

| Param Name | Description | Example |
|--|--|--|
| userId | 유저의 ID | - |
| userPW | 유저의 비밀번호. SHA3-256 해시되어있다. | - |

- Response

| Event | Response | Description |
|--|--|--|
| Login Success | {"sessionKey" : "발급된 세션키"} | 로그인 성공시 세션키를 발급하여 반환한다. |
| Login Failed | {"error" : "실패 이유"} | 로그인 실패시 실패 사유를 반환한다. |

---

#### 2) Check Session Key
- Description
	- 세션키가 유효한 세션키인지 확인한다.
	- 만료된 세션키를 세션 목록에서 전부 제거한다.
- URL: /session (POST)
- Parameters

| Param Name | Description | Example |
|--|--|--|
| userId | 유저의 ID | - |
| sessionKey | 로그인 때 발급받은 세션키 | - |

- Response: { "authenticated" : true/false }

---

#### 3) Login User List (For Debug Only)
- Description
	- 현재 로그인된 모든 유저들의 ID와 세션키를 보여준다.
	- 세션키 체크 전까지는 만료된 유저들도 목록에 남아있다.
	- 오직 디버깅 용도이므로 프로젝트 종료 후 제거할 것.
- URL: /users (GET)
- Response: [[유저1, 세션키1], [유저2, 세션키2], ...]

---

### 2. PEP Registration[[Note 4](PlatformManager#notes)]

#### 1) 새 PEP 그룹 생성 후 PEP 추가
- Description: 새 PEP 그룹을 생성하고 선택한 PEP를 그룹에 추가한다.
- URL: /groups (POST)
- Parameters

| Param Name | Description |
|--|--|
| userId | 유저의 ID |
| pepGroupName | 유저가 입력한 PEP 그룹 이름 |
| pepGroupPW | 유저가 입력한 PEP 그룹의 패스워드. SHA3-256으로 해시되어있다. |
| pepProfile | PEP로부터 받은 프로필 |

- Response
  { "success" : true/false, "reason" : "success가 false인 경우 실패 원인" }


---

#### 2) 기존 PEP 그룹에 PEP 추가
- Description: 기존의 PEP 그룹에 선택한 PEP를 추가한다.
- URL: /groups (POST)
- Parameters

| Param Name | Description | Example |
|--|--|--|
| userId | 유저의 ID | - |
| pepGroupId | 선택한 PEP 그룹의 식별자. 그룹명과는 별개이며 정수로 표현한다.| 3 |
| pepProfile | PEP로부터 받은 프로필 | - |

- Response: 
  { "success" : true/false, "reason" : "success가 false인 경우 실패 원인" }


---

#### 3) 유저를 PEP 그룹에 추가
- Description
	- 선택한 PEP가 이미 속한 그룹이 있는 경우, 인증 후 유저를 PEP 그룹에 추가한다.
	- 적법한 유저는 그룹의 패스워드를 이미 알고있다고 가정한다.
- URL: /groups (POST)
- Parameters

| Param Name | Description |
|--|--|
| userId | 유저의 ID |
| pepGroupId | PEP 그룹의 식별자 |
| pepGroupPW | PEP 그룹의 패스워드 |

- Response
  { "success" : true/false, "reason" : "success가 false인 경우 실패 원인" }


---

#### 4) Search PEP Group
- Description: 
- URL: /groups/{userId}/{pepId} (GET)
- Parameters

| Param Name | Description | Example |
|--|--|--|
| userId | 유저의 ID. URL에 포함된다. | - |
| pepId | PEP의 식별자. URL에 포함된다. | pep_1 |

- Response

| Event | Response Example | Description |
|--|--|--|
| PEP has a PEP Group | { "hasGroup" : true, "pepGroupId" : 3 } | PEP가 속한 그룹이 있음을 알리고 소속된 그룹의 식별자를 반환한다. |
| PEP has no PEP Group | { "hasGroup" : false } | PEP가 속한 그룹이 없음을 알린다. |
| User not found | { "error" : "No User Info" } | 적법한 유저가 아닌경우의 에러메시지[[Note 5](PlatformManager#notes)]. |


### 3. Get PEP Group Profile for given User

#### 1) Get PEP Profiles
- Description
	- 유저가 속한 모든 PEP 그룹에 대한 정보를 반환한다.
	- PEP 그룹 프로필에는 그룹에 속한 PEP 프로필과 디바이스 프로필이 포함된다.
- URL: /pep-group/profile/ (POST)
- Parameters

| Param Name | Description |
|--|--|
| userId | 유저의 ID |
| sessionKey | 로그인시 발급받은 세션키 |

- Response(Example)
<pre><code>[
	{
		"pepGroupId" : 1,
		"pepGroupName" : "family",
		"pepProfiles" : [
			{
				"pepId" : "PEP 식별자",
				"pepName" : "PEP 이름",
				"ip" : "xxx.xxx.xxx.xxx:port",
				"deviceProfiles" : [
					{
						"deviceId" : "Device 식별자",
						"deviceName" : "Device 이름 (e.g. aircon)",
						"macAddress" : "FF:FF:FF:FF:FF:FF",
						"actions":[
							{
								"actionId" : "DeviceAction 식별자",
								"actionName" : "DeviceAction 이름(e.g. turnOn)",
								//params는 JSON 문자열(테이블이 너무 복잡해진다).
								"params" : "[{\"type\":\"boolean\", \"name\":\"power\"}]"  //예시임
							},
							{ 다른 액션 ... }
						]
					},
					{ 다른 디바이스 ... }
				]
			}, 
			{ 다른 PEP ... }
		]
	},
	{ 다른 PEP Group ...}
]</code></pre>


---

### 4. Device Registration

#### 1) Update Devices
- Description: 디바이스 등록 기능. 기 등록된 디바이스를 업데이트 할 수도 있다.
- URL: devices/{pepId} (POST)
- Parameters

| Param Name | Description | Example |
|--|--|--|
| pepId | 디바이스를 등록하는 PEP의 식별자. URL에 포함된다. | pep_1
| - | PEP가 디바이스들로 부터 받은 프로필들의 목록 | [{Device 1 Profile}, {Device 2 Profile}, ...] |

- Response: { "success" : true/false }

---

### 5. PDP

#### 1) Evaluate Request
- Description: PEP로부터 접근제어 요청을 받아 PDP 정책 평가 결과를 반환한다.
- URL: /evaluate (POST)
- Request(Example)
<pre><code>{
	"body" : [
		{
			"category" : "subject", 
			"attributes" : [
				{
					"values" : [
						{
							"type" : "http://www.w3.org/2001/XMLSchema#string", 
							"value" : "johnson"
						}
					], 
					"id" : "subject_id"
				}
			]
		}, 
		{ "category" : "resource", "attributes" : ... }, 
		{ "category" : "action", "attributes" : ... }, 
		{ "category" : "params", "attributes" : ... }, 
	], 
	"pepId" : "pep_1"
}</code></pre>

- Response(Example)
<pre><code>&ltResponse xmlns="urn:oasis:names:tc:xacml:3.0:core:schema:wd-17"&gt
	&ltResult&gt
		&ltDecision&gtPermit&lt/Decision&gt
		&ltStatus&gt
			&ltStatusCode Value="urn:oasis:names:tc:xacml:1.0:status:ok"/&gt
		&lt/Status&gt
	&lt/Result&gt
&lt/Response&gt
</code></pre>


---

#### 2) Reload PDP
- Description
	- Balana PDP 엔진을 선택한 PDP로 리로드한다.
	- config.xml 파일에 PDP들이 설정되어있다.
	- config.xml 파일이 변경되거나, 정책 파일이 변경될 경우 호출할 것.
- URL: /reload (POST)
- Parameters

| Param Name | Description | Example |
|--|--|--|
| pdpName | 리로드 하고자 하는 PDP 이름 | pdp1

- Response

| Event | Response | Description |
|--|--|--|
| No PDP name | 400 | 파라미터에 pdpName을 넣지 않은 경우 Bad Request |
| Reload Failed | 400 | 리로드 중 예외 발생(e.g. config.xml에 없는 pdpName) |
| Reload Success | "reloadSuccess" | 리로드 성공[[Note 6](PlatformManager#notes)] |


---

### Getting Started

#### GitHub 
- https://github.com/SELab-IoT/IoT-PlatformManager

#### Usage

- **maven package** 명령 실행시 target 디렉토리에 jar 파일이 생성된다.
- 반드시 **res**와 **conf** 폴더를 jar 파일이 있는 디렉토리에 같이 넣어야 한다.
- 실행 명령어: **java -jar 패키지된_jar_파일명.jar**
- 테스트를 위한 DB 목업: **util/Mockup.java** 참고
	- 현재, 기본으로 하나의 User와 PDP를 넣고있다.
	- **PDP는 반드시 DB에 있어야 한다(정책 평가시 해당 PDP가 없으면 예외가 발생한다).**

### Notes
- Note 1. 시간이 남는다면 controller 패키지의 로직을 service 패키지로 옮기는 리팩토링 하는 것을 권장합니다(현재는 PEP 등록 로직만 분리되어 있습니다).
- Note 2. SpringBoot에 대해 어느정도 이해가 필요합니다. 특히 JPA쪽이 어렵습니다.
- Note 3. 구현이 오래되어 다소 부정확할 수 있습니다.
	- 프로토콜 상의 오류를 고친 이후, 몇몇 모델 클래스(테이블)는 실제로 사용되지 않을 수도 있습니다.
	- 하지만 혹시 모르기 때문에 일단 남겨두었습니다.
- Note 4. **/groups (POST)** 는 외부에서 봤을 때 오버로딩되어있습니다.
	- 구현 상으로는 REST는 오버로딩이 없기 때문에 파라미터에 따라 직접 분기를 나눴습니다.
- Note 5. 좀 더 엄격하게 REST API를 작성하고자 한다면 **HTTP Code 404나 400을** 반환하도록 한다(단, 이 경우 애플리케이션도 수정해야 한다).
- Note 6. 처음 구현할 때는 간단하게 문자열로만 반환하게 했는데 필요하다면 JSON으로 바꾸는 것을 권장( e.g. { "success" : true } ).

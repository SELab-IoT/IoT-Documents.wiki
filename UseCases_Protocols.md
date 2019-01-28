# IoT Access Control Project Document

## Use Cases & Protocols

### Overview
- 이 문서에서는 Application, Platform Manager, PEP, Device간의 통신 프로토콜을 명세합니다.
- 기능별 유즈케이스 및 시퀀스 다이어그램을 바탕으로 기술합니다.

### 0. Auto Login
![Auto Login 프로토콜](pictures/UseCases_Protocols/Seq_AutoLogin.png)

<pre><code>
1. Login
URL: [Platform Manager]/login (POST)
Request Body:
{
	"userId" : "유저 아이디",
	"userPW" : SHA3-256("유저 패스워드")
}

3. return sessionKey
Response:
{
	"sessionKey" : "플랫폼 매니저가 발급한 세션키"
}

</code></pre>

> 현재 애플리케이션에서는 로그인 실패시의 예외는 처리하고 있지 않습니다.

### 1. PEP 등록
![PEP 등록 프로토콜](pictures/UseCases_Protocols/Seq_PEPRegistration.png)

<pre><code>
1. PEP Group 조회
URL: [Platform Manager]/groups/{userId}/{pepId} (GET)

2. return PEP Group
Response:
2a. PEP가 속한 PEP Group이 있을 시
{
	"hasGroup" : true,
	"pepGroupId" : 1 // 정수(long)
}
2b. PEP가 속한 PEP Group이 없을 시
{
	"hasGroup" : false
}

</code></pre>

#### 1.1. PEP Profile 조회(Request PEP Profile)
![PEP Profile 조회 프로토콜](pictures/UseCases_Protocols/Seq_PEPProfile.png)

<pre><code>
3. PEP 프로필 요청(via 블루투스)
PEP의 MAC 주소로 시리얼 통신
Request:
"profile"

4. return PEP 프로필
Response:
{
	"profile":{
		"pepId" : "PEP의 식별자",
		"pepName" : "PEP 이름",
		"pepIp" : "xxx.xxx.xxx.xxx:port"
	}
}

</code></pre>

#### 1.2. PEP 그룹에 PEP 추가(Add PEP to PEP Group)
![PEP 그룹에 PEP 추가 프로토콜](pictures/UseCases_Protocols/Seq_AddPEPToPEPGroup.png)

<pre><code>
[새 그룹 생성]
3. 새 PEP 그룹 생성 요청
URL: [Platform Manager]/groups (POST)
Request Body:
{
	"userId" : "사용자 ID",
	"pepGroupName" : "새로 생성할 PEP 그룹의 이름",
	"pepGroupPW" : SHA3-256("새로 생성할 PEP 그룹의 패스워드"),
	"pepProfile" : "PEP로부터 조회한 PEP 프로필"
}

5. return ack/nack
Response:
5a. onSuccess
{
	"success" : true
}
5b. onFailure
{
	"success" : false,
	"reason" : "실패한 이유"
}

[기존 그룹에 추가]
9. PEP 그룹에 PEP 등록
URL: [PlatformManager]/groups (POST)
Request Body:
{
	"userId" : "사용자 ID",
	"pepGroupId" : "PEP를 추가하고자 하는 그룹의 식별자",
	"pepProfile" : "PEP로부터 조회한 PEP 프로필"
}

</code></pre>

#### 1.3. PEP 그룹에 사용자 가입(Add User to PEP Group)
![PEP 그룹에 사용자 가입 프로토콜](pictures/UseCases_Protocols/Seq_AddUserToPEPGroup.png)
<pre><code>
2. 그룹에 유저 가입 요청
URL: [Platform Manager]/groups (POST)
Request Body:
{
	"userId" : "사용자 ID",
	"pepGroupId" : "사용자가 가입하려는 PEP 그룹의 식별자",
	"pepGroupPW" : SHA3-256("사용자가 가입하려는 PEP 그룹의 패스워드")
}

4. return ack/nack
Response:
4a. onSuccess
{
	"success" : true
}
4b. onFailure
{
	"success" : false,
	"reason" : "실패한 이유"
}

</code></pre>

### 2. PEP 로그인(Login To PEP)
![PEP 로그인](pictures/UseCases_Protocols/Seq_LoginToPEP.png)

<pre><code>
3. PEP 로그인
URL: [PEP IP]/login (POST)
Request Body:
{
	"userId" : "사용자 ID",
	"sessionKey" : "Platform Manager로부터 발급받은 세션키"
}

4. 유저 세션키 인증 요청
URL: [Platform Manager]/session (POST)
Request Body:
{
	"userId" : "사용자 ID",
	"sessionKey" : "Application으로부터 받은 세션키"
}

6. return ack/nack
Response:
{
	"authenticated" : true/false
}

8. return ack/nack
Response:
{
	"login" : true/false
}

</code></pre>

### 3. Device 등록
![Device 등록 프로토콜](pictures/UseCases_Protocols/Seq_DeviceRegistration.png)

<pre><code>
1. PEP 주변 Device 스캔
URL: [PEP IP]/devices/scan (GET)

3. return Device 이름 목록
Response(Example):
["aircon", "speaker", ...]

6. Device 등록 요청
URL: [PEP IP]/devices (POST)
Request Body:
{
	"deviceList" : ["aircon", "speaker", ...],
	"userId" : "사용자 ID",
	"sessionKey" : "Platform Manager로부터 발급받은 세션키"
}

[선택된 모든 Device들에 대해]
7. Device 프로필 요청(via 블루투스)
Device의 MAC 주소로 시리얼 통신
Request:
"{ \"command\" : \"getProfile\"}"

8. return Device 프로필
Response:
{
    "deviceName": "Device 이름", 
    "command": "getProfile", 
    "deviceId": "Device 식별자", 
    "actions": [
        {
            "actionName": "Device Action 이름(e.g. setTemp)", 
            "params": [
                {
                    "type": "파라미터 타입(e.g. int)", 
                    "name": "파라미터 명(e.g. temp)"
                }, 
                { Device Action의 다른 파라미터들... }
            ], 
            "actionId": "Device Action 식별자"
        }, 
        { Device의 다른 Device Action 들... }
    ], 
    "macAddress": "FF:FF:FF:FF:FF:FF"
}

9. 선택한 모든 Device 등록
URL: [Platform Manager]/devices/{pepId} (POST)
[{Device 1 프로필}, {Device2 프로필}, ...]

11. return ack/nack
Response:
{"success" : true/false}

12. return ack/nack
Response:
{"success" : true/false}

</code></pre>

### 4. 디바이스 사용 요청/정책 평가
![접근 제어 프로토콜](pictures/UseCases_Protocols/Seq_DeviceUse.png)

<pre><code>
7. Device 사용 요청
URL: [PEP IP]/devices/deviceId (POST)
Request Body:
{
	"userId" : "사용자 ID",
	"sessionKey" : "Platform Manager로부터 발급받은 세션키"
	"deviceName" : "사용하고자 하는 Device 이름(e.g. aircon)",
	"macAddress" : "FF:FF:FF:FF:FF:FF",
	"actionName" : "요청하는 Device Action 이름(e.g. setTemp)",
	"actionId" : "요청하는 Device Action의 식별자",
	"params" : [
		{
			"name" : "파라미터 이름(e.g. temp)",
			"type" : "파라미터 타입(e.g. int)",
			"value" : "파라미터 값(e.g. "3" ; 타입과 관계없이 문자열로 전송한다)"
		},
		{ 다른 파라미터들 ... }
	]
}

9. 정책 평가 요청
URL: [Platform Manager]/evaluate (POST)
Request Body:
{
	'body': [
		{
			'category': 'subject', 
			'attributes': [
				{
					'values': [
						{
							'type': 'http://www.w3.org/2001/XMLSchema#타입', 
							'value': '값'
						}, 
						...
					], 
					'id': 'subject_id'
				}, 
				...
			]
		}, 
		{ 'category': 'resource', ... }, 
		{ 'category': 'action', ... }, 
		{ 'category': 'params', ... }
	], 
	'pepId': '요청 PEP 식별자'
}

11. return 정책평가결과
Response:
&ltResponse xmlns="urn:oasis:names:tc:xacml:3.0:core:schema:wd-17"&gt
	&ltResult&gt
		&ltDecision&gt정책평가결과(Permit/Deny/Ind/NA)&lt/Decision&gt
		&ltStatus&gt
			&ltStatusCode Value="urn:oasis:names:tc:xacml:1.0:status:ok"/&gt
		&lt/Status&gt
	&lt/Result&gt
&lt/Response&gt

[Permit]
12. Device Action 명령(via 블루투스)
Device MAC 주소로 시리얼 통신
Request:
{
	"actionName" : "Device Action 이름",
	"params" : ["값1", "값2", ...] //디바이스에서는 파라미터 순서에 따라 처리한다.
}

14. return ack/nack
Response:
{
	"result" : "Success"/"Failure"
}

15. return ack/nack
Response:
{
	"success" : true/false
}

</code></pre>

### *. 사용자의 PEP 그룹 목록 조회(Request PEP Group Profiles)
![사용자의 PEP 그룹 목록 조회 프로토콜](pictures/UseCases_Protocols/Seq_PEPGroupProfiles.png)

<pre><code>
1. PEP 그룹 목록 조회
URL: [Platform Manager]/pep-group/profile/ (POST)
Request Body:
{
	"userId" : "사용자 ID",
	"sessionKey" : "로그인시 발급받은 세션키"
}

3. return 조회 결과
Response Example
[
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
]

</code></pre>

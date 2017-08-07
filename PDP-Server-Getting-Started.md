# PDP 개발 환경 설정

## 1. Pulling GitHub Repository
>`1. git init  `  
`2. git remote add origin https://github.com/SELab-IoT/IoT-PDPServer.git  `  
`3. git pull origin master`

## 2. Project Import

### 1. For IntelliJ

#### Import Project
##### 1. 프로젝트를 Maven 프로젝트로 선택하여 Import를 한다.
<kbd>![Import project](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/import/pdp_intellij1.png)</kbd>

##### 2. Auto import를 체크한 후 import를 완료한다.
<kbd>![Import project](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/import/pdp_intellij2.png)</kbd>

### 2. For Eclipse
TBA

# 필수 숙지사항

## 1. config.xml 파일 작성 및 적용
<kbd>![pdp config](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/pdp_config.png?raw=true)</kbd>  
1. PDP 객체를 생성할 때, PDP 이름(**name 속성**)을 인자로 넣는 것으로 해당 PDP 설정을 선택할 수 있다.
2. PDP 설정에는 policyFinderModule 등의 각 모듈등을 설정할 수 있다.
    + policyFinderModule 속성에는 정책 파일 및 디렉토리를 지정할 수 있다.
    + combiningAlgFactory 속성에는 정책들의 결과를 조합하는 알고리즘을 지정할 수 있다.

## 2. 정책 및 XACML Request 작성
### 해당 내용은 sample 정책에 관련된 것이다. 자세한 정책 문법은 XACML 3.0 문서를 참고할 수 있다.
+ attributeFinderModule의 사용 없이 Request에서 category와 attributeId가 같은 attribute를 여러개 보낼 수 있다.
+ family에 대한 정책과 son에 대한 정책에서 family 정책 평가가 NA일 경우 Deny를 반환하도록 하기 위해 rule combine 정책을 deny-unless-permit로 사용하고 family 정책에는 항상 평가 요청이 되어야하기 때문에 Target에 해당되었던 family에 대한 부분을 Condition을 사용하였다.

### 1. conflict-family-policy.xml  
<kbd>![sample policy](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/conflict-family-policy.png?raw=true)</kbd>
### 2. HTTP Request (/resources/request/example-request 참조)
<kbd>![sample evaluate request](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/evaluate_request.png?raw=true)</kbd>

## 3. 정책 평가 요청
### 1. /evaluate 로 request body에 json 타입으로 request를 보낸다(사용툴 chrome 플러그인-postman).
<kbd>![postman-request](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/postman-request.png?raw=true)

### 2. body와 pepId가 있을 경우 PDPInterface의 evaluate를 실행한다.
<kbd>![pdpserver-evaluate](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/pdpserver-evaluate.png?raw=true)

### 3. pepId를 이용하여 PDPConfigName을 가져오고 PDPConfigName을 이용하여 설정파일 중 특정 PDP에 대한 설정으로 PDP 객체를 생성한 뒤 정책을 평가한다.
<kbd>![evaluate result](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/pdpserver-evaluate-result.png?raw=true)
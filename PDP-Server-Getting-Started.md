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
** 굳이 subject가 아니더라도 XACML 정책을 적절하게 작성하는 것으로 해결가능함 **  
** 이 부분 설명이 8/3일 이전 버전의 설명임 - 현재는 굳이 subject로 작성할 필요가 없음을 확인함.**  
+ 정책 안에서 하나의 속성이 다중 값을 가지는 경우(**e.g. role: family, father**) anyOf, allOf 속성과 같은 match 방법으로는 attributeFinderModule 없이 작동하기 어려웠다.  
+ 이를 해결하기 위해 anyOf, allOf 속성 대신 Subject로 attribute를 묶어줌으로써 Request에서 여러 attribute를 Subject로 보냈을 때 여러개의 role로 작동할 수 있도록 하였다.  

### 1. conflict-family-policy.xml  
<kbd>![sample policy](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/conflict-family-policy.png?raw=true)</kbd>
### 2. HTTP Request  
<kbd>![sample evaluate request](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/evaluate_request.png?raw=true)</kbd>
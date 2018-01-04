# PDP Server(Legacy)
## Objective
### What is PDP(Policy Decision Point) Server?
> 클라이언트로부터 **XACML 요청**을 받아 **XACML 정책에 따라 평가**하고 **XACML 정책 평가 결과를 반환**하는 **HTTP 서버**이다.
## Technology Used
### 1. XACML(eXtensible Access Control Markup Language)
> 접근 제어를 위한 OASIS 표준의 정책 언어로써, 접근 요청(XACML Request), 아키텍처(PEP, PDP, PAP, PRP, PIP), 정책(Policy), 정책 평가 결과(XACML Response)를 명세한다.
### 2. Balana PDP Engine
> WSO2에서 XACML 명세에 따라 구현한 오픈소스 정책 평가 엔진이다.  
본 프로젝트의 PDP Server에서는 코어만을 별도로 라이브러리화 하여 사용한다.
### 3. Java HTTP Server
> 클라이언트에게 HTTP API를 제공하기 위해 Java에서 제공하는 HTTPServer API를 사용한다.
## Design
### 1. Architecture Diagram
<kbd>![PDP Architecture Design](https://github.com/SELab-IoT/IoT-Documents/blob/master/Diagrams/arc.png)</kbd>
> PDP Server는 PDP 모듈과 복수의 정책 저장소를 포함한다.  
PDP 모듈은 Core 패키지와 Interface 패키지로 나뉘며 Core에서는 정책 평가 기능을 Interface에 제공한다.  
Interface는 Core를 활용하기 위한 인터페이스와 REST API를 제공하기 위한 서버로 이루어져 있다.  
정책 저장소에는 정책 집합마다 디렉토리가 존재하며 사용자는 정책 평가 요청시에 어떤 정책 집합을 사용할지 선택한다.

## Features
### 1. Get XACML request from HTTP client
<kbd>![XACML Request](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/HTTPRequest.PNG)</kbd>
> http://서버주소:8000/evaluate 으로 pepId와 body를 POST로 전송한다.  
pepId는 XACML 요청을 보낸 엔티티의 식별자이다.  
body에는 위 사진과 같이 XACML 요청을 담는다.  
### 2. Evaluate XACML Request with Policy
<kbd>![XACML Request](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/evaluate_request.png)</kbd>
XACML 정책 평가 요청  
<kbd>![XACML Response](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/pdpserver-evaluate-result.png)</kbd>
XACML 정책 평가 결과
> HTTP 요청으로 받은 pepId는 맵핑 테이블을 거쳐 해당 엔티티의 PDP 인스턴스를 식별하는 pdpId로 변환된다.  
해당 PDP 인스턴스로 XACML 요청(body)을 보내면 config.xml를 명시된 정책 집합 디렉토리(/resource/pdpId)의 정책들로 해당 XACML 요청을 평가한다.  
PDP는 위 사진과 같은 XACML 정책 평가 결과를 반환한다.

## Issues
### 1. pepId -> pdpId 맵핑 테이블
> 논의.  
pepId로 pdpId를 찾기 위한 맵핑 테이블을 누가 어떻게 저장해야 할지에 대해 논의하였다.

> 결론.  
추후 플랫폼 매니저 등 맵핑 테이블을 다른 엔티티에서 관리하게 될 경우 용이하게 사용 가능하도록 데이터베이스에 저장하도록 한다.

### 2. PDP 객체 보존에 관하여
> 논의.  
매 XACML 요청마다 매번 정책을 새로 로드하고 PDP 객체를 생성하기 때문에 오버헤드가 커지고 있다.  
이로 인해, 이후 정책 파일을 PAP와 같은 외부 엔티티로 옮길 경우 문제가 발생할 수 있다.  

> 결론.  
서버 실행시 config.xml에 명시된 PDP를 전부 생성한 후 PDP 인스턴스들을 컬렉션으로 갖고 있기로 한다.  
이후 정책이 수정될 때, 해당 정책을 사용하는 PDP 인스턴스만 새로 생성한다.

### 3. 플랫폼 매니저의 필요성에 관하여
> 논의.  
현재 실험 환경 구축에서 플랫폼상의 복수의 IoT 엔티티들과 사용자들과 이에 관련된 정책들을 맵핑하기 위한 방법이 전무하다.  
그러나, 이는 PDP에서 수행되어야 할 일이 아니며 PDP는 오로지 XACML 정책 평가 기능만을 수행해야만 한다.  

> 결론.  
플랫폼 매니저라는 IoT 엔티티와 사용자, 사용자 그룹, 관련 정책들을 다루는 엔티티를 별도로 만들기로 한다.
또한, 현재 PDP Server에서 코어와 인터페이스를 플랫폼 매니저에 이식하여 사용하도록 한다.

## Etc.
### 1. Sample Policy
> 그림과 함께 설명
### 2. About config.xml
> 그림과 함께 설명
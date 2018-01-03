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
> 클라이언트에게 HTTP API를 제공하기 위해 HTTPServer 클래스를 사용한다.
## Design
### 1. Architecture Diagram
<kbd>![PDP Architecture Design](https://github.com/SELab-IoT/IoT-Documents/blob/master/Diagrams/arc.png)</kbd>
> PDP Server는 PDP 모듈과 복수의 정책 저장소를 포함한다.
PDP 모듈은 Core 패키지와 Interface 패키지로 나뉘며 Core에서는 정책 평가 기능을 Interface에 제공한다.
Interface는 Core를 활용하기 위한 인터페이스와 REST API를 제공하기 위한 서버로 이루어져 있다.
정책 저장소에는 정책 집합마다 디렉토리가 존재하며 사용자는 정책 평가 요청시에 어떤 정책 집합을 사용할지 선택한다.

### 2. Communication Diagram
![alttext](imageurl)
> Diagram 설명
## Features
### 1. Evaluate XACML Request with Policy
> 설명
### 2. Get XACML request from HTTP client
> 그림과 함께 설명
## Issues
### 날짜1. 이슈명
> 무슨 이슈인지 설명
> 결론
### 날짜2. 이슈명
> 무슨 이슈인지 설명
> 결론
## Etc.
### 1. Sample Policy
> 그림과 함께 설명
### 2. About config.xml
> 그림과 함께 설명
# PDP Progress
> PDP 개발일지입니다.  
내용이 다소 정리하기 어려워 우선 자세히 작성했습니다.

## 6/29: PDP Develop Kick-off
> Balana 엔진을 라이브러리화(jar export)하여 프로젝트에 임포트했습니다.  
각종 디펜던시를 추가하기 쉽게 Maven 프로젝트로 생성했습니다.  
우선, 이전에 작성한 아버지와 자동차 샘플을 넣어놨습니다.  

## ~ 7/13: Project Setup
> Maven 숙련도가 낮아 pom.xml 작성에 난항을 겪었습니다.
Eclipse와 IntelliJ 어느 IDE에서도 Project Import 즉시 별도의 작업없이 개발가능하도록(IDE Agnostic) 프로젝트 설정을 완료했습니다.

## ~ 7/19: PDP Web Server 개발
> 우선 HTTP로 XACML Request를 받으면 샘플코드의 정책으로 평가를 한 후 결과를 반환하는 코드를 작성했습니다.

## ~ 7/30: 각종 Issue 해결
> 원래 생각한 것은 매우 단순했습니다.  
"PEP가 XACML Request를 PDP에게 보내면, PDP는 PEP에게 XACML Response를 되돌려준다."  
뿐이었으나, PDP에게 Request를 보내는 PEP가 복수인 경우 고려해야할 부분이 상당수 존재했습니다.  

> 고찰 1. PDP는 정책을 로드할 때, 파일 및 디렉토리들을 지정해서 해당 파일에 있는 정책을 로드합니다.  
만약 PEP에 따라 디렉토리가 달라진다고 할 때, PDP는 평가 요청이 어떤 PEP에서 왔는지 식별하고 
해당 PEP의 정책 파일들을 선택하여 정책을 리로드 해야합니다.  
그러나, 아두이노의 경우 별도의 저장장치가 없어 자신이 누구인지 식별할 방법이 없고,
PDP는 해당 PEP와 관련된 정책 디렉토리 이름을 알 수가 없습니다.  
또한 정책을 로드하는 Balana 객체의 경우 Singleton 객체일 뿐더러, 
별도의 setter 없이 생성자로 값을 집어넣기 때문에 리로드 자체가 불가능합니다.  
거기에 더해, 하나의 PEP가 하나의 정책 디렉토리와 연관되는 경우라면 일련의 PEPID와 디렉토리명의 맵핑규칙만 생각하면 되지만
여러개의 디렉토리와 연관된다면 별도의 파일이나 데이터베이스에 이를 기록할 필요가 있습니다.  
우선, PEP하나는 하나의 디렉토리에만 연관된다고 가정하고 PEP를 라즈베리파이로 개발하는 것으로 PEP 식별 문제를 해결했습니다.  
객체 생성문제는 Balana 객체가 아닌, PDP와 PDPConfig 객체를 매 요청마다 새로 생성하는 것으로 해결했으나 
추후 부하문제가 발생하는지 여부를 살펴볼 필요가 있습니다.  

> 고찰 2. SampleAttributeFinderModule에 관해..  
기존 샘플코드를 살펴보면 SampleAttributeFinderModule.java가 존재합니다.  
역할을 살펴보면, 예를들어 fred라는 값을 받으면 role: father로 바꿔주고 role: family를 추가한다음 정책 평가시 Designator에 대입하는 역할을 합니다.  
그러나, 이러한 AttributeFinderModule은 Domain-specific 하기 때문에 PEP에 따라 달라집니다.  
이러한 부분은 PEP에게 맡기거나 별도의 Attribute를 관리하는 곳을 만들어 바꿔줄 수 있도록 하면 PDP Server에는 
role: father이 오도록 할 수 있습니다.  
하지만 father은 XACML 정책 내에서 father로 인식이 되어야함과 동시에 family로도 인식이 되어야합니다. 이러한 역할을 AttributeFinderModule에서 하기 때문에 PEP에 따라 다른 AttributeFinderModule이 필요하게 됩니다. 혹은 데이터베이스 등을 통해 매 요청마다 검색하여 추가해야합니다.  
그렇다고 PEP에 따라 다른 AttributeFinderModule을 동적으로 생성하는 것도 무리가 있습니다.  
AttributeFinderModule에서 설명하기 다소 난감한 문제들(e.g. 복수의 Subject, 사용자 정의 속성 등)이 있으나,  
다행히 정책과 XACML 리퀘스트를 적절하게 작성하는 것으로 AttributeFinderModule을 별도로 구현하지 않고 해결할 수 있었습니다.  
(리퀘스트와 정책의 Category 및 Attribute Id를 일치시키고, <Subjects> 구문을 사용하는 것으로 해결했습니다.)

> 고찰 3. config.xml에 관해..  
![config 파일](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/progress/config.png?raw=true)  
config.xml에 pdp 속성으로 pdp 객체를 생성할 때 사용할 policyFinderModule, AttributeFinderModule, 정책 조합 알고리즘, Function등을 지정할 수 있습니다. 이러한 pdp 속성 여러개를 사용하는 것으로 여러 pdp에 대한 설정을 지정할 수 있습니다.
이러한 config.xml을 reload하는 방법으로 정책을 편집후에 reload하여 적용시킬 수 있습니다.
다만 고려할점은 config.xml 파일을 편집 중 reload를 하는 경우 문제가 생길 수 있기 때문에 편집 시에 lock을 걸 필요가 있습니다.  
다만 PAP에서 config.xml 파일을 직접 편집하는 경우가 없을 듯하여 큰 문제가 생기지 않을 것이라 생각됩니다.  
또한 config.xml 파일을 한 번 로드하면 reload 이외엔 쓰이지 않기 때문에 언제든지 편집이 이루어져도 문제가 생기지 않을 것 같습니다.  

> 고찰 4. Platform Server의 필요성에 관해..(별논)
정책 편집기에서 정책 작성자가 정책을 작성하기 위해서는 어떤 PEP 혹은 엔티티가 플랫폼상에 존재하는지 파악할 필요가 있습니다.  
일반 사용자가 정책을 작성하기 위해서는 정책 편집기에서 이를 파악하고 사용자가 쉽게 선택할 수 있도록 GUI를 제공해야 합니다.  
결국, PEP와 PEP의 엔티티를 관리하는(더 나아가 플랫폼 전체를 관리하는) 플랫폼 서버가 필요할 수 있습니다.
PAP(Policy Editor) 및 플랫폼 서버의 개발에 대해서는 차후 논의할 필요가 있습니다.

## ~ 8/7: 기존 Issue 해결
> 기존의 XACML 정책 및 Request에서는 AttributeFinderModule이 없으면 son attribute에 대해 family attribute를 추가하는 것이 불가능 하여 AttributeFinderModule이 필수적인 것처럼 보였습니다.

> 고찰 1. AttributeFinderModule의 제거  
기존의 문제점을 해결하기 위해 Subject를 사용하였습니다. 하지만 Subject는 특별한 문법이 아닌 의미상 묶어두는 것에 불과하다는 것을 알게 되어 Subject를 이용하지 않고 사용해보았습니다. Request에서 Category와 AttributeId가 같은 attribute를 여러개 보내는 것이 가능하며 이렇게 하면 정책 평가시 제대로 작동함을 확인하였습니다. 따라서 AttributeFinderModule를 사용하지 않고, Subject라는 특별한 속성을 사용하지 않아도 됨을 확인하였습니다. 하지만 request에 attribute가 잘못 작성된 경우 문제가 발생하였습니다. 해당 문제에 대해선 고찰 2를 통해 얘기해보겠습니다.

> 고찰 2. 기존 샘플 정책에 관해..  
기존의 정책의 경우 family가 아니면서 son인 경우(ex: amily, son) conflict-son-policy에는 son attribute가 있기 때문에 평가 요청이 들어가 나머지 attribute가 조건에 맞으면 Permit을 반환하지만, conflict-family-policy에는 amily이기 때문에 Target에서 벗어나 평가 요청이 들어가지 않습니다. 따라서 의도대로라면 Deny(family가 아니기 때문에)가 되어야하지만 Permit이 반환됩니다. 이러한 경우에 대해 반드시 평가가 요청되어야하는 경우(son-policy는 son일 경우 작동하면 되지만 family-policy는 모든 경우에 작동하여 family인지 판단 필요) Target이 아니라 Condition을 이용하여 검사하도록 하여 문제를 해결하도록 하였습니다.
* 이전 policy
<kbd>![family-before](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/progress/family-policy-before.png?raw=true)
* 변경 policy
<kbd>![family-after](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/progress/family-policy-after.png?raw=true)

## 8/7 ~ 8/8 (투자 시간: 3~4시간): 데이터베이스를 이용한 PEPId <-> PDP Name 맵핑
> PEP Id를 PDP Name으로 변경할 때 데이터베이스를 사용하여 구현하였습니다.
> ![pdp table](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/progress/pdp%20table.png?raw=true)

> ![pep table](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/progress/pep%20table.png?raw=true)

> 고찰 1. PEPId <-> PDP Name 맵핑에 대해
PEP id를 PDP Name으로 바로 사용할 수 있지 않을까 생각해보았습니다. 현재는 PEP id를 그냥 pep1,pep2이런식으로 지정한다고 가정하였습니다. 이 때 만약 PEP가 여러 PDP 객체에게 평가 요청을 보내는 경우(동시에 여러 PDP) pep1을 가지고 PDP Name을 검색했을 때 평가 요청을 해야하는 PDP객체가 2개 이상이기 때문에 PEP id을 PDP Name으로 사용할 수 없습니다. 하지만 만약 PEP가 항상 PDP객체 하나에게 평가 요청을 보내는 경우(1:1 관계) PEP id을 PDP Name으로 사용해도 무방하다고 생각했습니다. 다만 PEP id가 mac address같은 경우 PDP Name으로 사용할 수 없다고 생각되어지기 때문에 먼저 PEP id를 무엇으로 할지에 대한 결정이 우선시 되어야할 것같습니다.
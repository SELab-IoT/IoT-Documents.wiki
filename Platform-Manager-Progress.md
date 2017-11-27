# Platform Manager
> platform manager 개발 progress입니다.

## ~ 09/27
> platform manager의 설계를 작성하였습니다.
### PEP 등록
<kbd>![pep등록](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/platform%20manager/pep%EB%93%B1%EB%A1%9D.png?raw=true)
### Device 등록
<kbd>![device등록](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/platform%20manager/device%EB%93%B1%EB%A1%9D.png?raw=true)
### 조회
<kbd>![조회](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/platform%20manager/%EC%A1%B0%ED%9A%8C.png?raw=true)
### 정책 작성
<kbd>![정책 작성](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/platform%20manager/%EC%A0%95%EC%B1%85%20%EC%9E%91%EC%84%B1.png?raw=true)
### 정책 평가
<kbd>![정책 평가](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/platform%20manager/%EC%A0%95%EC%B1%85%20%ED%8F%89%EA%B0%80.png?raw=true)

## 11/27
> 플랫폼 매니저에 대한 정리중
# Platform Manager
> 정책을 작성하고 충돌을 해결하는 클라이언트를 사용자에게 제공하기 위해선 사용자, 사용자의 디바이스, 정책의 영향을 받는 다른 사용자들의 정보가 필요하다. 예를 통해 살펴보면, 스마트카에 대한 가족들의 정책을 작성하고자할 때, 먼저 타겟(스마트카) 리소스를 알아야할 것이다. 그리고 그 리소스를 누가(아들, 아버지 혹은 가족 전체 등) 사용할 수 있는지를 정의할 것이고, 사용할 수 있는 조건(시간, 동승자 여부 등)을 정의할 것이다. 이 것을 XACML을 바로 작성하는 것이 아니라 쉬운 인터페이스를 통해 작성할 수 있도록 할 경우 사용자가 리소스, 리소스를 사용할 사람들, 조건들에 대한 정보를 볼 수 있어야할 것이다. 따라서 이러한 정보를 수집하고 효과적으로 관리, 제공할 수 있는 중앙시스템이 필요하다. 이를 프로젝트 내에선 **플랫폼 매니저**(가칭)라고 한다. 

## Platform Manager 구현 기술
1. PDP Engine (balana)
> PDP Engine은 기존의 PDP Server에서 사용한 balana 엔진을 그대로 사용하였다. 새로운 PDP Engine을 찾는 것보단 기존의 공부했던 Engine을 사용하는 것이 학습 곡선을 줄이기 위한 방법이라고 생각하였다.
2. Spring boot
> 웹서버를 구현해야하기 때문에 웹 프레임워크를 사용해야 했다. balana 엔진이 자바로 구현되어 있는 점에서 같은 자바로 구현할 경우 구현 난이도가 낮아질 것이라고 판단하였다. 따라서 Java 웹 프레임워크 중 사이즈가 크고 활발하게 사용되고 있는 Spring을 선택하게 되었고, XML을 이용해서 하는 설정을 자바로 설정할 수 있도록 해주는 Spring boot를 사용하기로 하였다.
3. JPA repository
> JPA는 자바에서 사용되는 ORM들의 표준 인터페이스를 정의한 것이다. JPA 표준 인터페이스 덕분에 자바에서는 하나의 인터페이스를 통해 여러 ORM을 사용할 수 있다. 대표적인 JPA 구현체로는 하이버네이트, EclipseLink, OpenJPA 등이 있다. 이 중 가장 많이 쓰이기 때문에 사실상 표준과도 같은 Spring Data JPA를 사용하기로 하였다. Spring Data JPA에서는 메서드의 이름을 문법에 맞게 정의함으로써 별도의 쿼리문을 작성하지 않아도 메서드 이름으로 쿼리를 생성할 수 있다. JPA에서 지원하는 쿼리 생성 문법은 다음과 같다.

| Keyword |	Sample | JPQL snippet |
|:--------|:--------|:--------|
| And |	findByLastnameAndFirstname | … where x.lastname = ?1 and x.firstname = ?2 |
| Or | findByLastnameOrFirstname | … where x.lastname = ?1 or x.firstname = ?2 |
| Is,Equals | findByFirstname,findByFirstnameIs,findByFirstnameEquals | … where x.firstname = 1? |
| Between | findByStartDateBetween | … where x.startDate between 1? and ?2 |
| LessThan | findByAgeLessThan | … where x.age < ?1 |
| LessThanEqual | findByAgeLessThanEqual | … where x.age <= ?1 |
| GreaterThan | findByAgeGreaterThan | … where x.age > ?1 |
| GreaterThanEqual | findByAgeGreaterThanEqual | … where x.age >= ?1 |
| After | findByStartDateAfter | … where x.startDate > ?1 |
| Before | findByStartDateBefore | … where x.startDate < ?1 |
| IsNull | findByAgeIsNull | … where x.age is null |
| IsNotNull,NotNull | findByAge(Is)NotNull | … where x.age not null |
| Like | findByFirstnameLike | … where x.firstname like ?1 |
| NotLike | findByFirstnameNotLike | … where x.firstname not like ?1
| StartingWith | findByFirstnameStartingWith | … where x.firstname like ?1 (parameter bound with appended %) |
| EndingWith | findByFirstnameEndingWith | … where x.firstname like ?1 (parameter bound with prepended %) |
| Containing | findByFirstnameContaining | … where x.firstname like ?1 (parameter bound wrapped in %) |
| OrderBy | findByAgeOrderByLastnameDesc | … where x.age = ?1 order by x.lastname desc |
| Not | findByLastnameNot | … where x.lastname <> ?1 |
| In | findByAgeIn(Collection<Age> ages) | … where x.age in ?1 |
| NotIn | findByAgeNotIn(Collection<Age> age) | … where x.age not in ?1 |
| True | findByActiveTrue() | … where x.active = true |
| False | findByActiveFalse() | … where x.active = false |
| IgnoreCase | findByFirstnameIgnoreCase | … where UPPER(x.firstame) = UPPER(?1) |

## 구현
> 웹 서버를 만들기 위해 Spring의 구조대로 Controller와 Model을 분리하였으며 JPA Repository를 이용해 데이터베이스 연결을 하였다. 또한 PDPInterface의 경우 PDPServer에서 사용했던 것을 그대로 사용하였고 데이터베이스 연결 부분만 Repository로 변경하였다.

1. PDPInterface
> 싱글톤 객체로 사용하며 PDP 객체를 가지고 있다. PDP 객체에 실질적으로 평가를 요청하거나 PDP 객체를 만들어내는 역할을 하고 있다. 싱글톤 객체를 사용하는 이유는 PDP 객체에 대한 신뢰성을 보장하기 위해서이다. 예를 들어 PDP 객체가 여러 곳에 존재할 경우 여러 PEP가 PDP에 요청을 보내고 있는 상황에서 도중에 PDP 설정이 바뀌게 되면 서로 다른 설정을 가지고 있는 PDP 객체가 존재할 수 있고 이 때문에 PEP에게 신뢰성이 있는 평가를 제공할 수 없게 된다. 이를 막기 위해 PDP 객체를 중복 없이 가지고 있기 위해 싱글톤을 이용해서 사용하고 있다.
2. XACMLConverter
> 평가 요청을 하려는 데이터를 XACML 형태로 바꿔주는 Converter다. Json형태로 들어오는 요청으로 부터 attributes를 가져오고 각각의 attributes마다 category, id 등을 얻어내서 XACML Request를 만들어낸다. 현재는 Json 형태를 XACML 형태로 변환하는 부분만 되어있지만 앞으로 평가 결과 응답 역시 Json을 통해 쉬운 포맷으로 전달해야한다. XACML 변환을 PEP에서 하지 않는 이유는 리소스에 대한 정보를 PEP와 플랫폼 매니저 두 곳에서 가지고 있으면 정보 충돌이 일어날 수 있기 때문에 이를 방지하기 위해 플랫폼 매니저에서 그 정보를 모두 가지고 있도록 했기 때문이다. 따라서 PEP의 역할인 XACML 변환 기능을 플랫폼 매니저에서 하기로 하였다.

### 기능
1. pdp evaluate
> pep의 id를 이용해 pep가 이용하는 PDP 아름을 찾아낸다. PDP 이름을 이용해 PDP 객체를 찾아내며 PDP 객체에 평가 요청을 하게 된다. 이 때 아직 XACMLConverter가 사용되고 있지 않으며 단순하게 들어온 요청을 PDP에 전달하는 역할만 하고 있다. 추후에 XACML 변환기능을 추가하여 PEP의 변환 역할을 수행할 수 있도록 해야한다.
## Platform Manager 구현
1. PDP Engine (balana)
> PDP Engine은 기존의 PDP Server에서 사용한 balana 엔진을 그대로 사용하였다. 새로운 PDP Engine을 찾는 것보단 기존의 공부했던 Engine을 사용하는 것이 합리적이라고 판단하였다.
2. Spring boot
> 웹서버를 구현해야하기 때문에 웹 프레임워크를 사용해야 했다. balana 엔진이 자바로 구현되어 있는 점에서 같은 자바로 구현할 경우 구현 난이도가 낮아질 것이라고 판단하였다. 따라서 Java 웹 프레임워크 중 사이즈가 크고 활발하게 사용되고 있는 Spring을 선택하게 되었고, XML을 이용해서 하는 설정을 자바로 설정할 수 있도록 해주는 Spring boot를 사용하기로 하였다.
3. JPA repository
> JPA는 자바에서 사용되는 ORM들의 표준 인터페이스를 정의한 것이다. JPA 표준 인터페이스 덕분에 자바에서는 하나의 인터페이스를 통해 여러 ORM을 사용할 수 있다. 대표적인 JPA 구현체로는 하이버네이트, EclipseLink, OpenJPA 등이 있다. 이 중 가장 많이 쓰이기 때문에 사실상 표준과도 같은 Spring Data JPA를 사용하기로 하였다. Spring Data JPA에서는 메서드의 이름을 문법에 맞게 정의함으로써 별도의 쿼리문을 작성하지 않아도 메서드 이름으로 쿼리를 생성할 수 있다. JPA에서 지원하는 쿼리 생성 문법은 다음과 같다.

| Keyword |	Sample | JPQL snippet |
|:--------|:--------|:--------|
| And |	findByLastnameAndFirstname | … where x.lastname = ?1 and x.firstname = ?2 |
| Or | findByLastnameOrFirstname | … where x.lastname = ?1 or x.firstname = ?2 |
| Is,Equals | findByFirstname,findByFirstnameIs,findByFirstnameEquals | … where x.firstname = 1? |
| Between | findByStartDateBetween | … where x.startDate between 1? and ?2 |
| LessThan | findByAgeLessThan | … where x.age < ?1 |
| LessThanEqual | findByAgeLessThanEqual | … where x.age <= ?1 |
| GreaterThan | findByAgeGreaterThan | … where x.age > ?1 |
| GreaterThanEqual | findByAgeGreaterThanEqual | … where x.age >= ?1 |
| After | findByStartDateAfter | … where x.startDate > ?1 |
| Before | findByStartDateBefore | … where x.startDate < ?1 |
| IsNull | findByAgeIsNull | … where x.age is null |
| IsNotNull,NotNull | findByAge(Is)NotNull | … where x.age not null |
| Like | findByFirstnameLike | … where x.firstname like ?1 |
| NotLike | findByFirstnameNotLike | … where x.firstname not like ?1
| StartingWith | findByFirstnameStartingWith | … where x.firstname like ?1 (parameter bound with appended %) |
| EndingWith | findByFirstnameEndingWith | … where x.firstname like ?1 (parameter bound with prepended %) |
| Containing | findByFirstnameContaining | … where x.firstname like ?1 (parameter bound wrapped in %) |
| OrderBy | findByAgeOrderByLastnameDesc | … where x.age = ?1 order by x.lastname desc |
| Not | findByLastnameNot | … where x.lastname <> ?1 |
| In | findByAgeIn(Collection<Age> ages) | … where x.age in ?1 |
| NotIn | findByAgeNotIn(Collection<Age> age) | … where x.age not in ?1 |
| True | findByActiveTrue() | … where x.active = true |
| False | findByActiveFalse() | … where x.active = false |
| IgnoreCase | findByFirstnameIgnoreCase | … where UPPER(x.firstame) = UPPER(?1) |
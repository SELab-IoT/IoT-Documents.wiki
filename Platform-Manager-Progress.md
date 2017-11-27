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
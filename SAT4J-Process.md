git clone https://gitlab.ow2.org/sat4j/sat4j.git

mvnclean -DskipTests=true install 실행할 경우 maven-javadoc-plugin dependency에서 에러 발생
확인하면 단순 javadoc appending library이므로 pom.xml에서 2개 plugin 찾아서 주석처리, 처리 후 install

Project에 다양한 버전의 SAT4J가 존재하고 그 중 활용 가능성이 있는 패키지는 다음의 3개이다. JAVA로 쓰였기 때문에 범용성이 높은 반면 실행속도는 떨어지지만 아무래도 상관없다. MAVEN과 함께할 수 있다면 그걸로 족하다.

org.sat4j.core.jar : CNF의 SAT 문제 결정
org.sat4j.csp : CSP의 SAT 문제 결정
org.sat4j.pb : Pseudo Boolean 문제 결정

우리가 생성한 정책을 CNF Format이나 CSP, Pseudo Boolean의 형태로 자동 변환할 수 있다면 내장한 SAT4J를 활용해 정책의 Satisfiability를 판별할 수 있다.

예제 명제
> (A OR (NOT C)) AND (B OR C OR (NOT A))
 이와 같은 명제가 있다고 했을 때 CNF 파일 포맷으로 변환하면

> example.cnf
c This is comment.
c
p cnf 3 2
1 -3 0
2 3 -1 0

와 같은 형식으로 변환될 수 있다.

CNF format에서 c는 comment 라인을 의미한다. 더이상의 설명은 생략한다.

p는 problem line을 나타내는 것으로 p <format> <Variables> <Clauses>의 형식으로 사용한다.

<format>은 이 파일이 다른 프로그램에 의해 detect될 때 어떤 포맷인지를 알려주기 위한 영역으로 우리는 CNF파일을 작성하고 있기에 항상 cnf가 된다.
<Variables>는 현재 명제에서 사용되고 있는 변수의 개수를 의미하며 A,B,C 총 3개이므로 3을 기술한다.
<Clauses>는 클로져의 개수를 의미하는데 CNF(Conjuction Normal Form, 논리곱 정규식)의 이름 그대로 논리곱으로 이어진 클로져의 개수를 적어주면 된다.
(A OR (NOT C)) 
(B OR C OR (NOT A)) 2개다. 더이상의 설명은 생략한다.

Problem line(p~)의 정의가 끝나면 각 클로져의 내용을 숫자 변수로 치환하여 표현하면 되는데 A-1, B-2, C-3식으로 각 변수가 구별될 수 있는 형태로 치환하면 된다. 클로져의 특성 그대로 안쪽에는 Disjunction으로만 이어져 있기 때문에 각 변수만 표현해주면 되는데, Negation이 붙은 변수의 경우 -를 붙여 표시한다. 마지막 0은 클로져의 끝을 나타내는 discriminator이므로 추가해준다. 

이와 같은 룰을 따랐을 때 상기한 example.cnf가 완성되며 이를 실행해보면 다음과 같은 결과를 얻을 수 있다.

`PS C:\Users\KETI\IdeaProjects\sat4j\sat4j\org.sat4j.core\target> java -jar .\org.ow2.sat4j.core-2.3.6-SNAPSHOT.jar .\example.cnf`
`c SAT4J: a SATisfiability library for Java (c) 2004-2013 Artois University and CNRS`
`c This is free software under the dual EPL/GNU LGPL licenses.`
`c See www.sat4j.org for details.`
`c version 2.3.6-SNAPSHOT`
`c java.runtime.name     Java(TM) SE Runtime Environment`
`c java.vm.name          Java HotSpot(TM) 64-Bit Server VM`
`c java.vm.version       25.144-b01`
`c java.vm.vendor        Oracle Corporation`
`c sun.arch.data.model   64`
`c java.version          1.8.0_144`
`c os.name               Windows 10`
`c os.version            10.0`
`c os.arch               amd64`
`c Free memory           253382440`
`c Max memory            3808428032`
`c Total memory          257425408`
`c Number of processors  8`
`c --- Begin Solver configuration ---`
`c org.sat4j.minisat.constraints.MixedDataStructureDanielWL@4769b07b`
`c Learn all clauses as in MiniSAT`
`c LOGGER=java.util.logging.Logger@17a7cec2 claDecay=0.999 varDecay=0.95 conflictBoundIncFactor=1.5 initConflictBound=100`
`c VSIDS like heuristics from MiniSAT using a heap lightweight component caching from RSAT`
`c Expensive reason simplification`
`c Glucose 2.1 dynamic restart strategy`
`c Glucose 2 learned constraints deletion strategy (LBD updated on propagation) with timer check every 1000 if the learned constraints reach increasing bounds: 5000 step 1000`
`c timeout=2147483647s`
`c DB Simplification allowed=true`
`c Listener: org.sat4j.minisat.core.VoidTracing@65b3120a`
`c --- End Solver configuration ---`
`c solving .\example.cnf`
`c reading problem ...`
`c ... done. Wall clock time 0.006s.`
`c declared #vars     3`
`c #constraints  2`
`c constraints type`
`c org.sat4j.minisat.constraints.cnf.OriginalBinaryClause => 1`
`c org.sat4j.minisat.constraints.cnf.OriginalWLClause => 1`
`c 2 constraints processed.`
`c starts                : 1`
`c conflicts             : 0`
`c decisions             : 2`
`c propagations          : 3`
`c inspects              : 2`
`c shortcuts             : 0`
`c learnt literals       : 0`
`c learnt binary clauses : 0`
`c learnt ternary clauses        : 0`
`c learnt constraints    : 0`
`c ignored constraints   : 0`
`c root simplifications  : 1`
`c removed literals (reason simplification)      : 0`
`c reason swapping (by a shorter reason) : 0`
`c Calls to reduceDB     : 0`
`c Number of update (reduction) of LBD   : 0`
`c Imported unit clauses : 0`
`c speed (assignments/second)    : 600.0`
`c non guided choices    : 2`
`s SATISFIABLE`
`v -1 -2 -3 0`
`c Total wall clock time (in seconds) : 0.01`
`PS C:\Users\KETI\IdeaProjects\sat4j\sat4j\org.sat4j.core\target>`

`s SATISFIABLE`이 이 논리 문제가 충족가능함을 나타낸다.
`v -1 -2 -3 0`이 논리 문제가 충족가능한 변수 할당을 나타낸다. FFF
SAT, 그러니까 CNF든 CSP든 Pseudo Boolean이든 어떤 논리 명제가 충족 가능한지 불가능한지 확인할 수 있다는건 알겠다.

그렇다면 문제는 어떤 정책조합이 있다고 했을 때 정책조합으로 인해 발생한 의미적인 모순=최종 정책 평가 결과=정책 충돌의 문제를 SAT 문제로 어떻게 레이어를 떨궈서 만들어낼 것인가? 이다.

그래. 삽질의 결과가 빛을 발할 시간이다. 읽어온 논문들을 찾아봤고 정책을 추가하기 전에 폴러시 체크를 안해볼 수가 없다라고 주장하시고 Dominance Check, Conflict Check, Coverage Check, Consistent priority assginement 등의 실증을 시도한 논문을 갖고 왔다.

http://www.research.ibm.com/people/k/kangwon/publications/policy05.pdf
D. Agrawal, J. Giles, K. W. Lee, and J. Lobo. Policy ratification. In Proceedings of the 6th IEEE International Workshop on Policies for Distributed Systems and Networks (POLICY), pages 223–232, 2005

자 연구를 하자 벌레원생들아



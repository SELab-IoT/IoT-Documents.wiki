# 1. config.xml 파일 작성 및 적용
![pdp config](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/pdp%20server/pdp_config.png?raw=true)
1. PDP 객체를 생성할 때, PDP 이름(name 속성)을 인자로 넣는 것으로 해당 PDP 설정을 선택할 수 있다.
2. PDP 설정에는 policyFinderModule 등의 각 모듈등을 설정할 수 있다.
+ policyFinderModule 속성에는 정책 파일 및 디렉토리를 지정할 수 있다.
+ combiningAlgFactory 속성에는 정책들의 결과를 조합하는 알고리즘을 지정할 수 있다.
# 2. 정책 및 XACML Request 작성 규칙
# 3. PDP 서버 구동 및 정책 평가 요청

# OOP
> Object-Oriented Programming - 객체 지향 프로그래밍

프로그램을 객체와 객체 간의 인터페이스 형태로 구성하기 위해 문제 영역에서 객체, 클래스 및 이들 간의 관계를 식별하여 설계 모델로 변환하는 방법론.

복잡한 메커니즘의 현실 세계를 사람이 이해하는 방식으로 시스템에 적용시키는 개념으로, 이를 위해 객체, 클래스, 메시지를 기본 모형으로 제시.

반복적인 유사 프로그램의 개발로 인한 오버헤드 발생의 절감을 위해 필요.

대부분 폭포수 모델을 근간으로 함.

재사용성과 유지보수성이 향상됨.

###절차
1. 객체 지향 분석
  * 객체 모델링
  * 동적 모델링
  * 기능 모델링
2. 객체 지향 설계
  * 시스템 설계
  * 객체 설계
3. 객체 지향 구현
  * 객체 지향 언어로 상속 지원

#AOP
> Aspect Oriented Programming - 관점 지향 프로그래밍

객체 지향 프로그래밍에 중복으로 존재하는 공통 관심사를 보완하여 핵심 관심사를 분리하여 모듈로 정의하는 방법

![OOP](https://www.egovframe.go.kr/wiki/lib/exe/detail.php?id=egovframework%3Arte2%3Afdl%3Aaop&media=egovframework:rte:fdl:aop_001.jpg)

![AOP](https://www.egovframe.go.kr/wiki/lib/exe/detail.php?id=egovframework%3Arte2%3Afdl%3Aaop&media=egovframework:rte:fdl:aop_002.jpg)

관점 : 구현하고자 하는 횡단 관심사의 기능

결합점 : 관점을 삽입하여 실행 가능한 어플리케이션의 특정 지점

포인트컷 : 결합점 집함

충고 : 관점의 실제 구현체로 결합점에 삽입되어 동작할 수 있는 코드.

엮기 : 관점을 대상 객체에 적용하여 새로운 프록시 객체를 생성하는 과정.

도입 : 새로운 메소드나 속성을 추가.

## 출처

![egovframe](https://www.egovframe.go.kr/wiki/doku.php?id=egovframework:rte2:fdl:aop)

![](http://mukang.blogspot.kr/2010/08/blog-post_6089.html)
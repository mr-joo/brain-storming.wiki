### 스프링이란
- 프레젠테이션 | 비즈니스 로직 | 데이터베이스

### Pom.xml
- 강의 자료에 있는 Web Library/Logger Library/Tag Library/Spring Framework 붙여넣기

### Maven 설치

### DI 실습
- src/main/java에 클래스 생성 > 변수 선언 후 getter(), setter()
- xml에 작성한 bean의 property/value를 set 메소드를 이용해 가져오기 때문에 setter 꼭 사용해야 함
- src/main/java에 테스트 클래스 생성 get

### AOP
- 로그를 찍거나 트랜젝션 관리 시, 한 번만 세팅해도 여러 메소드에서 쓸 수 있도록 도와줌

### MySQL 실습
- jdbc
- 스키마 추가 > 컬럼 작성
- 테이블 추가 > 데이터 입력

### AOP
- 관심사 = 처리(Advice)
  - Before
  - After
  - AfterReturn
  - Around = Before + After + 예외처리
  - AfterThrowing > 예외처리까지 한 번에 하고 싶을 때 사용

- Aspect
  - Ponint cut : 특정 메서드에 연결 *get(..)
  - Join Point : 실제 메서드에 연결된 위치
    - Person getName getAge...

- autowire
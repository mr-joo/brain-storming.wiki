### Spring Framework
- AOP를 핵심철학으로 관심사에 집중할 수 있게 도와줌

### AOP(Asperct Oriented Programming)
- 관심 지향적 프로그래밍
- 로그를 찍거나 트랜젝션 처리 등을 공통으로 처리할 수 있게 해줌
- 유연하게 더 좋은 코드를 작성할 수 있게 해줌

### DI(Dependency Injection)
- 객체의 의존성을 본인이 가지고 있는 것이 아니라 분리해서 변경에 유연하게 사용할 수 있도록 함

### AOP
- 관심사 = 처리(Advice)
- 횡단 관심사를 분리
- 관심사를 언제 쓸거냐에 따라 아래 항목들을 사용
  - Before
  - After
  - AfterReturn
  - Around = Before + After + 예외처리
  - AfterThrowing > 예외처리까지 한 번에 하고 싶을 때 사용

- Aspect
  - 관심을 처리할 객체
  - Ponint cut : 특정 메서드에 연결 *get(..)
  - Join Point : 실제 메서드에 연결된 위치
    - Person getName getAge...

- autowire
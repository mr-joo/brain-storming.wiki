### AOP(Aspect Oriented Programming)
- 관점 지향 프로그래밍
- 여러 모듈에 있는 횡단 관심사를 분리
  - Advice : 관심사를 분리한 모듈
  - Pointcut : JoinPoint를 가리킴
  - JoinPoint : Advice를 적용할 수 있는 지점
  - Proxy : Advice를 적용하는 방법을 알고 있고, 적용해주는 주체
  - weaving : Advice를 JoinPoint에 적용하는 일련의 방법
  - bean : Spring에게 관리를 맡길 모듈

### MVC(ModelViewController)
- 요청이 들어오면 DispatcherServlet이 요청을 처리할 컨트롤러를 매핑해주고<br>
매핑된 컨트롤러는 모델에서 데이터를 받아 DispatcherServlet에 전달해준다.<br>
DispatcherServlet은 전달받은 데이터를 보여 줄 view를 선택해서 클라이언트가 볼 수 있게 함
### @Autowired
- 스프링에서 클래스를 만들고 의존성 주입은 @Autowired를 통해 처리. autowired를 하기 위해서는 applicationContext.xml에 해당 클래스를 bean으로 등록하고, autowired할 클래스에 @component로 표시한다.

### Serializable
- 실습 코드에서 사용. Why? 플레이어를 모델로 화면에서 값으로 하나씩 받으면 필요없는데, 버튼을 누르면 항목이 한꺼번에 전달되기 때문에
웹서버에 따라 에러 발생 가능성 있어 serializable를 이용해 데이터를 직렬화해서 데이터를 정상으로 넘겨주기 위해 사용
- 직렬화? JVM 힙 영역에 존재하는 객체를 한 줄로 늘어선 바이트의 형태로 만드는 것
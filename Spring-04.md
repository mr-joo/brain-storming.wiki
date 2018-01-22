### MyBatis
- ORM(Object Relational Mapping)
- xml을 이용해 SQL과 OR 매핑을 수행
- SqlSession : SQL 실행이나 트랜잭션 처리를 함, 스레드세이프가 아니므로, 스레드마다 필요할 경우 만들고 없애야 함
- SqlSessionFactory : SqlSession을 생성. 스레드세이프로서 공유해서 사용

### Hibernate
- JPA와 함께 사용하는 ORM
- JPA : Java Persistence API. 관계형 데이터베이스에서 관리되는 레코드를 Java 객체로 맵핑하거나, 맵핑된 객체에 대해 조작한 내용을 DB에 반영하는 방법을 Java API 사양으로 정의해놓은 것. 사양만 정의해 놓을 뿐 실제 구현은 없음
- JPA의 구현은 O/R Mapper 프로바이더가 담당하는데 대표적인 프로바이더가 Hibernate
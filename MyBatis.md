### MyBatis
- 개발자가 지정한 SQL, 저장프로시저, 매핑을 지원하는 퍼시스턴트 프레임워크
- JDBC로 처리하는 코드와 파라미터 설정 및 결과 매핑을 대신 수행
- DB 레코드에 원시타입과 Map 인터페이스, 자바 POJO를 설정해서 매핑하기 위해 XML과 어노테이션을 사용할 수 있음
  - POJO(Plain Old Java Object) : 객체지향 원리에 따라 만들어진 자바 언어의 기본에 충실하게 비즈니스 로직을 구현하는 방식
- 설정 : 메이븐을 사용한다면 pom.xml에 mybatis dependency를 추가
- sqlSessionFactory : 모든 mybatis 애플리케이션은 이 인스턴스를 사용하며, SqlSessionFactoryBuilder를 사용해 만든다. sqlSessionFactory 인스턴스를 빌드할 때 설정을 위해 클래스패스 자원 사용하는 것을 추천하지만 mybatis는 Resources라는 유틸성 클래스를 가지고 있어 클래스패스와 다른 위치에서 자원 로드하는 것을 좀 더 쉽게 해준다.

String resource = "org/mybatis/example/mybatis-config.xml";<br>
InputStream inputStream = Resources.getResourceAsStream(resource);<br>
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);

- XML 설정 파일에서 핵심이 되는 설정은 트랜잭션을 제어하기 위한 TransactionManager와 데이터베이스 Connection 인스턴스를 가져오기 위한 DagtSource를 포함
- sqlSession
  - 데이터베이스에 대해 SQL 명령어를 실행하기 위해 필요한 모든 메소드를 가지고 있어 직접 SQL 구문을 실행할 수 있음

SqlSession session = sqlSessionFactory.openSession();<br>
try {<br>
Blog blog = session.selectOne("org.mybatis.example.BlogMapper.selectBlog", 101);<br>
} finally {<br>
  session.close();<br>
}

  - 더 좋은 방법 : SQL 구문의 파라미터와 리턴값을 설명하는 인터페이스를 사용해 문자열 처리 오류나 타입 캐스팅 오류 없이 안전하고 깔끔하게 실행 할 수 있음

SqlSession session = sqlSessionFactory.openSession();<br>
try {<br>
  BlogMapper mapper = session.getMapper(BlogMapper.class);<br>
  Blog blog = mapper.selectBlog(101);<br>
} finally {<br>
  session.close();<br>
}

  - 네임스페이스 : 인터페이스 바인딩을 가능하게 함. 선택사항이었으나 패키지 경로를 포함한 전체 이름을 가진 구문을 구분하기 위해 필수로 사용
- 스코프와 생명주기
  - SqlSessionFactoryBuilder : 생성 후 유지할 필요 없음
  - SqlSessionFactory : 애플리케이션을 실행하는 동안 존재해야 하므로 삭제하거나 재생성할 필요 없음(애플리케이션이 실행되는 동안 여러 차례 SqlSessionFactory를 다시 빌드하지 않는 것이 가장 좋은 형태)
  - SqlSession : 각각의 스레드는 자체적으로 SqlSession 인스턴스를 가져야 함(HTTP 요청을 받을때마다 만들고 응답을 리턴할 때마다 닫을 수 있음)
- Mapper 인스턴스 : 매핑된 구문을 바인딩 하기 위해 만들어야 할 인터페이스

### Framework
- 필수적인 코드, 알고리즘, 데이터베이스 같은 기능들이 어느 정도 구성되어 있는 구조를 제공한다.

### transaction
- 시스템에서 사용되는 쪼갤 수 없는 업무처리의 단위. 요청, 시스템 내의 처리, 응답하는 모든 처리를 포함한다.
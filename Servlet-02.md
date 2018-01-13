### 서블릿의 생명주기
- init()
  - 컨테이너는 서블릿 인스턴스를 생성한 다음 메소드를 호출(한 번만 호출되며, service() 메소드 호출 전에 실행되어야 함)
  - 클라이언트의 요청을 처리하기 전 서블릿을 초기화 할 기회를 줌
  - 초기화 할 코드가 있다면 init() 메소드를 재정의
- service()
  - 최초 클라이언트의 요청을 받았을 때, 컨테이너는 새로운 스레드를 생성하거나 스레드 풀로부터 하나를 가지고 와서 호출
  - 클라이언트의 HTTP 메소드를 참조하여 doGet() 또는 doPost() 또는 다른 메소드를 호출할지 판단
  - 재정의하는 일 거의 없음
- doGet()/doPost
  - service() 메소드가 클라이언트의 HTTP 메소드를 참조하여 호출
  - 여기에 코딩하면 됨
  - 항상 둘 중 하나는 반드시 재정의해야 함. 
- destroy()
  - 서블릿이 죽기 전에 가지고 있는 자원들을 정리할 기회를 줌, 한 번만 호출 됨

### ServletConfig
- 서블릿 당 ServletConfig 객체 하나
- 서블릿 배포 시 설정된 정보를 서블릿으로 넘겨주고 ServletContext에 접근하기 위해 사용
- 파라미터값은 DD에서 설정 가능

### ServletContext
- 웹 애플리케이션 당 하나의 ServletContext
- 웹 애플리케이션의 파라미터 정보를 읽어오기 위해 사용
- 서버 정보를 파악하기 위해 사용(컨테이너 이름 및 버전, 지원하는 API 등)

### 멱등
- 어떤 문제도 없이 동일한 작업을 한 번이고 두 번이고 계속해서 할 수 있는 것
- 멱등인 경우(Get, Head, Put) 클라이언트가 요청 > 서블릿은 생성된 HTML 페이지를 응답으로 보냄
- 멱등이 아닌 경우(Post) 클라이언트가 요청 > 서블릿은 DB에 업데이트하려고 Post 데이터를 사용 > 서블릿은 생성된 HTML 페이지를 응답으로 보냄

### HttpServletRequest
- doGet() 메소드는 HttpServletRequest와 HttpServletResponse를 인자로 함
- POST 요청에는 몸체가 있어 파라미터를 몸체에 기술, 길이 제한 없음
- GET 요청에는 몸체가 없음, GET 파라미터는 URL의 실제 주소 뒤에 연결
- HTTP 폼에 "method=POST"를 코딩하지 않으면 이 요청은 GET이고, 서블릿에 doGet()이 없다면 오류 발생

### HttpSevletResponse
- 클라이언트로 데이터를 보내기 위해 Response 객체를 사용함
- PrintWriter : 텍스트 데이터를 출력할 때 사용
- OutputStream : 무엇이든 써도 무방
- setHeader() : 이미 존재하는 값을 덮어 씀
- addHeader() : 값을 하나 더 추가
- Redirect : 요청에 응답하지 않고, 요청을 다른 URL로 방향을 바꿈(클라이언트에서 이루어짐)
  - sendRedirect(aString URL) 메소드를 호출
- Dispatch : 웹 애플리케이션에 있는 다른 컴포넌트에게 처리를 위임(서버에서 이루어짐)

### 속성과 리스너
- 컨테이너는 DD와 초기화 파라미터를 읽음
- 새로운 ServletConfig 인스턴스를 만듦(서블릿 당 하나씩)
- 컨테이너는 초기화 파라미터에 있는 값들을 이름/값의 쌍의 형식으로 읽어들임
- ServletConfig 객체에 이름/값으로 된 초기화 파라미터를 설정
- 컨테이너는 서블릿 클래스 인스턴스를 생성
- 컨테이너는 ServletConfig의 참조를 인자로 서블릿의 init() 메소드를 호출

- ServletConfig의 가장 큰 역할은 초기화 파라미터에 접근할 수 있는 능력이 있다는 것, 컨텍스트 정보(서블릿 설정 정보)를 쥐고 있는
ServletContext를 리턴하는 메소드를 제공

- 컨텍스트 초기화 파라미터는 특정 하나의 서블릿만 사용하는 것이 아니라 모든 웹 애플리케이션에서 이용할 수 있음
  - <web-app> 항목 내에 작성, getServletContext()
- 서블릿 초기화 파라미터는 <init-param> 항목을 포함하고 있는 서블릿만 이용할 수 있음
  - <servlet> 항목 내에 작성, getServletConfig() 

### ServletContextListener
- 컨텍스트가 초기화되는걸 알아차릴 수 있음
  - ServletContext로부터 컨텍스트 초기화 파라미터를 읽음
  - 데이터베이스를 연결하기 위해 초기화 파라미터 검색명을 사용
  - 데이터베이스 Connection 객체를 속성(Attribute)에 저장
- 컨테이너가 종료되는걸 알아차릴 수 있음
  - 데이터베이스 연결을 닫음
- ServletContext 이벤트를 리스닝하기 위해서는 ServletContextListener인터페이스를 구현해야 함, 그 다음 컴파일 된 파일을 WFB-INF/classes 디렉토리에 배포하고, 배포 서술자 web.xml에 <listener> 항목을 추가해 컨테이너에게 알려줌

- HttpSessionAttributeListener : 세션에 어떤 속성이라도 추가, 제거, 수정되는 이벤트가 발생하는지 알고 싶을 때 사용
- HttpSessionBindingListener : 속성 자신이 세션에 속성으로 추가되었는지 제거되었는지 알기 위해 사용

### 스레드-안전
- 컨텍스트 속성에 다양한 서블릿이 접근할 수 있고 하나의 서블릿이 멀티스레드로 실행되기 때문에 동일 애플리케이션에 있는 다른 서블릿이 다른 스레드로 실행되면서 속성을 바꿀 수 있다.
- 컨텍스트 속성을 보호하는 가장 전형적인 방법은 컨텍스트에 가방 먼저 접근한 객체가 컨텍스트에 락을 거는 것, 특정 시점에서 오직 하나의 스레드만이 컨텍스트 속성을 설정하거나 값을 읽는 것을 보장(단, 동일 컨텍스트 속성을 다루는 모든 코드들이 마찬가지로 ServletContext에 대하여 락을 걸어야 작동)

- Request속성 : 애플리케이션의 다른 컴포넌트가 Request 또는 Request의 일부를 넘겨받기 위해 사용
  - 서블릿이 모델의 메소드를 호출하면 나중에 뷰에서 쓸 데이터를 리턴
  - 서블릿은 styles란 이름으로 Request 속성에 리턴 결과를 매핑
  - 서블릿은 HttpRequest에게 JSP 뷰의 상대 경로로 RequestDispatcher를 넘겨달라고 요청
  - 서블릿은 RequestDispatcher의 forward() 메소드를 호출하고 JSP에 이 요청을 처리해달라고 함
- RequestDispatcher
  - Request와 Response 객체를 인자로하는 forward()와 include() 메소드만 가지고 있음
  - ServletRequest로부터 RequestDispatcher를 리턴 받는 경우
    - ServletRequest의 getRequestDispatcher() 메소드는 Request를 넘길 자원에 대한 경로를 인자로하는데 경로가 /로 시작하지 않으면 원래 Request 경로에 상대경로로 시작한다고 생각 
  - ServletContext로부터 RequestDispatcher를 리턴 받는 경우
    - 상대경로를 사용할 수 없음. 반드시 경로가 /로 시작해야 하며, 이럴 경우 컨테이너는 웹 애플리케이션의 루트에서 시작한다고 생각
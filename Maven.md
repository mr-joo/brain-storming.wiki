### <Maven이란>
- java 빌드 툴
- 빌드 : 프로젝트에서 원하는 결과물을 만들어내는 과정
  (빌드와 배포의 차이, 컴파일과 인터프리터의 차이 정리)

### <phase, plugin, goal>
- 실질적인 빌드 작업은 plugin의 goal이 함
- 각 각 phase에는 plugin의 goal이 연결되어 있음
- phase는 라이프사이클에서 빌드의 단계를 나타내며, 그 순서만을 정의하는 개념 (자체가 빌드를 수행하는 것이 아님)

### <저장소>
- 중앙 저장소 : 오픈소스 라이브러리, Maven 플러그인, [아키타입](http://whiteship.tistory.com/2022) 관리
- 원격 저장소 : 중앙 저장소에 없는 라이브러리를 한 곳에 모아두기 위한 별도 저장소
- 로컬 저장소 : maven 빌드 시 다운로드하는 라이브러리, 플러그인을 관리하는 개발자 PC의 저장소

### <pom.xml>
- project : 'modelVersion', 'groupId', 'artifactId', 'version', 'packaging' 정보 포함
- repositories : 프로젝트에서 사용할 의존성을 받아올 원격 메이븐 저장소 정보
- properties : '<키> </키>' 형태로 정의, pom.xml에서 중복되는 값을 변수처럼 사용할 때 유용
- dependencies : 의존성 정의
- build : 소스 디렉토리(자바 파일), 리소스 디렉토리(자바 파일을 제외한 모든 파일)<br>
테스트 소스 디렉토리(테스트에 필요한 자바 파일), 테스트 리소스 디렉토리(테스트에 필요한 파일 중 자바 파일 제외한 모든 파일)

### <scope>
- compile scope : pom.xml에 dependency를 추가할 때, 별다른 설정을 하지 않으면 기본으로 설정됨
- provided scope : 컴파일 or 런타임 때 모두 필요하지만 컴파일 때는 직접 의존성을 참조하고,
                   런타임 때는 다른 환경에서 제공
- runtime scope : 런타임 때만 필요한 라이브러리를 정의할 때 사용
- test scope : 테스트 할 때만 필요한 라이브러리를 정의할 때 사용

### <추이 의존성>
- A 프로젝트가 B 프로젝트를 참조하는 상태에서 B 프로젝트가 C 프로젝트를 참조하는 경우
 1. Dependency mediation(의존성 중재) : 버전이 다른 두 개의 라이브러리가 동시에 의존 관계에 있을 경우 Maven은 하나의 버전만을 선택
                                       규칙은 더 가까운 의존 관계에 있는 버전과 의존관계를 가짐(nearest definition)
 2. Dependency management : 직접 참조하지는 않으면서 하위 모듈이 특정 모듈을 참조할 경우 특정 모듈의 버전을 지정
 3. Dependency scope : 현재 Build 단계에 꼭 필요한 모듈만 참조할 수 있도록 참조 범위를 지정할 수 있다.
 4. Excluded dependencies : 임의의 모듈에서 참조하는 특정 하위 모듈을 명시적으로 제외
                            (본인은 exclution을 사용해 특정 하위 모듈을 제외했다는 걸 알지만
                             다른 사람이 pom.xml을 봤을 때 명시적으로 제외된건지 제외된 버전이 필요 없는건지 알 수 없음)
 5. Optional dependencies : 임의의 모듈에서 Optional로 참조된 모듈은 상위 모듈이 참조될 때 Optional 모듈은 참조되지 않음

### mvn clean
- target 디렉토리 밑에 있는 내용을 삭제(target 디렉토리 외에 다른 디렉토리를 지우고 싶으면 pom.xml에 직접 설정)

### mvn test
- test 소스 디렉토리에 있는 모든 테스트 클래스를 실행(한꺼번에 모든 테스트 실행 시 유용)

### mvn package
- war로 묶어서 톰캣 같은 서블릿 컨테이너에 배포할 수 있는 파일을 만듦

### mvn war:inplace
- 프로젝트 안에 풀어서 배포
Java 특징
객체지향 언어
컴파일러가 JVM이 알 수 있도록 바이트코드로 변환(컴파일)
JVM을 통해 OS에 상관없이 프로그램 실행 가능

primitive type
byte / short / int / long / float / double / boolean / char

반복문
for / while / do~while

조건문
if / else if / else / switch

생성자
클래스에 꼭 하나는 있어야 함, 따로 정의하지 않으면 자동으로 생성
클래스명과 같고 반환 없음

오버로딩
파라미터의 개수 또는 타입이 다르면 메소드 이름이 같아도 됨

오버라이딩
상속 받을 때 상속 받은 메소드를 수정하여 사용

상속
부모의 성질을 가져와 사용할 수 있음 extends 사용

인터페이스
관계 없는 객체들 사이에서 연결고리를 만들어 줌 implements 사용

컬렉션 프레임워크
-List
ArrayList
순서 있음, 중복 허용

-Set
순서 없음, 중복 없음
HashSet()

-Map
key, value - key는 중복될 수 없고 value는 중복 가능
HashMap()

예외처리
try~catch
try 영역에 예외 내용 
catch 영역에 예외발생 시 처리내용
finally

throw
throws

프로세스가 진행 중일 때 다른 요청이 들어오면 추가로 들어온 요청을 처리하기 위해 스레드가 발생 syncronized
이미 사용 중인 메모리에 접근하지 못하게 lock 사용, lock 사용할 경우 응답시간이 길어질 수 있기 때문에 사용 시 유의
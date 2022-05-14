### 프로토타입 빈의 특징 정리
- 스프링 컨테이너에 요청할 때 마다 새로 생성된다.
- 스프링 컨테이너는 프로토타입 빈의 생성과 의존관계 주입 그리고 초기화까지만 관여한다.
- 종료 메서드가 호출되지 않는다.
- 그래서 프로토타입 빈은 프로토타입 빈을 조회한 클라이언트가 관리해야 한다. 종료 메서드에 대한 호출도 클라이언트가 직접 해야한다.

<img width="619" alt="image" src="https://user-images.githubusercontent.com/32861341/168410157-c47b556a-a298-4f72-bc9d-7a9353d3a616.png">

### 싱글톤과 프로토 타입을 같이 사용시에 문제가 발생한다.
- 싱글턴이 프로토 타입을 멤버 변수로 사용 하고 있으면. 싱글턴 빈 생성시 의존관계 주입을 받을때 처음 초기화 되고 더이상 스프링 컨테이너가 관리 하지 않기 때문.

<img width="620" alt="image" src="https://user-images.githubusercontent.com/32861341/168411126-521addc5-b807-47a2-98f4-bd0e2ffa9acf.png">
<img width="652" alt="image" src="https://user-images.githubusercontent.com/32861341/168411142-36e8ca08-518d-45d2-b037-4ee6ee9bb7c3.png">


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

이러한 문제를 해결하려면 결국 스프링 컨테이너를 다시 불러와서 해당 프로토타입을 가져오는 방법이 있는데 너무 비효율적이다.

### 해결방법

1. 가장 간단한 방법은 싱글톤 빈이 프로토타입을 사용할 때 마다 스프링 컨테이너에 새로 요청하는 것이다.
하지만 해당 프로토타입을 위해서 스프링컨테이너를 요청마다 직접 주입받아서 찾는 방법은 비효율적이다. 이래서 DL이라는 기능만 사용할 수 있도록 스프링에서 지원을 한다.

2. 의존관계를 외부에서 주입(DI) 받는게 아니라 이렇게 직접 필요한 의존관계를 찾는 것을 Dependency Lookup (DL) 의존관계 조회(탐색) 이라한다.
이러한 스프링컨테이너에서 DL만 해주는 ObjectProvider라는 라이브러리를 스프링에서 제공해준다.

3. ObjectProvider는 빈 정의를 하지 않아도 Autowired만 있으면 스프링에서 자동으로 주입해준다.

```java

 @Scope("singleton")
    @RequiredArgsConstructor
    static class ClientBean {

        private final ObjectProvider<PrototypeBean> protoObjectProvider;

        public int logic() {

            PrototypeBean prototypeBean = protoObjectProvider.getObject();
            prototypeBean.addCount();
            return prototypeBean.getCount();
        }
    }

```
<img width="629" alt="image" src="https://user-images.githubusercontent.com/32861341/168411641-b134ae3a-4ab2-4c4a-ae8a-7081da63b616.png">


### 참고
자바에서 자바 표준의 Provider 라이브러리를 제공도 해준다. 대신 gradle dependency에 라이브러리를 추가해서 등록해줘야한다.

<img width="648" alt="image" src="https://user-images.githubusercontent.com/32861341/168411761-961143a3-cf95-408a-9467-cf3797bb5c04.png">


특징
- get() 메서드 하나로 기능이 매우 단순하다.
- 별도의 라이브러리가 필요하다.
- 자바 표준이므로 스프링이 아닌 다른 컨테이너에서도 사용할 수 있다.


### 정리
그러면 프로토타입 빈을 언제 사용할까? 매번 사용할 때 마다 의존관계 주입이 완료된 새로운 객체가 필요하면 사용하면 된다. 그런데 실무에서 웹 애플리케이션을 개발해보면, 싱글톤 빈으로 대부분의 문제를 해결할 수 있기 때문에 프로토타입 빈을 직접적으로 사용하는 일은 매우 드물다.
**ObjectProvider , JSR330 Provider 등은 프로토타입 뿐만 아니라 DL이 필요한 경우는 언제든지 사용할 수 있다.**

<img width="660" alt="image" src="https://user-images.githubusercontent.com/32861341/168411920-7cd3ab5e-bf20-43a4-b78c-4fc29dea911d.png">



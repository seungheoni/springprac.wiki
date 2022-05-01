순수한 패턴이라고 했을때. 요청이 들어올때마다 아래처럼 객체가 만들어질것임.

<img width="828" alt="image" src="https://user-images.githubusercontent.com/32861341/166132727-216cc246-23d1-4252-a395-f5f0293358b0.png">


코드로 봤을떄

```java

 @Test
    @DisplayName("스프링 없는 순수한 컨테이너")
    public void pureContainer() {

        AppConfig appConfig = new AppConfig();

        //호출 할때마다 객체를 생성
        MemberService memberService = appConfig.memberService();

        //호출 할때마다 객체를 생성
        MemberService memberService2 = appConfig.memberService();

        /*
            참조값 확인 . 메모리 주소가 다르다는 것을 알 수 있다.
         */
        System.out.println(memberService);
        System.out.println(memberService2);

        assertNotSame(memberService, memberService2);

        /*
            객체가 생성될때 메모리 공간에 새로 할당을 함
            그런데 요청을 할때마다 이렇게 객체가 만들어지고 소멸되고를 반복하면 엄청나게 부하가 심할것임.

            어떤 서비스는 5만 tps 초당 5만개의 객체가 만들어진다는것

            따라서 해결방안은 객체를 한개만 생성을 하고. 공유하도록 설계하면 된다. -> (싱글턴 패턴)
         */

    }

```

위와 같은 문제가 웹 어플리케이션은 존재하기 때문에 싱글턴 패턴을 사용함.

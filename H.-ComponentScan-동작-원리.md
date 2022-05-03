@ComponentScan은 말그대로 @Component가 붙은 클래스들을 자동으로 ApplicationContext에 등록해주는 역할을 한다.
@Configuration도 빈으로 등록해주는데 따라 들어가보면 @Component가 붙어있다. 

기본적으로 클래스 이름으로 앞글자 소문자를 따서 빈으로 등록한다.
다른 빈 이름을 지정하고 싶으면 @Component("test") 이런식으로 넣어줘도 된다.
<img width="657" alt="image" src="https://user-images.githubusercontent.com/32861341/166448193-7b2ed16a-b691-4a4b-b35a-2c45054b115a.png">


**2. @Autowired 의존관계 자동 주입**
자동으로 해당 역할(인터페이스)의 구현체를 찾아서 등록해준다. 기본전략은 해당 인터페이스의 타입이 같은 Bean의 구현체를 넣어준다.

<img width="651" alt="image" src="https://user-images.githubusercontent.com/32861341/166448239-1b027010-ba65-4702-93c7-60e6d86dad3b.png">

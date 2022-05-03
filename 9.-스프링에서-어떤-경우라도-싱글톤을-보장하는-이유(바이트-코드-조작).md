다음은 @Configuration 클래스이다
```java

package hello.core;

import hello.core.discount.DiscountPolicy;
import hello.core.discount.RateDiscountPolicy;
import hello.core.member.MemberRepository;
import hello.core.member.MemberService;
import hello.core.member.MemberServiceImpl;
import hello.core.member.MemoryMemberRepository;
import hello.core.order.OrderService;
import hello.core.order.OrderServiceImpl;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
  
@Configuration
public class AppConfig {

    @Bean
    public MemberService memberService() {
        //1번
        System.out.println("call AppConfig.memberService"); 
	return new MemberServiceImpl(memberRepository());
	}
    @Bean
    public OrderService orderService() {
        //1번
        System.out.println("call AppConfig.orderService"); 
        return new OrderServiceImpl(memberRepository(),discountPolicy());
    }
    @Bean
    public MemberRepository memberRepository() {
        //2번? 3번?
        System.out.println("call AppConfig.memberRepository"); 
        return new MemoryMemberRepository();
    }
    @Bean
    public DiscountPolicy discountPolicy() {
        return new RateDiscountPolicy();
    }
}

```

이럴경우 해당 Configuration이 ApplicationContext에 빈으로 등록될때 MemoryMemberRepository 객체는 여러번 새로 생성되어 싱글톤이 깨지게 될까?
결론은 아니다.


```java
bean = class hello.core.AppConfig$$EnhancerBySpringCGLIB$$bd479d70
```

바이트 코드 조작을 통해 해당 원리로 CgLib이라는 객체를 통해 AppConfig 클래스를 상속받아 싱글톤으로 등록 될 수 있도록 한다.

<img width="622" alt="image" src="https://user-images.githubusercontent.com/32861341/166442829-49216d89-a4a9-4fea-88d1-5e003712cd11.png">

**@Configuration을 사용하지 않고 @bean만을 사용했을때는 싱글톤을 보장하지 않는다**

<img width="689" alt="image" src="https://user-images.githubusercontent.com/32861341/166449033-c00307c7-7252-4856-9f93-c8dbc47a7182.png">

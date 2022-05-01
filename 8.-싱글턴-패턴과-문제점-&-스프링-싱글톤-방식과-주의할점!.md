# 싱글턴 패턴
- 클래스의 인스턴스가 딱 1개만 생성되는 것을 보장하는 디자인 패턴이다. 그래서 객체 인스턴스를 2개 이상 생성하지 못하도록 막아야 한다.
- 메모리 낭비가 심하다. 싱글톤 패턴
- private 생성자를 사용해서 외부에서 임의로 new 키워드를 사용하지 못하도록 막아야 한다.

싱글톤 구현 예제 코드

```java

public class SingleTon {

    private static final SingleTon singleTon = new SingleTon();

    public static SingleTon getInstance() {
        return singleTon;
    }

    private SingleTon() {}
}


```

<img width="743" alt="image" src="https://user-images.githubusercontent.com/32861341/166133736-b3704ab8-152e-42ea-8e4a-918075f58bf5.png">


스프링 싱글톤 방식(대부분의 스프링 컨테이너에서 사용하는 방식)

<img width="944" alt="image" src="https://user-images.githubusercontent.com/32861341/166134014-65e95c14-1314-40dd-b770-090be71ba41f.png">


### 이러한 스프링 싱글톤 방식의 주의할점!

<img width="864" alt="image" src="https://user-images.githubusercontent.com/32861341/166134057-33ff48e5-dfa0-4179-8d32-b195decfd2ca.png">


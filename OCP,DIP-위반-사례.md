OCP
확장에는 열려있지만 변경에는 닫혀 있어야한다.

DIP
추상화에 의존해야지 구현체에 의존해서는 안된다.
의존이란 어떤 클래스를 아는지.

```

//private DiscountPolicy discountPolicy = new FixDiscountPolicy();
    private DiscountPolicy discountPolicy = new RateDiscountPolicy();

```
![](https://www.notion.so/OCP-DIP-6ef64cd5ec29406abef1e30c0cdde5ca#3a11ed454e9542fbbf34aacae4b1f5de)
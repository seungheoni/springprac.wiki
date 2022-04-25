OCP
확장에는 열려있지만 변경에는 닫혀 있어야한다.

DIP
추상화에 의존해야지 구현체에 의존해서는 안된다.

```

//private DiscountPolicy discountPolicy = new FixDiscountPolicy();
    private DiscountPolicy discountPolicy = new RateDiscountPolicy();

```

https://planet-dew-621.notion.site/OCP-DIP-6ef64cd5ec29406abef1e30c0cdde5ca

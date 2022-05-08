@Autowired 를 사용하여 자동 주입을 사용 하면 스프링에서 해당 인터페이스에 대한 빈을 조회하는데 

만약 아래 처럼 빈 등록이 두개가 이루어졌을때 예외가 발생한다.

<img width="629" alt="image" src="https://user-images.githubusercontent.com/32861341/167286911-56b8f3a4-29fd-4946-acfe-b126a9597830.png">

<img width="630" alt="image" src="https://user-images.githubusercontent.com/32861341/167286921-9ed355b3-da8f-496b-b077-fb6e52946e8a.png">

<img width="626" alt="image" src="https://user-images.githubusercontent.com/32861341/167286934-75888978-f179-4b1e-a016-457be42205bc.png">


**DI 란 역할에 의존을 해야지, 구현에 의존하면 좋은 설계는 아니다 라는 뜻 (Solid)**
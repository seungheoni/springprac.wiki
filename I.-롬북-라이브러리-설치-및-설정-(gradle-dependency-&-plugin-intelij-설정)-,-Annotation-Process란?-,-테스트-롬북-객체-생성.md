자동으로 Getter,Setter를 어노테이션으로 표기만 해놓으면 자동으로 만들어주는 개발에 도움되는 라이브러리다.
또한 빈 생성자 주입을 할떄 생략을 도와주는 @RequiredArgsConstructor 가 있다.

<img width="766" alt="image" src="https://user-images.githubusercontent.com/32861341/167241518-48fdaea2-ce9d-4edc-a09f-46f5f104199f.png">
<img width="858" alt="image" src="https://user-images.githubusercontent.com/32861341/167241426-f6e21e1e-9b55-4efd-95e8-6ee8dcd765e5.png">


## 본격적으로 롬북 적용

- build gradle
```gradle


dependencies {

    //해당 내용 추가
    //lombok 라이브러리 추가 시작
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'

    testCompileOnly 'org.projectlombok:lombok'
    testAnnotationProcessor 'org.projectlombok:lombok'
    //lombok 라이브러리 추가 끝

}
```

- intelij -> Preferencces - plugins
- plugins가 있어야 intelij에서 자동완성이 됨.

<img width="264" alt="image" src="https://user-images.githubusercontent.com/32861341/167240625-87c67098-508c-4822-9119-6ed5a8519588.png">
<img width="1020" alt="image" src="https://user-images.githubusercontent.com/32861341/167241071-ba26324e-ddfe-48d6-bf7a-b2c42c4eba60.png">

- 설치 완료 후 재시작 
<img width="1019" alt="image" src="https://user-images.githubusercontent.com/32861341/167241144-53f21065-225e-4848-a383-3501deab61c0.png">



- AnnotaionProcess setting

<img width="1008" alt="image" src="https://user-images.githubusercontent.com/32861341/167240770-2fa97cb5-25a5-4882-b4e8-a4941ce3ef52.png">

Annotation Processor란?

<img width="775" alt="image" src="https://user-images.githubusercontent.com/32861341/167240830-7d8dc64b-acf9-4f0b-80f1-7463d6dad296.png">

Lombok 적용시

```java

package com.example.dto;

import lombok.Getter;
import lombok.Setter;
import lombok.ToString;

@Getter
@Setter
@ToString
public class HelloLombok {

    private String name;
    private int age;

    public static void main(String[] args) {
        HelloLombok helloLombok = new HelloLombok();

        helloLombok.setName("test");
        helloLombok.setAge(21);

        System.out.println("helloLombok name : " + helloLombok.getName());
        System.out.println("helloLombok age : " + helloLombok.getAge());
        System.out.println(helloLombok);
    }

}

```

- 위에 코드 실행 결과 콘솔창
<img width="825" alt="image" src="https://user-images.githubusercontent.com/32861341/167241709-d6d1c6f2-846b-40f7-8a24-4f95853c3f00.png">


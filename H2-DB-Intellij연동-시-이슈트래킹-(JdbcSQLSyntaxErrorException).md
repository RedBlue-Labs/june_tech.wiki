## H2 프로젝트 설정 (Embedded Mode)

우선 yml파일을 수정한다. 
```java
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    username: sa
    password:
    driverClassName: org.h2.Driver
  h2:
    console:
      enabled: true
  jpa:
    database-platform: org.hibernate.dialect.H2Dialect
```

Spring은 기본적으로 H2DB를 memory 기반으로 사용할 시 username은 sa이며 password는 없다. 
물론 yml파일로 수정 가능하니 원하는 설정으로 수정하면 된다. 

저기서 고민해봐야 할 부분이 url이다.
file기반으로 할껀지 서버기반으로 할껀지 메모리기반으로 동작하게 할껀지는 공식문서를 보면 자세하게 나와있다.(설정방법 : [공식문서](http://www.h2database.com/html/features.html#connection_modes))

우선 메모리 기반으로 선택한 이유는 이렇다.
1. 학습용이기 때문에 일단 어느 환경에서도 구애받지 않도록 하기위해서 메모리 기반으로 설정했다. 
2. 별도의 서버를 두기엔 배보다 배꼽이 더 크기때문.
3. file기반도 고려를 해보았지만 일단 메모리 기반으로 시작하고 나중에 필수 데이터들이 필요한 경우 등 추후 다시한번 고민해볼 수 있을 것 같다.


자 그러면 Intellij에 h2 DB를 연결해보자!
url에 설정한 경로를 등록하고 test Connection을 누르면 정상적으로 성공하는 것을 볼 수 있다.
그런데!!! 자세히 보면 에러가 발생한 것을 확인할 수 있다. (또한 Database가 생성되지 않은 것을 확인할 수 있다.)
<img width="611" alt="스크린샷 2022-07-01 오전 9 27 42" src="https://user-images.githubusercontent.com/39672033/176799482-ed1bcc3a-9182-4c1b-917d-ddc0bdc0e0f8.png">

해당 문제를 찾아보니 Intellij에 버그가 있는 것을 확인할 수 있었다.(https://github.com/JetBrains/jetbrains_guide/issues/215)
따라서 해결법은 OLD_INFORMATION_SCHEMA=TRUE 설정을 추가하는 것이다.

<img width="793" alt="스크린샷 2022-07-01 오전 9 25 47" src="https://user-images.githubusercontent.com/39672033/176799350-24ad0c9e-2040-4030-ad49-a8b597ace765.png">

흐음.. Intellij를 업데이트하면 될꺼같은 comment도 보았는데 우선 위 방법으로 해보고 추후 업데이트해서 할 시 해당 문서도 업데이트 하겠다! 👍 



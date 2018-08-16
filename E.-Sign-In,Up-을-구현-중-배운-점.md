## Index

1. Logout 은 어떤 http method 를 써야하는가?
2. Repository 의 save 동작
3. Javascript destructuring
4. ManyToMany 의 설정

## 1. Logout 은 어떤 http method 를 써야하는가?

https://stackoverflow.com/questions/5868786/what-method-should-i-use-for-a-login-authentication-request
https://stackoverflow.com/questions/3521290/logout-get-or-post

Logout 을 어떤 http method 로 해야하는가에 관하여 Stack overflow 에서 논의한 글이다.
여러가지 의견이 있었고 결론적으로는 `GET` method 의 사용은 피하자는 결론이 내려졌다. 이유는 다음과 같다.

1. 악의적인 스크립트에 취약하다.
    누군가 악의적인 스크립트를 넣었다고 가정하자. `<img src="{site_url}/logout">`. 다음과 같은 이미지 태그의 삽입만으로도 사용자의 로그인은 풀려버릴 수 있다. 현재 WannaGoHome 에서도 로그아웃을 Get 으로 바꾸고 해당 코드를 테스트해본 결과 로그아웃이 되어버림을 알 수 있었다.

2. 세션이 아닌 토큰을 사용하는 경우는 `GET` 을 사용하면 안 된다. 외부로 노출 되면 안되는 정보이기 때문에 `POST` 를 이용해 로그아웃을 해야한다. 물론 우리 서비스에서는 토큰을 사용하지않기 때문에 큰 문제가 발생하지 않는다.

## 2. Repository 의 save() method

오늘 코드리뷰 하면서 얘기한 Repository 의 save method 에 대한 검증을 해보았다.
검증해야 될 내용은 다음과 같다. 

`JPA 로 Long id 를 generated value 로 주었을 때, 인자로 들어간 object 와 반환 된 object 모두 id 를 가지고 있는가?`

인태형 말대로
```java
@AutoWired
UserRepository repository;

void function() {
    User user, returnedUser;
    // ....
    returnedUser = repository.save(user);
}
```

위의 경우처럼 실행 했을 때 user 와 returnedUser 모두 id 가 제대로 설정되어 나옴을 알 수 있었다.

## Javascript destructuring

https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment

신기한 문법이다.

```javascript
const user = {
    name: "junsulime",
    email: "tech_jsl@woowahan.com",
    commitCount: 1,
    repository: ["a", "b", "c"]
}

let {name, email, commitCount, repository} = user;
```

이런식으로 내부 내용을 가져올 수 있다. 다른 조 코드를 보니 이를 유용하게 사용하고 있어서 내 코드에도 다음과 같이 적용해 보았다.

아래의 코드는 `ErrorEntity` 에 대해 각각의 메세지를 내려주는 코드이다.

```javascript
showCaution(field, message) {
        const inputForm = this.inputForms[field];
        if (!inputForm.classList.contains("caution-on"))
            inputForm.classList.toggle("caution-on");
        inputForm.placeholder = message;
        inputForm.value = null;
    }

result.forEach(({errorType, message}) => {
            this.showCaution(errorType, message);
        });
```

## 4. ManyToMany 의 설정

jpa 에는 `@ManyToMany` 라는 어노테이션이 존재한다. 하지만 ManyToMany 에서 relation 에 추가적으로 들어가는 필드가 있다면 이를 사용해 ManyToMany 관계를 지을 수 없다.

그래서 다음과 같은 방법으로 이를 해결했다.

`A 1 --- N Relation(A,B) N --- 1 B`

```java
public class UserIncludedInBoard {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    @JoinColumn(name = "USER_ID")
    private User user;

    @ManyToOne
    @JoinColumn(name = "BOARD_ID")
    private Board board;

    @Enumerated(EnumType.ORDINAL)
    private UserPermission permission;
}
```
아직 프로젝트가 많이 진행 되지않아 불편함이 없을지는 잘 모르겠다.
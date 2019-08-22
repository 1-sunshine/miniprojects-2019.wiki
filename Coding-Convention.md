- Constructor Injection
    - @Autowired 명시적으로 작성
```Java
@Controller
public class IndexController {
    private final UserService userService;

    @Autowired
    public IndexContoller(final UserService userService) {
        this.userService = userService;
    }
}    
```

- return 이 있을 경우
    - return 만 있을 경우 메서드에 붙여서 사용
    - return 만 있지 않을 경우 한 칸의 공백을 주고 사용

```Java
@Controller
public class IndexController {
    ...

    // return 만 있을 경우
    @GetMapping
    public String index() {
        return "index";
    }

    // return 외의 로직이 있을 경우
    @PostMapping
    public String logout(final HttpSession httpSession) {
        httpSession.invalidate();

        return "index";
    }
}
```

- 클래스
    - annotation과 같은 것들이 없을 경우 붙여서 작성
    - annotation이 있을 경우 한 칸의 공백을 주고 작성

```Java
@Entity
public class ArticleFeature {
    // annotation이 없을 경우
    private static final String ....

    @Column
    ....
}


@Entity
public class Article extends BaseEntity {
    // annotation이 있을 경우
    @Embedded
    private ArticleFeature articleFeature
    ....
}
```

- throw new Exception(); 무조건 한 칸을 뛴다.

```Java
public void validCheck(final Long id) {
    if(this.id.equals(id)) {
        return;
    }
    
    throw new MismatchException();
}
``` 

- Controller -> Service 데이터 전송 시 Dto / VO 로 보낸다.
- 매개변수에 final을 명시적으로 작성한다.
- R(Read, GET) C(Create, POST) U(Update, PUT) D(Delete, DELETE) 순으로 메서드를 작성한다.
    - Controller / Service 메서드 순서를 통일한다.
    - public / 해당 메서드에 해당하는 private / protected 순으로 통일한다.
    - CRUD 보다 GET, POST, PUT, DELETE 로 맞추자는 의견이 많았다.

- Mock
    - InjectMock은 명시적으로 각 테스트 클래스에서 가지고 있는다.
    - 나머지 Mock annotation을 작성한 필드는 MockStorage에 저장하고 접근 제어자는 protected를 사용한다.

```Java
@ExtendWitn(SpringExtension.class)
class MockStroage {
    ...

    @Mock
    protected Comment comment;

    @Mock
    protected User user;

    ...
}

class CommentServiceTest extends MockStorage {
    private static final Long ID = 1L;

    @InjectMocks
    private CommentService injectCommentService;

    ...
```
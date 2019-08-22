## Mock
- final class는 Mocking을 할 수 없다.
- Service 가 Service 를 의존하고 Repository 를 의존할 때
    - 의존하는 Service만 가져오면 된다.
- mockito 메서드를 사용할 때는 매개변수로 any()를 사용하고 return은 mock()으로 받는다.
    - 주의) 실제 Service 메서드를 실행하는 로직을 작성할 경우에는 mock()을 매개변수에 넣어야한다.

```Java
@Service
public class LoginService {
    private final UserRepository userRepository;

    ...
}

@Service
public class CommentService {
    private final LoginService loginService;

    ...
}

@Test
public class CommentServiceTest {
    @InjectMock
    private CommentService commentService;

    @Mock
    private LoginService loginService

    @Test
    void test() {
        given(loginService.findById(1L)).willReturn(mock(User.class));
        given(commentRepository.save(any(Comment.class)).willReturn(mock(Comment.class));

        commentService.save(mock(CommentFeature.class), 1L, 1L);

        verify(commentRepository).save(any(Comment.class));
    }
}
```
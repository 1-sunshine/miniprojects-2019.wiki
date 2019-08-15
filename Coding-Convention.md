- Constructor Injection
    - @Autowired 명시적으로 작성
```
public class IndexController {
    private final UserService userService;

    @Autowired
    public IndexContoller(final UserService userService) {
        this.userService = userService;
    }
}    
```
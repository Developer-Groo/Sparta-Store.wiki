### 📑 Commit

**`feat`** : 새로운 기능 추가

**`fix`** : bug fix

**`docs`**  : 문서 수정

**`style`** : 세미콜론 같은 코드의 사소한 스타일 변화.

**`refactor`** : 변수명 수정같은 리팩터링

**`test`** : 테스트 코드 추가 & 수정

**`chore`** : 중요하지 않은 일

<br>

### 📑 Constructor

~~~ java
// ✅ Lombok 사용
@RequiredArgsConstructor
public class SomeClass {

    private final String name;

}
~~~

- 생성자는 **`@RequiredArgumentContructor`**  사용

<br>

### 📑 Entity

~~~ java
@Getter
@Entity
@NoArgsConstructor(access = AccessLevel.PROTECTED) // ✅ Lombok 사용
public class SomeEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

}
~~~

- 기본 생성자는 **`@NoArgumentContructor(access = AccessLevel.PROTECTED)`** 사용

<br>

~~~ java
public class SomeEntity {
    private String name;
    private int age;

    // 🔒 private 생성자
    private SomeEntity(String name, int age) {
        this.user = name;
        this.age = age;
    }

    // ✅ 정적 팩토리 메서드
    public static SomeEntity toEntity(String name, int age) {
        return new SomeEntity(name, age);
    }
}

// 사용 예시
SomeEntity entity = SomeEntity.toEntity(name, age);
~~~

- Custom 생성자 정적 팩토리 메서드 패턴 사용
- 이름은 **`toEntity`** 사용

<br>

### 📑 Dto

~~~ java
public record SomeDto(Long id, String name) {

    // ✅ DTO 를 생성하는 정적 메서드 (toDto)
    public static SomeDto toDto(SomeEntity entity) {
        return new SomeDto(entity.getId(), entity.getName());
    }
}
~~~

- Dto 는 record 사용
- Custom 생성자 정적 팩토리 메서드 패턴 사용
- 생성 메서드 이름 **`toDto()`**

<br>

### 📑 Controller

~~~ java
@GetMapping("/api")
public ResponseEntity<String> getMethod() {
    return ResponseEntity.status(HttpStatus.OK)
        .body("OK");
}
~~~

- **`ResponseEntity.ok()`** 대신 명시적으로 **`.status(HttpStatus.OK)`** 를 사용

<br>

### 📑 @Transactional

~~~ java

@Service
@RequiredArgsConstructor
@Transactional(readOnly = true) // ✅ 클래스 레벨에서는 기본적으로 읽기 전용 트랜잭션 적용
public class SomeService {

    private final SomeRepository someRepository;

    // ✅ 조회 메서드 (읽기 전용 트랜잭션 사용)
    public List<SomeEntity> getAllData() {
        return someRepository.findAll();
    }

    // ✅ 개별적으로 트랜잭션이 필요한 메서드 (쓰기 작업)
    @Transactional
    public SomeEntity createSomeEntity(RequestDto dto) {
        return someRepository.save(SomeEntity.toEntity(dto.name, dto.age));
    }
}
~~~

- Class Level **`@Transactional(readOnly = true)`** 사용
- Method Level **`@Transactional`** 사용

<br>

### 📑 New Line

~~~ java
// ☑️ 줄바꿈 X
public void someMethod(String name, int age) {
}

// ✅ 모든 파라미터 줄바꿈 (파라미터 3개 이상부터)
public void someMethod(
        String name,
	int age
) {
}
~~~

- 파라미터 3개 이상 부터 줄바꿈



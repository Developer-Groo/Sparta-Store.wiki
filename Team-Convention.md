### 📑 Commit Convention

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



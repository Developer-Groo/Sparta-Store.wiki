## 🧠 배경 및 문제 상황

ItemService 의 decreaseStock() 메서드에서 재고가 부족한 경우 CustomException 을 발생시켜 트랜잭션을 롤백하도록 구현했습니다.
이를 테스트하기 위해 아래와 같은 테스트 코드를 작성했습니다.

~~~ java
@Test
@Transactional
@DisplayName("재고 감소 실패 - 트랜잭션 롤백")
void shouldRollbackTransaction_When_StockIsInsufficient() {
        // given
        List<OrderItem> orderItems = List.of(
                new OrderItem(1L, null, item1, 1000, 3),
                new OrderItem(2L, null, item2, 1000, 2),
                new OrderItem(3L, null, item3, 1000, 20)
        );

        // when
        assertThatThrownBy(() -> itemService.decreaseStock(orderItems))
                .isInstanceOf(CustomException.class)
                .extracting("errorCode")
                .isEqualTo(ItemErrorCode.OUT_OF_STOCK);

        // then
        assertThat(itemRepository.findById(item1.getId()).get().getStockQuantity()).isEqualTo(110);
        assertThat(itemRepository.findById(item2.getId()).get().getStockQuantity()).isEqualTo(10);
        assertThat(itemRepository.findById(item3.getId()).get().getStockQuantity()).isEqualTo(10);
}
~~~

하지만 테스트 실행 결과 재고가 롤백되어야 함에도 불구하고 **차감된 값(107)** 이 조회되면서 테스트가 실패했습니다.    
예외도 정상적으로 발생했고 로그에서도 롤백이 수행된 것으로 보였지만 테스트에서는 여전히 차감된 상태의 데이터를 조회하는 문제가 있었습니다.

<br>

## 🔍 문제 분석 및 고민한 방향

### ✅ 주요 의문점
- 왜 예외가 발생했음에도 .getStockQuantity() 값이 110 이 아닌 107 로 조회될까?
- 롤백이 정상적으로 동작하지 않은 걸까?

### ✅ 로그 분석 결과

~~~ text
[    Test worker] o.s.orm.jpa.JpaTransactionManager        : Participating transaction failed - marking existing transaction as rollback-only
[    Test worker] o.s.orm.jpa.JpaTransactionManager        : Setting JPA transaction on EntityManager [SessionImpl(413647350<open>)] rollback-only
[    Test worker] cResourceLocalTransactionCoordinatorImpl : JDBC transaction marked for rollback-only (exception provided for stack trace)
~~~

- 내부 트랜잭션에서 발생한 예외로 인해 롤백은 실제 수행된 게 아니라 rollback-only 로 마킹된 상태
- 테스트 메서드 자체에 @Transactional 이 붙어 있어 최상위 트랜잭션이 여전히 유효
- 이로 인해 영속성 컨텍스트는 여전히 변경된 엔티티 상태를 유지
- 테스트에서 조회한 값은 DB 에서 읽은 값이 아닌 1차 캐시에 있는 변경된 값이므로 예상과 다름

<br>

## ⚙️ 선택한 해결 방식

### ❌ EntityManager.flush() + clear()

~~~ java
em.flush();
em.clear();
~~~

- 1차 캐시를 비우면 해결될 것이라고 생각했지만 이미 rollback-only 인 트랜잭션 컨텍스트에서는 flush 도 제한적
- rollback-only 상태에서 flush 가 실행되지 않거나 이후 rollback 이 테스트 메서드 종료 시점에 수행되므로 무의미함

### ✅ 테스트 메서드에서 @Transactional 제거

~~~ java
@Test
@DisplayName("재고 감소 실패 - 트랜잭션 롤백")
void shouldRollbackTransaction_When_StockIsInsufficient() {
    ...
}
~~~

- 테스트 메서드를 트랜잭션 밖에서 실행하면 내부 트랜잭션에서 예외 발생 시 즉시 rollback 됨
- 테스트 메서드에서는 DB 에서 최신 상태를 바로 조회할 수 있어 정확도가 확보됨

<br>

## ✅ 적용 결과 및 개선 효과

- .getStockQuantity() 가 정상적으로 롤백된 110 으로 조회됨
- 테스트 통과
- 트랜잭션 흐름과 1차 캐시의 동작 원리에 대한 이해도 향상

<br>
## 🧠 배경 및 문제 상황

상품 재고가 품절 되었다가 재입고될 때 해당 상품을 찜한 사용자에게 이메일 알림을 발송하는 기능을 구현해야 했습니다.    
이 기능은 재고 수량이 갱신되는 시점을 트리거로 작동하며 다음과 같은 요구 조건이 있었습니다.
- 상품 재입고 시 실시간 또는 빠른 알림 발송
- 서비스 간 복잡한 연동이 필요하지 않음

이 알림 시스템을 어떤 방식으로 설계할지 고민하면서 이벤트 리스너, RabbitMQ, Kafka 세 가지 방식을 비교하게 되었습니다.

<br>

## 🔍 문제 분석 및 고민한 방향

| **방식** | **장점** | **단점** |
|---------|---------|---------|
| 이벤트 리스너 | - 간단한 내부 이벤트 흐름 <br> - 구현/테스트 용이 | - 동기/비동기 고민 필요 |
| RabbitMQ | - 메세지 기반의 비동기 처리 <br> - 재시도 가능 | - 브로커 설치 및 운영 필요 <br> - 설정 복잡함|
| Kafka | - 대용량 처리 <br> - 로그 기반 처리 가능 | - 러닝 커브 큼 <br> - 오버엔지니어링 가능성 |

<br>

## ⚙️ 선택한 기술 및 구현 방식

### ✅ 이벤트 리스너 방식 선택

재입고 알림 기능은 단순한 내부 서비스 이벤트 처리에 가깝고 별도의 대용량 메시징 처리나 시스템 간 분산 처리가 필요하지 않았습니다.    
따라서 Spring 의 내장 기능인 **@EventListener 와 ApplicationEventPublisher** 를 활용한 이벤트 기반 처리 방식을 선택했습니다.

~~~ java
// 이벤트 클래스
public record ItemRestockedEvent(
        Long itemId,
        String name,
        List<String> userEmails
) {
     ...
}

// 이벤트 발행
publisher.publishEvent(ItemRestockedEvent.toEvent(item, usersEmail));

// 이벤트 리스너
@Async
@EventListener
public void handleItemRestocked(ItemRestockedEvent event) {
    for (String email : event.userEmails()) {
        emailService.sendEmail(
               email,
               "재입고 알림",
               "안녕하세요, 고객님이 찜한 상품: " + "[" + event.itemId() + "] : "
                        + event.name() + " 상품이 재입고 되었습니다."
        );
    }
}
~~~

- 내부 도메인 이벤트를 통해 재입고 시점에 알림 로직을 분리
- 메인 로직과 알림 기능을 느슨하게 결합
- 단위 테스트와 유지보수 용이

<br>

## ✅ RabbitMQ, Kafka 적용이 적합하지 않았던 이유

### ❌ RabbitMQ
- 알림 기능 하나만을 위해 브로커를 도입하는 것은 운영 오버헤드 발생함
- 트래픽이 크지 않아 큐잉 시스템이 반드시 필요한 상황이 아님

### ❌ Kafka
- Kafka는 대규모 분산 시스템에 적합함 하지만 이 기능처럼 간단한 이벤트 처리에 사용하면 오히려 러닝 커브가 크고 오버엔지니어링 소지가 큼
- 로그 기반의 이벤트 저장이나 재처리 기능은 현재 요구사항과 맞지 않음

<br>

## ✅ 적용 결과 및 개선 효과

- 서비스 로직과 알림 기능을 명확히 분리하여 **관심사의 분리** 달성
- 로직 변경 없이 알림 대상 조건이나 방식을 확장 가능
- 테스트 시에도 ItemRestockedEvent 만 발행하면 동작 검증이 가능함 이로 인해 유지보수 용이성 향상

<br>


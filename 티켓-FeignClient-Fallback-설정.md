# As-Is
- 단순히 try-catch를 사용해 예외를 처리해 FeignClient 서버가 동작하지 않을 때, 무한 재시도
- 호출 순서는 다음과 같음
  1. seat-service 측에서 kafka produce
  2. ticket-service의 SeatEventConsumer.consume() 메서드에서 consume을 진행
  3. consume() 메서드 안에서 handleSeatEvent() 메서드 호출 ⇒ `@Transactional`로 묶여 있음.
  4. createPaymentForTickets() 메서드를 호출 ⇒ 마찬가지로 ⇒ `@Transactional`로 묶여 있음.
  5. 이 과정에서 createPaymentForTickets() 안의 FeignClient에 오류가 발생하면, Transactional 이 전파되어 Kafka consume을 무한으로 진행

![Image](https://github.com/user-attachments/assets/30c6e460-0e05-42fe-bf8f-afd552436297)

# To-Be
- Resilience4J의 Retry를 적용하고, fallback 메서드를 통해 장애를 처리
- `@Transactional(propagation = Propagation.REQUIRES_NEW)` 를 사용
- 오류가 발생한 Ticket에 대해 DLQ에 저장
```java
@Override
@Transactional(propagation = Propagation.REQUIRES_NEW)
@Retry(name = "paymentRetry", fallbackMethod = "fallbackCreatePayment")
public void createPaymentForTickets(List<Ticket> tickets, List<SeatInfo> seats) {
	Long userId = tickets.get(0).getUserId();
	PaymentCreationRequestDto requestDto = createRequestDto(tickets, seats);

	PaymentCreationResponseDto responseDto = paymentClient.createPayment(requestDto);

	Map<String, Object> paymentInfo = buildPaymentInfo(responseDto, tickets);
	ticketPaymentRepository.savePaymentInfo(userId, paymentInfo);
}

public void fallbackCreatePayment(List<Ticket> tickets, List<SeatInfo> seats, Throwable t) {
	log.error("결제 서비스 호출 실패 - fallback 수행");
	ticketPaymentRepository.saveFailedPayment(tickets);
}
```

# 개선점
- `@Transactional(propagation = Propagation.REQUIRES_NEW)`를 사용함으로써 트랜잭션 전파 범위를 분리하여, 특정 작업(createPaymentForTickets)이 실패하더라도 Kafka consume 트랜잭션에는 영향을 주지 않음
- 즉, 실패한 작업만 롤백되고 Kafka 오프셋은 커밋되어 무한 재시도 방지.
- Resilience4J의 `@Retry`를 사용해 일정 횟수만 재시도하고, 실패 시 나중에 처리하기 위해 Redis에 따로 저장

# 적용 이유 및 단점
- 적용 이유
    - Kafka와 같은 비동기 메시징 환경에서 무한 재시도를 방지하고, 오프셋을 커밋할 수 있는 안정적 구조 제공
- 단점
    - `REQUIRES_NEW` 트랜잭션은 성능 측면에서 불리할 수 있고, 트랜잭션 격리로 인해 디버깅이 복잡해질 수 있음
    - Kafka 메시지를 일단 consume하고 오프셋을 커밋한 이후의 후처리가 실패하면 데이터 정합성에 신경 써야 함
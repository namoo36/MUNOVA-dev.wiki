
## 1. 목표
- WebSocket 기반 STOMP(Tomcat) 방식과 RSocket(Netty) 기반 메시지 전달 방식의 처리 성능 및 안정성을 비교·검증하고 실제 서비스 환경에서 채팅 인프라의 구조를 결정하기 위한 근거를 확보고자 합니다.
- 실제 서비스 환경을 가정해, 최대 3,000명의 동시 사용자가 참여하는 **1:1 채팅방 생성 → 메시지 전송 → DB 저장 → 메시지 정상 전달**까지의 전체 흐름이 안정적으로 유지되는지 확인해 운영 가능 범위를 정의하는 것을 목표로 합니다.

> 본 테스트에서 동시 접속자 수 산정 기준은 [⚙️ 테스트 환경 및 성능 목표](https://github.com/namoo36/MUNOVA-dev/wiki/%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%84%B1%EB%8A%A5-%EB%AA%A9%ED%91%9C-%EB%B0%8F-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD) 문서의 기준을 따릅니다.
<br> 

## 2. 부하 테스트 시나리오 및 지표
### 테스트 시나리오
- 각 WebSocket 세션은 연결 완료 후 **초당 1회 메시지를 전송**하도록 구성
- 사용자 ramp-up(30s) → 유지(60s동안 메시지 초당 1회 전송) → ramp-down(30s)
- 1:1 채팅방 생성 → 메시지 1초 1회 전송 → 응답 수신
- VUs: 1,000 → 1,500 → 2,000 → 3,000

### 목적

대규모 WebSocket 동시 연결 환경에서 STOMP + Servlet(Tomcat) 구조와 RSocket + Netty 기반 구조의 성능 특성을 정량적으로 검증하는 것을 목적으로 하며, 이를 위해 다음 항목들을 비교합니다.
- 연결 안정성: 고부하 상황에서 세션이 얼마나 안정적으로 유지되는지
- 메시지 처리 지연(Latency): 메시지 송신 → 서버 처리 → 수신까지 구간별 지연
- 처리량(Throughput): 단위 시간당 처리 가능한 메시지 양
- 오류 / 손실률: timeout, 메시지 유실, 서버 오류 발생 비율


### 측정 지표
#### STOMP + Servlet 지표

단계 | 지표 | 의미
-- | -- | --
채팅방 생성 | `HTTP_req_failed` | 1:1 채팅방 생성 요청 시 병목 발생
메시지 전송 | `msg_send_latency` | 클라이언트 → 서버 메시지 전송 지연 시간
DB 처리 | `db_commit_time` | 메시지 insert 완료까지 시간
전달 완료 | `delivery_latency` | 서버 처리 → 상대방 수신까지 시간
총 처리 | `e2e_latency` | Send → DB 저장 → 수신 완료까지 전체 시간
성공률 | `succeeded` | End-to-End 성공 비율
안정성 | `session_duration` | 세션 유지 지속 시간
오류 | `failed` | timeout · dropped · server error 비율

#### RSocket + WebFlux + Netty 지표

단계 | 지표 | 의미
-- | -- | --
End-to-End 시작 | `E2E_startup` | 테스트 시작 후 End-to-End 첫 메시지 완료까지 시간
End-to-End 처리 | `E2E_count` | End-to-End 성공 건수 / 총 요청 건수
채팅방 생성 | `CHAT_CREATE` | 채팅방 생성 API 지연 시간
연결 | `CONNECT` | RSocket 연결 지연 시간
참여 | `JOIN` | 채팅방 참여 지연 시간
메시지 처리 | `msg_latency` | 메시지 전송 → 수신까지 평균 지연 시간
메시지 성공률 | `msg_sent/received` | 발행된 메시지 수 / 실제 수신된 메시지 수


<br>

## 3. 단계별 병목 및 접근
STOMP + Servlet 기반 구조에서 WebSocket 연결 후, 1:1 채팅방 생성 및 메시지 전송이 동시에 발생하는 환경을 대상으로 수행되었습니다. 테스트 결과, 사용자 수가 증가함에 따라 HTTP 요청 실패율과 메시지 처리 지연이 급격하게 증가했으며, 해당 현상이 어떤 지점에서 발생했는지를 시스템 레이어 별로 분석하였습니다.

<br>

## 3-1. STOMP + Servlet 구조 한계
### 1) WebSocket & Application Layer
- VUs 증가에 따라 `HTTP_req_failed` 비율이 급격히 상승
- 특히 채팅방 생성 및 메시지 저장 API 처리 실패 비율이 집중적으로 증가
- 모니터링 결과 CPU 사용률 급증, Thread가 `DB Connection` 대기로 `Blocking` → Thread Pool Max 도달
- WebSocket 세션 수는 정상적으로 유지됨(File Descriptor, Heap Memory 모두 안정적이며 Peak 미도달) <br>
  
> 📌 *병목은 WebSocket 연결 자체가 아닌, 연결 이후 처리되는 HTTP API 처리 + DB 처리 + Blocking 구조에서 발생했다고 판단*

<img width="600" alt="image" src="https://github.com/user-attachments/assets/059342c8-cb9a-43ef-bd31-fe1799fd4444" />

<br> 

### 2) 채팅방 생성 단독 수행 결과 
- 채팅방 생성만 단독 수행했을 때 Latency도 크지 않고 실패율도 0%로 유지되었음
- 아래 표는 채팅방 단독 생성 결과

VUs | HTTP_req_failed | APILatency (avg)
-- | -- | --
1,000 | 0 | 18.55ms
1,500 | 0 | 29.43ms
2,000 | 0 | 385.24ms

> 📌 *채팅방 생성 API 자체는 고부하를 견딜 수 있었지만, 
> 채팅방 생성부터 메시지 전송 및 지속적인 DB Write 부하가 동시에 발생하면서 병목이 발생했다고 판단*

<br>

### 3) DB Layer
- __커넥션 비효율__
  - MySQL 내부 메모리 사용은 안정적이며 OOM 위험 없음 → 메모리 병목 아님
  - `INSERT` + `COMMIT` 동일 패턴으로 증가 <br>
    → 대부분의 요청이 `WRITE` 중심 트랜잭션 <br>
    → 서비스 동작 구조와 유사 (채팅방 생성 시 다수 `INSERT` 수행 / 메시지 전송 시 `INSERT`+ `UPDATE` 수행)
  - `Com_select` 증가 → 채팅방 존재 여부 확인 / 참여자 및 방 정보 조회 등으로 `SELECT` 트래픽 증가
  - `Com_set_option` 증가 → 커넥션 생성·종료 반복 또는 Connection Pool 재사용 비효율 발생 <br>
> 📌 *메모리 여유는 있지만, 커넥션 관리 및 Write 중심 트래픽 증가로 DB 부담이 증가했음을 확인*

  <img width="600" alt="image (1)" src="https://github.com/user-attachments/assets/61a782ae-a6e3-46e6-b3ae-061550942185" />
<br><br>

- __Lock 경쟁 발생__
  - `write`, `update`, `read_key` 증가 → 읽기 / 쓰기 혼합 부하
  - `external_lock` 급증 → 동시 요청을 처리하지 못해 내부적으로 대기열 형성 <br>
> 📌 *`SELECT` / `INSERT` / `UPDATE` 동시 폭주를 처리 못해서 InnoDB Lock 경쟁 발생, 처리 지연 발생*
<br>

- __Transaction 처리 오버헤드 증가__
  - `prepare` / `commit` 증가 → 동시에 처리해야 할 트랜잭션 수 증가
> 📌 *Lock 경합 + Transaction Context Switching 누적으로 처리 지연 확대*

  <img width="600" alt="image (2)" src="https://github.com/user-attachments/assets/2bf620e2-085c-4c6e-8819-22ebfdfad8b7" />

<br><br>

### 4) Protocol Layer
- Wireshark 기반 패킷 분석 결과, STOMP의 프레임 구조로 인한 오버헤드가 존재함을 확인
- STOMP는 Text 기반 Frame 구조(`COMMAND + Header + Payload + Control Frame`)를 사용, 실제 Payload 대비 Header 비중이 높음
- 단순 "hello" 전송 시 
  - 송신 패킷 크기: 약 244 bytes
  - 수신 패킷 크기: 약 400 bytes
> 📌 *STOMP는 구조적으로 비교적 무거운 프로토콜이며, 대량 메시지 환경에서는 불필요한 오버헤드 누적으로 서버와 네트워크 부담을 늘리는 요소로 작용한다고 판단*

<img width="600" alt="image (3)" src="https://github.com/user-attachments/assets/fb691fb4-07bc-412e-9d34-4c4bb4a20e1d" />


<br><br>

### 5) STOMP + Servlet 구조 한계 정리
모니터링 결과 및 문제점 분석 결과 성능 저하의 원인은 Servlet 기반 동기 처리 모델과 DB Write 중심 트래픽이 결합된 구조적 한계에서 비롯된 것으로 판단했습니다. 특히,

- Servlet 기반 Thread-per-Request 모델 특성상 STOMP 메시지 처리 과정에서 DB I/O, 트랜잭션 처리, 커넥션 확보 대기 등으로 인해 Worker Thread가 Blocking 상태에 오래 머무르면서 Thread Pool 고갈
- 시스템 자원은 여유가 있음에도 불구하고 Thread 리소스 고갈과 DB 처리 지연이 전체 처리 병목으로 확산

이 경우 단순히 서버 스펙을 증설하거나 Thread Pool/DB 커넥션 풀을 확장하는 방식으로 일시적으로 처리 가능한 동시 요청 수는 늘릴 수 있지만 근본적인 해결책은 아니라고 판단했습니다. Thread 기반 Blocking 구조가 변하지 않는다면
- Context Switching 비용 증가
- CPU 스케줄링 부담
- DB 동시 Write 경쟁 심화 

와 같은 문제로 인해 성능 저하와 불안정성을 더 빠르게 유발할 수 있는 구조라고 판단했습니다.

따라서 Thread-per-Request + Blocking I/O라는 처리 모델 자체를 전환하는 것이 근본적인 해결책이라 판단해 WebFlux + Netty 기반의 Non-Blocking Reactive 구조와 RSocket 기반 메시징 프로토콜을 도입하여 구조 전환을 진행하게 되었습니다.

<br>

## 3-2. RSocket + Netty + WebFlux 기반 접근

### 모델 전환: Servlet → WebFlux
- HTTP 처리 모델을  `Blocking Servlet` → `Non-Blocking Reactive Model`로 전환
- Spring WebFlux + Netty 기반 이벤트 루프 모델을 적용, Thread 점유 방식에서 이벤트 기반 처리로 전환


<details> <summary> <em>기존 코드</em> </summary>

```java
@Transactional
public OneToOneChatResponseDto createOneToOneChatRoom(...) {
    Member buyer = memberRepository.findById(buyerId) ...
    Product product = productRepository.findById(productId) ...
    ...
    return OneToOneChatResponseDto.of(...);
}
```

</details>

<details> <summary> <em>변경 후 (Non-Blocking, WebFlux 기반)</em> </summary>

- `Mono`, `Flux` 기반으로 Non-Blocking Reactive 모델로 전환
-  요청 처리 시 Thread 점유 없이 비동기로 응답
- `zipWith`, `flatMap`, `switchIfEmpty`로 비동기 데이터 조합 방식으로 비즈니스 로직을 재구성

```java
public Mono<OneToOneChatResponseDto> createOneToOneChatRoom(Long productId, Long memberId) {
    return getMember(memberId)
        .zipWith(productRepository.findById(productId))
        .flatMap(tuple -> {
            ...
            return chatMemberRepository.findExistingChatRoom(...)
                .switchIfEmpty(createOneToOneChatRoom(...));
        });
}
```

</details>
<br>

### 메시징 프로토콜 전환: STOMP → RSocket
- `Pub/Sub` 중심 모델에서, `Request/Response` · `Fire&Forget` · `Streaming` 을 모두 지원하는 메시징 모델로 전환
- `STOMP`의 단순 채널 구독 구조 대신, `Reactive Stream` + `backpressure` 기반 안정적 메시지 구조 구축
- 서버는 `ChatId` 단위로 메시지 스트림 관리, 각 클라이언트와 1:1로 바인딩된 Personal Stream 생성해 안정적인 메시지 전달

<details> <summary> <em>기존 (STOMP 구조)</em> </summary>

- 채팅방 = 단순 Topic
- 해당 Topic 을 구독 중인 클라이언트만 메시지를 수신
- 개별 사용자 스트림 제어 불가

```java
@MessageMapping("/chat.sendMessage/{chatId}")
    public ChatMessageResponseDto sendMessage(
            @DestinationVariable Long chatId,
            @Payload ChatMessageRequestDto chatMessageRequestDto) {

        ChatMessageResponseDto chatMessage =
                chatMessageService.createChatMessage(chatMessageRequestDto, chatId);

        // 특정 Topic 로 Broadcast
        simpMessagingTemplate.convertAndSend("/msub/topic/" + chatId, chatMessage);

        return chatMessage;
    }
```

</details>

<details> <summary> <em>변경 후 (RSocket Streaming 기반 구조)</em> </summary>

- 클라이언트가 `chat.stream.{chatId}`로 Streaming 요청을 보내고, 서버는 `chatId + requester(세션)` 단위로 개인 `Sink`를 생성해 개인화된 `Flux` Stream 반환

```arduino
Client → stream 요청(chatId)
   → Server(SessionManager)
      → ChatId 기반 Sink 생성
      → Requester 단위 개인 Sink 생성
      → 사용자 전용 Flux 스트림 반환
```

```java
public Flux<ChatMessage> stream(Long chatId, Long memberId, RSocketRequester requester) {
    Sinks.Many<ChatMessage> sink = sessionManager.getOrCreateSink(chatId, requester);
    ...
    sink.tryEmitNext(joinEvent);
    return sink.asFlux(); 
}

...

public Sinks.Many<ChatMessage> getOrCreateSink(Long chatId, RSocketRequester requester) {

        // chatId 기준으로 Sink 그룹 확보
        Map<RSocketRequester, Sinks.Many<ChatMessage>> sinkMap =
                roomSinks1.computeIfAbsent(chatId, k -> new ConcurrentHashMap<>());

        // requester(세션) 기준으로 개인 Sink 생성
        return sinkMap.computeIfAbsent(requester, r -> {
            return Sinks.many().unicast().onBackpressureBuffer();
        });
    }
```

</details>
<br>

### 세션 및 메시징 구조 재설계
- `STOMP` 기반 구조에서는 `Topic` 단위 Broadcast 만 가능하고, 사용자별 연결/세션 관리가 사실상 불가능
- `RSocket` 환경에서 `RSocketRequester` 를 통해 사용자 별 세션 추적, 채팅방 단위 연결 관리, 개인 `Sink` 단위 메시지 제어가 가능하도록 재설계
- __구현 목표__
  - 사용자 단위 / 채팅방 단위 / 세션 단위 구분 관리
  - 연결 종료나 채팅방 이탈 시 리소스(세션 · Sink) 자동 정리
  - 각 사용자에게 독립된 메시지 Stream 제공
- 세션 관리 구조는 다음과 같다.

| 구조 | 설명 |
|------|------|
| `RSocketRequester → userId` | 소켓 연결 주체 추적 |
| `userId → Sessions` | 한 사용자 다중 기기 연결 관리 |
| `chatId → Sessions` | 특정 채팅방 참여 세션 목록 관리 |
| `RSocketRequester → chatIds` | 한 세션이 참여 중인 채팅방 목록 관리 |
| `chatId → requester → Sink` | 사용자 개인 메시지 Stream 관리 |

<details> <summary> <em>세션 관리 구현</em> </summary>

```java

public class RoomSessionManager {
    // RSocketRequester -> userId
    private final Map<RSocketRequester, Long> requesterUserMap = new ConcurrentHashMap<>();
    // userId -> Sessions
    private final Map<Long, Set<RSocketRequester>> userSessions = new ConcurrentHashMap<>();
    // chatId -> Sessions
    private final Map<Long, Set<RSocketRequester>> roomSessions = new ConcurrentHashMap<>();
    // RSocketRequester -> chatId
    private final Map<RSocketRequester, Set<Long>> requesterChatMap = new ConcurrentHashMap<>();
    // chatId -> RSocketRequester : Sinks
    private final Map<Long, Map<RSocketRequester, Sinks.Many<ChatMessage>>> roomSinks1 = new ConcurrentHashMap<>();

    // connect
    public void onConnect(RSocketRequester requester) {
        requester.rsocket()
                .onClose()
                .doFinally(signalType -> cleanUp(requester))
                .subscribe();
    }

    // chat join
    public void joinChat(Long chatId, Long userId, RSocketRequester requester) {
        // RSocketRequester -> userId
        requesterUserMap.put(requester, userId);
        // user -> RSocketRequester
        userSessions.computeIfAbsent(userId, k -> ConcurrentHashMap.newKeySet())
                .add(requester);
        // chatId -> RSocketRequester
        roomSessions.computeIfAbsent(chatId, k -> ConcurrentHashMap.newKeySet())
                .add(requester);
        // RSocketRequester -> chatId
        requesterChatMap.computeIfAbsent(requester, k -> ConcurrentHashMap.newKeySet())
                .add(chatId);
    }

    // clean up
    public void cleanUp(RSocketRequester requester) {
        // RSocketRequester -> ChatId 제거
        Set<Long> chatIds = requesterChatMap.remove(requester);
        if (chatIds != null) {
            for (Long chatId : chatIds) {

                // chatId -> RSocketRequester 제거
                Set<RSocketRequester> roomSet = roomSessions.get(chatId);
                if (roomSet != null) roomSet.remove(requester);

                // ChatId -> Sinks 제거
                Map<RSocketRequester, Sinks.Many<ChatMessage>> sinkMap = roomSinks1.get(chatId);
                if (sinkMap != null) {
                    Sinks.Many<ChatMessage> sink = sinkMap.remove(requester);
                    if (sink != null) sink.tryEmitComplete();
                }
            }
        }
        // RSocketRequester -> userId 제거
        Long userId = requesterUserMap.remove(requester);
        if (userId != null) {
            // userId -> RSocketRequestser 제거
            Set<RSocketRequester> userSet = userSessions.get(userId);
            if (userSet != null) userSet.remove(requester);
        }
    }
    
   ...
}
```

</details>
<br>

### DB Layer 전환: JDBC → R2DBC
- 동기 `Blocking JDBC` → 비동기 `Non-Blocking R2DBC` 로 전환
- DB 조회/검증/검색 흐름을 Mono·Flux 기반 Reactive Query 구조로 재설계

<details> <summary> <em>기존 (JDBC + JPA 기반 - Blocking)</em> </summary>

- 요청 1건 = Thread 1개 점유
- DB I/O 동안 Thread Blocking 발생

```java
@Repository
public interface ChatMemberRepository extends CrudRepository<ChatMember, Long> {

    @Query("SELECT cm FROM ChatMember cm JOIN cm.chatId c
            WHERE cm.memberId.id = :memberId
            AND c.productId.id = :productId
            AND c.status = 'OPENED'")
    Optional<ChatMember> findExistingChatRoom(Long memberId, Long productId);
}
```

```java
public List<Chat> findByNameAndTags(String keyword, List<Long> tagIds, Long memberId, Boolean isMine) {
    return queryFactory
        .selectFrom(chat)
        .join(...)
        .where(...)
        .fetch();   // Blocking
}
```

</details> <details> <summary> <em>변경 후 (R2DBC + Reactive Repository)</em> </summary>

- `Optional` / `List` → `Mono` / `Flux` 구조로 변경
- DB 호출 자체가 `Non-Blocking`, 이벤트 기반 처리

```java
public interface ChatMemberRepository 
        extends ReactiveCrudRepository<ChatMember, Long> {

    @Query("""
        SELECT cm.*
        FROM chat_member cm
        JOIN chat c ON cm.chat_id = c.chat_id
        WHERE cm.member_id = :memberId
          AND c.product_id = :productId
          AND c.status = 'OPENED'
        LIMIT 1
    """)
    Mono<ChatMember> findExistingChatRoom(Long memberId, Long productId);
}
```

```java
@Override
public Flux<Chat> searchGroupChats(String keyword, List<Long> tagIds, Long memberId, boolean isMine) {
    return databaseClient.sql(dynamicSql)
        .map((row, meta) -> Chat.fromRow(row))
        .all();   // Non-Blocking Streaming
}
```
</details>
<br>

## 4. 결과

### 4-1. 개선 전: STOMP (Servlet 기반) 

<img width="600" alt="STOMP delivery" src="https://github.com/user-attachments/assets/6f2868c6-2b31-414e-97c8-d6d0db5bd357" />

__1) HTTP/API 처리__
- 1,000 VUs까지는 안정적
- 1,500 VUs부터 HTTP 요청 실패율 급증(41%), 2,000 VUs에서는 거의 79%가 실패

__2) 메시지 처리__ 
- 메시지 처리(`message sent`/`received`)는 거의 100% 성공
- `Latency` 비교적 안정적

__3) 해석__
- HTTP/API 요청은 1,500 VUs 이상부터 Thread Pool 고갈로 인해 실패율 급증
- 메시지 전송 처리는 HTTP 요청 처리와 별도의 Worker Thread에서 처리되며, Blocking Thread 기반이기 때문에 버퍼 초과나 drop 현상이 적음 → HTTP API 요청은 실패해도 메시지 전송은 성공할 수 있음
<br>

### 4-2. 개선 후: RSocket + WebFlux + Netty

<img width="600" alt="STOMP delivery" src="https://github.com/user-attachments/assets/b4825ef6-8e60-4839-89d9-a35515dd94d8" />

__1) HTTP/API 처리__
- `CONNECT`, `JOIN`, `CHAT CREATE` 단계는 3,000 VUs까지 안정적으로 처리

__2) 메시지 처리__ 
- 1,000 ~ 1,500 VUs까지 메시지 전송/수신 정상적으로 수행, `MESSAGE latency` 200 ~ 500ms 수준 유지
- 2,000 VUs 이상에서 메시지 전송 실패율 급격히 증가 (약 50%), `MESSAGE latency` 급증 (최대 7,697ms)
- 일부 메시지 유실

__3) 해석__
- HTTP 요청은 이벤트 루프 기반 `Non-Blocking` 처리로 Thread Pool 고갈 문제가 없어 안정적으로 처리하는 양상을 보임
- 메시지 처리의 경우 
  - 클라이언트의 메시지 소비 속도보다 서버의 메시지 발행 속도가 빨라서 Sink Buffer가 가득 차게 되면서 메시지가 drop 되거나 `emit` 지연 발생
  - Backpressure를 적용하지 않아 흐름 제어가 되지 않아 메시지 손실과 지연이 발생

#### 비교 요약

항목 | STOMP + Servlet (개선 전) | RSocket + WebFlux + Netty (개선 후)
-- | -- | --
HTTP/API 처리 안정성 | 1,500 VUs부터 실패율 급증(41%), 2,000 VUs에서 79% 실패 | `CONNECT`/`JOIN`/`CHAT CREATE` 거의 100% 성공
메시지 전송/수신 | 거의 100% 성공, Latency 안정적 | 2,000 VUs 이상에서 절반 수준만 성공, 일부 메시지 손실 발생
원인 | 메시지 처리 루틴이 HTTP API 처리와 독립적, `Worker Thread` 기반으로 버퍼 초과/Drop 적음  | `Sink` 버퍼 초과, 서버 발행 속도가 클라이언트 소비 속도 초과
서버 자원 활용 | CPU, Memory 여유 있으나 Thread Pool 고갈 | Non-Blocking Event Loop로 Thread 점유 최소화, CPU/Memory 효율적

<br>

### 4-3. 결론 

`Servlet + STOMP` 구조에서는 동시 요청 처리 한계가 명확하여 대규모 동시 메시지 처리 환경에는 적합하지 않다고 판단했으며, 이에 따라 `RSocket + WebFlux + Netty` 기반으로 구조를 전환하여 HTTP/API 처리 안정성을 개선하, 1,000 ~ 1,500 VUs 구간에서 메시지 처리 안정성을 확보할 수 있었습니다. 

다만, 일부 구간에서는 메시지 손실 및 지연이 발생했는데, 이는 서버 발행 속도가 클라이언트 소비 속도를 초과하고 `Backpressure` 미적용으로 Sink Buffer가 초과되면서 발생한 것으로 판단됩니다.

이번 구조 전환을 통해 비동기 `Non-Blocking` 모델의 유효성을 검증할 수 있었으며, 안정적 메시징을 위해 `Backpressure` 적용과 확장 가능한 아키텍처 설계가 필요함을 확인했습니다.

<br>

## 5. 다음 단계

이후 테스트에서는 메시지 손실과 지연 문제를 해결하기 위해 Backpressure 적용 및 안정적 메시징과 확장성을 위한 아키텍처 개선을 진행할 예정입니다.
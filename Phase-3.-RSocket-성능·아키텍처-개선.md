## 1. 목표
- `RSocket + WebFlux + Netty` 기반 구조에서 발생한 메시지 손실 및 지연 문제를 개선하고, 확장 가능한 아키텍처 구조로 개선 및 성능 검증을 목표로 합니다.
- 실제 서비스 환경을 가정해 최대 3,000명의 동시 사용자가 참여하는 1:1 채팅방 생성, 메시지 전송, DB 저장, 메시지 정상 전달까지의 전체 흐름 안정성을 확인하고, 운영 가능 범위를 정의하는 것을 목표로 합니다.

> 본 테스트에서 동시 접속자 수 산정 기준은 [⚙️ 테스트 환경 및 성능 목표](https://github.com/namoo36/MUNOVA-dev/wiki/%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%84%B1%EB%8A%A5-%EB%AA%A9%ED%91%9C-%EB%B0%8F-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD) 문서의 기준을 따릅니다.
<br> 

## 2. 부하 테스트 시나리오 및 지표
### 테스트 시나리오
- 각 WebSocket 세션은 연결 완료 후 **초당 1회 메시지를 전송**하도록 구성
- 사용자 ramp-up(30s) → 유지(60s동안 메시지 초당 1회 전송) → ramp-down(30s)
- 1:1 채팅방 생성 → 메시지 1초 1회 전송 → 응답 수신
- VUs: 1,000 → 1,500 → 2,000 → 3,000

### 목적
RSocket 기반 구조에서 Backpressure 적용 및 아키텍처 개선을 통해 단일 서버 환경에서 메시지 손실·지연 문제를 개선하고, EC2 배포 환경에서 확장 아키텍처의 메시지 처리 안정성과 수신률을 검증하는 것을 목적으로 합니다.

### 측정 지표

단계 | 지표 | 의미
-- | -- | --
End-to-End 시작 | `E2E_startup` | 테스트 시작 후 End-to-End 첫 메시지 완료까지 시간
End-to-End 처리 | `E2E_count` | End-to-End 성공 건수 / 총 요청 건수
채팅방 생성 | `CHAT_CREATE` | 채팅방 생성 API 지연 시간
연결 | `CONNECT` | RSocket 연결 지연 시간
참여 | `JOIN` | 채팅방 참여 지연 시간
메시지 처리 | `msg_latency` | 메시지 전송 → 수신까지 평균 지연 시간
메시지 전송률 | `msg_sent/received` | 발행된 메시지 수 / 실제 수신된 메시지 수

<br>

## 3. 단계별 병목 및 접근

## 3-1. Backpressure 적용과 MongoDB 기반 Reactive 저장소 도입

### 1) 문제 상황
__① 메시지 전송 실패율 및 지연률 급증__
- 2,000 VUs 이상 구간에서 메시지 전송 성공률 급격히 감소
- 일부 메시지 유실 발생

__② `closeOutboundBufferForShutdown` 오류 확인__
- 서버 로그에서 `closeOutboundBufferForShutdown` 오류 확인
- `keepalive` 지연 발생 → 일부 TCP 연결이 정상적으로 유지되지 못하고 종료됨

<img width="800" alt="image (4)" src="https://github.com/user-attachments/assets/9c744e02-4793-4ed5-8989-bf22be9c7aca" />

<img width="800" alt="image (5)" src="https://github.com/user-attachments/assets/ad0dcc36-86db-46ec-a3e1-2d83835d469b" />

<br><br>

### 2) 원인 분석 ① : EventLoop에서 병목 발생

`Netty`는 단일 Thread 기반 `EventLoop` 모델을 사용하기 때문에, 여기서 병목이 발생하면 채팅방 생성 및 메시지 전송 전체 흐름이 모두 영향을 크게 받습니다. 기존 구조의 경우, 아래와 같이 메시지 전송 파이프라인이 DB Write 작업에 밀접하게 묶인 구조였습니다.

```
메시지 수신
 → DB(R2DBC) 저장
 → 저장 완료 결과로 후속 처리
```

이 경우 DB Write 지연 또는 Connection Pool 대기, I/O 스케줄링 지연 등이 발생하면 해당 지연이 누적되면서 메시지 처리 흐름으로 전파되고, 결과적으로 `EventLoop` 처리 지연 및 메시지 전송 지연을 유발할 수 있습니다. 

부하 환경에서 이러한 지연 누적으로 인해 연결 유지 실패 및 메시지 전송 실패와 같은 현상으로 이어졌을 가능성이 높다고 판단했습니다.

<br>

### 3) 원인 분석 ② : 서버가 데이터를 제때 `flush`하지 못한 경우

`Netty`는 `ChannelOutboundBuffer`의 `pending bytes(totalPendingSize)`를 기준으로 `High` / `Low Watermark` 기반 히스테리시스 방식으로 `Backpressure`를 제어합니다.

- __버퍼가 증가할 때__
  - `HighWaterMark`를 초과하면 `setUnwritable()` 호출(쓰기 제한), `Backpressure` ON
  - 128KB 이하인 동안은 상태 변경 없음
  <br>
  <img width="600" alt="increment" src="https://github.com/user-attachments/assets/671e17fe-1f69-476a-b309-e31d5a28db37" />

- __버퍼가 감소할 때__
  - `LowWaterMark` 미만으로 내려가면 `setWritable()` 호출(쓰기 재개), `Backpressure` OFF
  - 64KB 이상 구간에서는 상태 변경 없음 
  <br>
  <img width="600" alt="decrement" src="https://github.com/user-attachments/assets/cbf50dd5-d65c-4a03-aead-b22bfa58e799" />

위의 구조를 바탕으로 `Netty`는 `Backpressure`의 OFF/ON를 자주 바꾸지 않고, 일정 구간을 유지하면서 안정적으로 제어하는 구조를 가집니다.

부하 환경에서 짧은 시간 동안 메시지가 집중되면 `OutboundBuffer` 증가로 인해 `flush` 타이밍이 뒤로 밀릴 수 있습니다. 이로 인해 `Channel` 별`OutboundBuffer` 증가로 `flush` 지연이 누적될 경우 `keepalive` 전송 지연으로 `closeOutboundBufferForShutdown` 로그와 함께 해당 TCP 연결이 종료될 가능성이 있습니다.

<br>


### 4) 개선 ① : MongoDB 도입과 메시지 저장/전송 분리

- __저장과 전송 로직을 분리__
  - 메시지 저장은 `EventLoop` 차단 없이 비동기 처리
  - 메시지 전송은 즉시 `Sinks`를 통해 브로드캐스트

- __`MongoDB(NoSQL)` 도입__
  - 메시지 크기가 작고, 높은 빈도로 발생하는 채팅 메시지 처리에 적합
  - `MongoDB`는 문서 기반 저장소라서 `SQL` 기반의 `R2DBC`에 비해 트랜잭션 부담이 거의 없고 오버헤드가 적음
  - `Reactive` 드라이버를 지원하여 `EventLoop` 차단 없이 비동기 저장 가능

__이전 구조 (R2DBC 기반, 저장 완료 후 전송)__

```java
public Mono<Void> sendMessage(ChatMessage msg) {
    return messageRepository.save(
                    MessageEntity.create(msg.getContent(), msg.getType(), msg.getChatId(), msg.getSenderId(), msg.getCreatedAt())
            )
            .flatMap(savedMessage -> {    // 저장된 메시지를 받아서 처리하는 구조
                Sinks.Many<ChatMessage> sink = sessionManager.getOrCreateSink(msg.getChatId());
                
                ChatMessage chatMessage = new ChatMessage(
                        msg.getType(),
                        msg.getChatId(),
                        msg.getSenderId(),
                        msg.getContent(),
                        System.currentTimeMillis(),
                        LocalDateTime.now()
                ); 
                sink.tryEmitNext(chatMessage);
                return Mono.empty();
            });
}
```
<br>

__개선 구조 (MongoDB 기반, 저장/전송 분리)__

```java
public Mono<Void> sendMessage(ChatMessage msg) {
    // 1) DB 저장 → EventLoop 차단 없이 비동기 처리
    messageMongoRepository.save(
                    Message.createMessage(
                            msg.getContent(),
                            msg.getType(),
                            msg.getChatId(),
                            msg.getSenderId(),
                            msg.getCreatedAt()
                    )
            )
            .subscribe(); // 저장 완료를 기다리지 않고 즉시 전송

    // 2) 채팅방 SINK로 메시지 전송
    Sinks.Many<ChatMessage> sink = sessionManager.getOrCreateSink(msg.getChatId());
    ChatMessage chatMessage = new ChatMessage(
            msg.getType(),
            msg.getChatId(),
            msg.getSenderId(),
            msg.getContent(),
            System.currentTimeMillis(),
            LocalDateTime.now()
    );

    sink.tryEmitNext(chatMessage);
    return Mono.empty();
}

```

<br>

### 5) 개선 ② : Backpressure 튜닝

- __`WriteBufferWaterMark` 기본 값__ 
  - `LowWaterMark = 32KB`, `HighWaterMark = 64KB`
  - 매우 보수적으로 설정되어 있어, 64KB를 초과하면 바로 Backpressure가 걸리고, 32KB 이하로 줄어들기 전까지 상태가 유지됨
  <br>
  <img width="400" alt="WriteBufferWaterMark" src="https://github.com/user-attachments/assets/5cad35d9-4569-4029-90cc-ef30024f52ca" />

- __조정__
  - 채팅 메시지의 크기는 수백 바이트~수 KB 수준
  - 순간적인 메시지 버스트를 흡수하고, 불필요한 `writable`/`unwritable` 상태 전환을 줄이기 위해 완충 구간을 늘림
  - `LowWaterMark` : 32KB → 64KB
  - `HighWaterMark` : 64KB → 128KB
  <br>
  <img width="600" alt="WriteBuffer" src="https://github.com/user-attachments/assets/e58a88ee-faf4-49ea-b2b8-594c9ee1bca4" />

<br>

### 6) 결과 

#### ① 개선 전

<img width="700" alt="R2DBC" src="https://github.com/user-attachments/assets/7cb5ada1-8af8-4ed2-a543-eb9fad422905" />

- __Message 전송률__ : 2,000 VUs 이상에서 절반 수준만 성공, 일부 메시지 유실 발생
- __Message 지연(Latency)__ : 2,000 VUs 이상에서 최대 7,697ms까지 증가
- __HTTP/API 처리__ : Thread Pool 고갈로 2,000 VUs 이상부터 요청 실패율 급증

#### ② 개선 후

<img width="700" alt="MongoDB" src="https://github.com/user-attachments/assets/f73716eb-7ab6-4589-a862-e411fb9bdbbe" />

- __Message 전송률__ : 대부분 97~98% 수준으로 안정적
- __Message 지연(Latency)__ : 대부분 수십~수백 ms 수준, 3,000 VUs 구간 최대 1.13초
- __HTTP/API 처리__ : Non-Blocking 구조로 Thread Pool 고갈 없음, 안정적


__비교 요약__

항목 | 개선 전 | 개선 후 | 해석
-- | -- | -- | --
Message 전송률 | 2,000 VUs 이상에서 약 50%, 3,000 VUs 약 67% | 대부분 97~98% 안정적 | DB Write가 EventLoop를 막아 메시지 drop → 개선 후 EventLoop 차단 제거로 안정적 처리
Message 지연 (Latency) | 2,000 VUs 이상에서 최대 7,697ms | 대부분 수십~수백 ms, 3,000 VUs 최대 1.13초 | 저장/전송 분리로 flush 지연 최소화, 순간 버스트 시 일부 지연 발생
HTTP/API 처리 | Thread Pool 고갈로 2,000 VUs 이상 실패율 급증 | Non-Blocking 처리로 안정적 | Non-Blocking WebFlux + Netty 구조 적용으로 안정적 처리

<br>

#### ③ 결론
- `MongoDB` 기반 비동기 저장과 메시지 전송 분리, Backpressure 튜닝으로 `EventLoop` 차단 문제와 메시지 flush 지연으로 발생하던 연결 종료(`closeOutboundBufferForShutdown`) 및 메시지 전송 실패를 성공적으로 제거했습니다.
- 메시지 전송률은 97 ~ 98%로 안정화되고, Latency도 대부분 감소했습니다.

<br>

## 3-2. EC2 환경 + 외부 메시지 브로커 기반 확장 구조

### 1) 문제 상황 
제한된 자원 내에서 사양이 낮은 EC2 서버(4core, 8GB RAM)에서 인메모리 브로커 기반 단일 서버로 배포하고 테스트한 결과, 고부하 및 분산 환경에서 성능과 확장성에 심각한 한계가 나타났습니다. 주요 문제는 다음과 같습니다. 

__① E2E startup 지연 폭발__
- 1,000~2,000 VUs 구간에서는 안정적이었으나, 3,000 VUs 구간에서는 22초 이상으로 급격히 증가
- 초기 메시지 전송과 채팅방 생성 과정에서 `End-to-End` 처리 지연 발생

__② Message latency 증가 및 메시지 유실__
- 3,000 VUs 구간에서 발행 메시지의 약 20% 메시지 유실
- CPU와 RAM 제한으로 인해 메시지 flush 지연이 발생하고, 일부 TCP 연결 종료

__③ 스케일 아웃 환경 한계__
- 단일 서버에서는 연결된 클라이언트에 메시지가 정상 전달되지만, 2대 이상의 서버로 확장 시 다른 서버에 연결된 클라이언트에게 메시지가 전달되지 않음
- 분산 환경에서 메시지 동기화가 불가능

<br>

### 2) 원인 분석 ① : 인메모리 구조와 제한된 RAM/CPU

인메모리 브로커의 경우 수신한 메시지를 서버 메모리에 쌓아 브로드캐스트하며, 이 과정에서 모든 메시지는 `Sinks` 버퍼와 `EventLoop`를 거쳐 처리됩니다. 

```
클라이언트 메시지 수신
  → 서버 메모리(Sinks)에 임시 저장
    → EventLoop 처리 → 연결된 클라이언트에게 브로드캐스트
      → TCP 전송 → 클라이언트 수신
```

- __EventLoop의 Fan-out 연산 독점__
  - 클라이언트 메시지 전송 시, `EventLoop` 스레드가 구독자(최대 3,000명)를 순회하며 각각 `writeAndFlush`를 수행해야 함
  - 이 과정에서 단일 `EventLoop`가 메시지 복사 및 최대 3,000회 전송이라는 무거운 I/O 작업을 수행해야 함
  - 제한된 `CPU(4core)` 환경에서 특정 스레드가 전송 연산을 처리하는 동안, 새로운 유저의 `CONNECT`나 `JOIN`과 같은 신규 요청을 처리할 여력을 잃게 됨

결국 메시지 전송량이 늘어날수록 `EventLoop` 점유 시간이 길어지고, 이는 `E2E startup` 지연 및 `Keepalive` 응답 실패로 이어져 연결 종료와 메시지 유실(약 20%)을 유발하는 근본 원인이 됩니다.

<br>

### 3) 원인 분석 ② : 스케일아웃 환경 문제

각 클라이언트는 최초 연결 시 특정 서버에 `TCP/WebSocket` 연결을 맺으며 서버는 연결 정보를 자신의 메모리(`Sinks`, `SessionManager` 등)에 저장하므로, 연결 정보는 로컬 서버에만 존재합니다.

이 경우 서버를 2대 이상으로 확장하게 되면 한 서버에 연결된 클라이언트는 다른 서버에서 발생한 메시지를 받을 수 없습니다. 인메모리 브로커 구조에서는 서버 간 메시지를 전달하는 채널이 없기 때문에, 분산 환경에서 메시지 동기화가 불가능하며 일부 클라이언트에게 메시지가 전달되지 않는 문제가 발생합니다.

<img width="400" alt="munova (3)" src="https://github.com/user-attachments/assets/83c3d945-330a-4081-956f-a9ebd7d01243" />

<br><br>

### 4) 개선 : 외부 메시지 브로커 기반 분산 구조

#### ① Reactive RabbitMQ 선택
단일 서버 인메모리 브로커의 한계를 극복하기 위해 외부 메시지 브로커를 도입했습니다. 그 중 `Reactive RabbitMQ`를 선택한 이유는 다음과 같습니다.
- __EventLoop 부하 격리__ 
  - 외부 브로커 도입 시, 채팅 서버의 `EventLoop`는 메시지를 브로커에게 단 1회 전송하는 것으로 업무가 종료됨
  - 수천 명의 구독자에게 복사하여 뿌리는 `Fan-out` 연산 부담은 외부 브로커(`RabbitMQ`)의 `CPU`가 전담하면서 채팅 서버의 `EventLoop`는 고부하 상황에서 가용성을 확보
- __Non-Blocking & Reactive 지원__ 
  - `Netty` 기반 `EventLoop`를 차단하지 않고 메시지를 비동기적으로 전송할 수 있어 시스템 전체의 Reactive 스트림을 유지 가능
- __Fanout Exchange 지원__ 
  - 하나의 메시지를 모든 서버로 브로드캐스트 가능, 스케일 아웃 환경에서의 메시지 동기화 문제를 해결

<img width="500" alt="munova (3) - 복사본" src="https://github.com/user-attachments/assets/44300a11-b2ce-42a4-9cea-fc322c092dc0" />


<br><br>

#### ② 구조 설계

분산 환경에서 메시지 전달 구조 설계 시 두 가지 방식을 고민했습니다.

- __1. 세션 매니저 기반 라우팅__
  - 메시지가 어느 서버로 전달될지 미리 세션 매니저에서 결정 후 브로커에 전송
  - __장점__ : 서버별 불필요한 메시지 수신 방지
  - __단점__ : 서버 간 세션 동기화 필요, 구현 복잡도 증가, 세션 확인 과정에서 Blocking 발생 가능

- __2. 브로드캐스트 기반 Fanout__
  - 메시지를 브로커로 바로 퍼블리시 → 브로커가 모든 서버에 전달
  - 각 서버에서 해당 메시지를 받을 클라이언트가 연결되어 있으면 처리, 아니면 무시
  - __장점__ : 구현 단순, 서버 확장 시 메시지 손실 최소화
  - __단점__ : 모든 서버로 메시지 전송되므로 브로커 부하 증가 가능

본 서비스는 단순함과 확장성을 위해 2번 방식을 채택했으며, 브로커가 모든 서버로 메시지를 전달하므로 서버 추가 시에도 별도 로직 없이 즉시 메시지 수신이 가능해 확장성과 유지보수가 용이합니다.

<img width="600" alt="munova (4)" src="https://github.com/user-attachments/assets/5cd4bbeb-2132-463c-b208-7d77764fc1d3" />

<br><br>

#### ③ ProducerService 구현(메시지 발행)

클라이언트가 전송한 채팅 메시지는 서버에서 메시지 발행과 저장 로직으로 분리되어 처리됩니다. 이를 통해 `EventLoop` 차단 없이, 확장 가능한 비동기 구조를 구현했습니다.

- __메시지 발행 (ProducerService)__
  - `RabbitMQProducerService`를 통해 클라이언트가 전송한 채팅 메시지를 `Fanout Exchange`로 `RabbitMQ`에 비동기 발행
  - JSON 직렬화 과정에서 발생할 수 있는 블로킹 호출을 `Mono.fromCallable()`로 별도 스레드에서 처리하여 `Netty EventLoop` 차단 방지

```java
public Mono<Void> sendMessage(ChatMessage chatMessage) {
    return Mono.fromCallable(() -> objectMapper.writeValueAsBytes(chatMessage)) // 블로킹 직렬화
               .map(bytes -> new OutboundMessage(exchangeName, "", bytes))
               .as(rabbitSender::send)
               .doOnError(e -> log.error("❌ MQ publish failed", e))
               .then();
}
```

- __메시지 저장 (MongoDB)__
  - 메시지는 발행과 독립적으로 `MongoDB`에 비동기 저장, EventLoop 차단 없이 처리 가능

```java
public class RSocketChatService {
    ...
    /// 채팅방 SINK로 메시지 전송
    public Mono<Void> sendMessage(ChatMessage msg) {

        // 1) MQ 브로드캐스트 → 별도 쓰레드에서 실행 (절대 EventLoop 차단 X)
        producerService.sendMessage(msg)
                .subscribe();
        // 2) 메시지 저장 → EventLoop 차단 없이 비동기 처리
        messageMongoRepository.save(
                        Message.createMessage(msg.getContent(), msg.getType(), msg.getChatId(), msg.getSenderId(), msg.getCreatedAt())
                )
                .subscribe();
        return Mono.empty();
    }
}
```

<br>

#### ④ ConsumerService 구현(메시지 구독)

서버는 `RabbitMQ`를 통해 브로커가 전달한 모든 메시지를 구독하고, 본 서버에 해당 채팅방이 존재하는 경우에만 클라이언트에게 브로드캐스트합니다.
- __메시지 구독 (ConsumerService)__
  - `RabbitMQConsumerService`를 통해 `Fanout Exchange`에서 발행된 메시지를 구독
  - 메시지가 도착하면 `Flux`를 통해 이벤트 전달 → `RoomSessionManager`로 브로드캐스트
  - 메시지는 `JSON` 역직렬화 후 브로드캐스트, `subscribe()`로 무한 수신 유지

```java
@PostConstruct
public void receiveMessage() {
    // Fanout Exchange를 통해 브로커가 모든 서버로 전달한 메시지 구독
    receiver.consumeAutoAck(queueName)   // 본인 서버 큐
            .map(delivery -> deserialize(delivery.getBody())) // JSON 역직렬화
            .doOnNext(msg -> roomSessionManager.broadcast(msg)) // 해당 채팅방 클라이언트에게 브로드캐스트
            .doOnError(e -> log.error("MQ Consume Error", e))
            .subscribe(); // 구독 유지 → 지속적으로 메시지 수신
}

private ChatMessage deserialize(byte[] body) {
    try {
        return objectMapper.readValue(body, ChatMessage.class);
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
```
<br>

`Receiver.consumeAutoAck()`를 사용하면 내부적으로 이벤트 기반 `Flux` 스트림을 생성(`Flux.create()`)해 메시지를 계속 수신하며, 개발자는 반복문 없이 `subscribe`만 호출하면 됩니다.

```java
   public Flux<AcknowledgableDelivery> consumeManualAck(final String queue, ConsumeOptions options) {
        // TODO track flux so it can be disposed when the sender is closed?
        // could be also developer responsibility
        return Flux.create(emitter -> connectionMono.map(CHANNEL_CREATION_FUNCTION).subscribe(channel -> {...}, emitter::error), options.getOverflowStrategy());
   }
```

<br>

### 5) 결과

#### ① 인메모리 단일 서버(기존 한계)

<img width="700" alt="inmemory" src="https://github.com/user-attachments/assets/da72f680-227f-4c6c-9ada-1c8569389314" />

- VUs 3,000에서 `JOIN` 지연 시간 17초, `Message` 지연 시간이 39초까지 치솟으며 사실상 서비스 불가능 상태가 됨 
- 앞선 원인 분석과 같이, 단일 서버 내에서 3,000명에 대한 `Fan-out` 연산이 `EventLoop`를 독점하면서 신규 접속 및 메시지 전송 흐름이 완전히 마비된 것으로 판단됨

<br>

#### ② RabbitMQ 단일 서버: 병목 지점의 이동 및 안정성 확보

<img width="700" alt="reactiveRabbitMQ" src="https://github.com/user-attachments/assets/9029db6d-bdff-4b26-ab5a-4d262a5e4c0d" />

- In-Memory 환경에서 붕괴되었던 상황을 `E2E Startup` 4.2초, `JOIN` 425ms 수준으로 방어함
- `Fan-out` 연산을 외부 브로커로 옮겨 `EventLoop`가 해소된 것으로 판단됨

<br>

#### ③ RabbitMQ 스케일아웃

<img width="700" alt="scaleOut" src="https://github.com/user-attachments/assets/7727a036-0d1b-4362-9dc8-a0e98b378b9e" />

- 서버 확장에도 메시지 수신율이 99.9%를 기록함. 이는 `Fanout Exchange`를 통해 발행된 메시지가 모든 서버에 제대로 복제되어, 어떤 서버에 접속 중인 유저라도 실시간으로 메시지를 수신할 수 있다는 것을 의미
- 3,000 VUs 부하에서도 모든 지표가 안정적, `Message Latency`는 53ms로 인메모리 대비 약 738배 성능 향상

<br>

__비교 요약__

항목 | 인메모리 (단일) | RabbitMQ (단일) | RabbitMQ (2대) | 해석
-- | -- | -- | -- | --
VUs 3,000 지연시간 | 39,153ms (붕괴) | 2,460ms | 53ms (최적) | `Fan-out` 부하 분산으로 지연 시간 738배 단축
JOIN 성공 지연 | 17,534ms | 425ms | 43ms | `EventLoop` 독점 해소로 신규 연결 가용성 확보
메시지 수신율 | 79.4% (유실 발생) | 87.5% | 99.9% (안정) | 서버 확장을 통해 물리적 자원 한계 극복 및 무유실 달성
서버 간 동기화 | 불가능 | N/A | 완벽 지원 | `Fanout Exchange`를 통한 실시간 데이터 정합성 검증

<br>

#### ④ 결론
- 인메모리 환경에서 3,000번의 전송 루프를 돌며 스레드를 점유하던 병목을 `RabbitMQ` 1회 전송으로 개선하여 응답 속도를 개선했습니다.
- 분산 환경에서 다른 서버에 접속한 유저들이 `RabbitMQ Fanout`을 통해 지연 없이 메시지를 주고받음을 확인했으며, 99.9%의 수신율로 안정성을 확인했습니다.
- 사양이 낮은 EC2(4Core) 단일 노드에서 발생하던 CPU 병목을 스케일아웃을 통해 성공적으로 분산하여 고부하 환경에서도 최적의 성능(53ms)을 유지할 수 있게 되었습니다.

<br>

## 4. 결론

STOMP Servlet 기반의 구조에서 성능 한계를 테스트를 통해 찾고, OS 레벨 커널 파라미터 튜닝부터 아키텍처 전면 개편까지 단계별 최적화를 수행했습니다.

- __① 인프라 및 커널 최적화__: `FD`, `Backlog` 등 커널 파라미터 튜닝으로 대규모 커넥션 수용 기반을 마련하고, Servlet의 스레드 점유 한계를 WebFlux + Netty 전환으로 해결했습니다.

- __② Non-Blocking 파이프라인__: `MongoDB` 도입 및 저장·전송 로직 분리로 I/O 병목을 제거했으며, `Backpressure` 튜닝을 통해 버스트 트래픽 대응력을 확보했습니다.

- __③ 외부 메시지 브로커를 통한 EventLoop 병목 해소__: `Reactive RabbitMQ`를 도입하여 `EventLoop`를 독점하던 `Fan-out` 연산을 외부로 옮겨, 고부하 상황에서도 신규 연결 가용성을 유지했습니다.

- __④ 분산 확장성 증명__ : 스케일 아웃 환경에서 `Fanout Exchange`를 통한 서버 간 메시지 동기화를 확인했고, 3,000 VUs 기준 지연 시간을 39초에서 53ms로 약 738배 단축했습니다.

본 프로젝트는 단순히 라이브러리를 교체하는 것에 그치지 않고, 하위 커널 레이어부터 상위 애플리케이션 메시지 버스까지 전체 스택을 최적화하여 대규모 동시 접속 상황에서도 실시간으로 소통할 수 있는 최적의 아키텍처 모델을 구축했습니다.
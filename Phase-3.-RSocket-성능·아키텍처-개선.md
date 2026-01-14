## 1. 목표
- `RSocket + WebFlux + Netty` 기반 구조에서 발생한 메시지 손실 및 지연 문제를 개선하고, 확장 가능한 아키텍처 구조로 개선 및 성능 검을 목표로 합니다.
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
End-to-End 시작 | E2E_startup | 테스트 시작 후 End-to-End 첫 메시지 완료까지 시간
End-to-End 처리 | E2E_count | End-to-End 성공 건수 / 총 요청 건수
채팅방 생성 | CHAT_CREATE | 채팅방 생성 API 지연 시간
연결 | CONNECT | RSocket 연결 지연 시간
참여 | JOIN | 채팅방 참여 지연 시간
메시지 처리 | msg_latency | 메시지 전송 → 수신까지 평균 지연 시간
메시지 성공률 | msg_sent/received | 발행된 메시지 수 / 실제 수신된 메시지 수

<br>

## 3. 단계별 병목 및 접근

## 3-1. Backpressure 적용과 MongoDB 기반 Reactive 저장소 도입

### 1) 문제 상황
- 메시지 전송 실패율 및 지연률 급증
- 서버 로그에서 `closeOutboundBufferForShutdown` 오류 확인

  <img width="800" alt="image (4)" src="https://github.com/user-attachments/assets/9c744e02-4793-4ed5-8989-bf22be9c7aca" />

- `keepalive` 지연 발생 → 일부 TCP 연결이 정상적으로 유지되지 못하고 종료됨
 
  <img width="800" alt="image (5)" src="https://github.com/user-attachments/assets/ad0dcc36-86db-46ec-a3e1-2d83835d469b" />

<br>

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

<img width="700" alt="STOMP delivery" src="https://github.com/user-attachments/assets/7dc3a4a0-474e-4f60-a669-b200980d5d63" />

- __Message 전송률__ : 2,000 VUs 이상에서 절반 수준만 성공, 일부 메시지 유실 발생
- __Message 지연(Latency)__ : 2,000 VUs 이상에서 최대 7,697ms까지 증가
- __HTTP/API 처리__ : Thread Pool 고갈로 2,000 VUs 이상부터 요청 실패율 급증

#### ② 개선 후

<img width="700" alt="MongoDB" src="https://github.com/user-attachments/assets/f73716eb-7ab6-4589-a862-e411fb9bdbbe" />

- __Message 전송률__ : 대부분 97~98% 수준으로 안정적
- __Message 지연(Latency)__ : 대부분 수십~수백 ms 수준, 3,000 VUs 구간 최대 1.13초
- __HTTP/API 처리__ : Non-Blocking 구조로 Thread Pool 고갈 없음, 안정적


#### 비교 요약 

항목 | 개선 전 | 개선 후 | 해석
-- | -- | -- | --
Message 전송률 | 2,000 VUs 이상에서 약 50%, 3,000 VUs 약 67% | 대부분 97~98% 안정적 | DB Write가 EventLoop를 막아 메시지 drop → 개선 후 EventLoop 차단 제거로 안정적 처리
Message 지연 (Latency) | 2,000 VUs 이상에서 최대 7,697ms | 대부분 수십~수백 ms, 3,000 VUs 최대 1.13초 | 저장/전송 분리로 flush 지연 최소화, 순간 버스트 시 일부 지연 발생
HTTP/API 처리 | Thread Pool 고갈로 2,000 VUs 이상 실패율 급증 | Non-Blocking 처리로 안정적 | Non-Blocking WebFlux + Netty 구조 적용으로 안정적 처리

<br>

#### ③ 결론
- `MongoDB` 기반 비동기 저장과 메시지 전송 분리, Backpressure 튜닝으로 `EventLoop` 차단 문제와 메시지 flush 지연으로 발생하던 연결 종료(`closeOutboundBufferForShutdown`) 및 메시지 전송 실패를 성공적으로 제거했습니다.
- 메시지 전송률은 97~98%로 안정화되고, Latency도 대부분 수십~수백 ms 수준으로 감소했습니다.

<br>
## 3-2.


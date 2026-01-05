본 문서는 WebSocket(STOMP) 기반 채팅 시스템에서 메시지가 클라이언트에서 서버 어플리케이션까지 전달되는 전체 흐름을 커널 레벨과 애플리케이션 레벨로 나누어 정리한 학습 및 분석 기록이며, 이를 바탕으로 동시 접속이나 메시지 부하 테스트에서 병목 지점을 찾고 개선 방향을 정하는 근거로 활용했습니다.

<br>

## WebSocket 전체 메시지 흐름
<img width="1000" height="500" alt="munova (1)" src="https://github.com/user-attachments/assets/2fd44bf3-8ffc-4aa6-b6e6-6d5f28600468" />

> *WebSocket 메시지 흐름을 커널 레벨과 애플리케이션 레벨로 나누어 이해하는 과정에서 직접 작성한 구조도*


### 1️⃣ 클라이언트 → 서버 연결 요청
#### 1. 클라이언트 연결 요청 → `new WebSocket()`호출
- 브라우저 네트워크 스택이 TCP 소켓 생성 요청 <br>
   → OS 커널에서 `socket()` 호출 <br>
   → 커널 level에서 `struct file` / `struct socket` / `struct sock` 생성 
#### 2. TCP 3way handshake 연결
- 브라우저 네트워크 스택이 OS 커널에 `connect()` 요청 <br>
  → sock 구조체 TCP 상태 변경 (`sk_state = TCP_SYN_SENT`) <br>
  → `SYN` 전송 → `SYN-ACK` 수신 → `ACK` 전송 <br>
  → sock 구조체 TCP 상태 변경 (`sk_state = TCP_ESTABLISHED`)

### 2️⃣ 서버 연결 준비
#### 0. 서버 가동 시 LISTEN Socket 생성 
- __`socket()`__ → 커널 level에서 `struct file` / `struct socket` / `struct sock` 생성 
- __`bind()`__ → 이 소켓이 어떤 IP/포트로 들어오는 요청을 받을지 결정
- __`listen()`__ → 해당 socket 상태 변경 (`sk_state = TCP_LISTEN`) <br>
> 해당 과정은 서버 기동 시 한 번만 수행 <br>

#### 1. 클라이언트의 SYN 수신
- Syn queue에 `request_sock` 생성
- 클라이언트에게 `SYN-ACK` 전송

#### 2. 클라이언트의 ACK 수신
- `request_sock` → `child struct sock` (`sk_state = TCP_ESTABLISHED`) 
- accept queue에 `child struct sock`이 등록됨

#### 3. accept() 호출
- 커널 level에서 `struct file` / `struct socket` / `struct sock` 생성
- 새로운 File Descriptor 할당, 애플리케이션에 FD 반환
- 애플리케이션이 연결을 인지하고 사용 가능한 상태가 됨

### 3️⃣ 클라이언트의 HTTP upgrade 요청 전송
#### 1. HTTP upgrade 요청 packet 전송
- `TCP_ESTABLISHED` 상태의 소켓에서 send() 호출, HTTP GET + Upgrade: WebSocket 요청 전송
- 커널 레벨에서 sk_buff로 감싸져서 sk_write_queue에 담김
- TCP/IP/Ethernet 헤더 부착 후 H/W 레벨 NIC로 전송

### 4️⃣ 서버에서 요청 수신
- NIC DMA Ring buffer에서 수신
- TCP/IP 스택 처리 후 sk_receive_queue에 적재
- 이벤트 발생(selector) → 애플리케이션 레벨에서 recv()/read() → User space buffer로 이동

> 💡Websocket 통신은 HTTP Upgrade 이후에도 동일한 TCP 소켓을 사용하며, 커널 레벨의 데이터 흐름은 변하지 않는다.
> 변화하는 것은 애플리케이션 레벨에서의 프로토콜 파싱 및 메시지 처리 방식이다.

<br>

## 애플리케이션 레벨 흐름(Tomcat + Spring Websocket(STOMP))

<img width="1000" height="400" alt="munova (4)" src="https://github.com/user-attachments/assets/d8c39d3b-0b88-4fb0-ae34-b594e8f6d4e0" />

> *애플리케이션 레벨 메시지 처리 흐름을 직접 정리한 구조도 (Spring 공식 문서의 개념적 흐름을 참고해 재구성)*


### 1️⃣ Tomcat 네트워크 I/O 처리 흐름

NIO Connector는 Tomcat이 제공하는 Nonblocking I/O 기반 커넥터 구현체로, 동시 연결의 효율적인 처리에 사용된다. NIO Connector 구성 요소 및 작동 흐름은 다음과 같다.
- __Acceptor Thread__ : `accept()`호출 → 새 TCP 연결  수락, `SocketChannel` 로 래핑 → Poller Thread의 Selector에 등록
- __Poller Thread(NIO 기반)__ : selector(epoll)를 통해 소켓 READ/WRITE 이벤트 감시
- __Worker Thread(Executor)__ : 이벤트 발생 시 실제 요청/프레임 처리를 수행


Spring 애플리케이션을 기동하면 `SpringApplication.run(...)` 과정에서 내장 Tomcat이 시작되며, 이때 기본 설정에 따라 NIO 기반 Connector가 함께 시작된다. 내부 동작 흐름은 다음과 같다. 

```
SpringApplication.run()
    └─ ...
       └─ TomcatServletWebServerFactory.getWebServer()
          └─ TomcatWebServer.start()
             └─ Connector.start()
                └─ AbstractProtocol.start()
                   └─ NioEndpoint.bind()
                   └─ NioEndpoint.start()
```
<br>

Tomcat이 시작되는 과정에서 `Connector.start()`가 호출되면, `AbstractProtocol.start()`의 실행으로 NioEndpoint가 초기화되면서 `NioEndpoint.bind()` 및 `NioEndpoint.start()`가 순차적으로 호출되고 Acceptor Thread와 Poller Thread가 실행된다.

<img width="600" height="400" alt="NioEndpoint" src="https://github.com/user-attachments/assets/f1e63a6f-6ac4-4b39-834a-0ff5e49ca2aa" />

<br>

소켓이 bind 되는 과정에서 `acceptCount` 값이 listen(backlog) 호출의 'backlog' 로 전달되며, 이는 TCP accept queue의 대기 연결 크기를 설정한다. Tomcat에서 기본 제공하는 `acceptCount` 값은 100이다.

<img width="600" height="400" alt="getAcceptAccount" src="https://github.com/user-attachments/assets/a44c10be-91c5-4fe1-8bb3-bf5f9de60905" />

<img width="600" height="150" alt="backlog " src="https://github.com/user-attachments/assets/cf059a3b-a370-4a3a-86b8-b129d45df741" />

<img width="600" height="80" alt="defaultValue100" src="https://github.com/user-attachments/assets/91152840-c823-4b1d-a41a-49e4e77531d6" />

<br>



### 2️⃣ Websocket Frame 수신 → STOMP 처리 흐름
- HTTP Upgrade가 완료되면, 동일한 TCP 소켓을 통해 WebSocket Frame 단위의 데이터 전달

#### 1. WebSocket Frame 수신
- Poller → Worker 를 거쳐 payload를 Spring 계층으로 전달

#### 2. `SubProtocolWebSocketHandler`
- __`STOMP` 프로토콜 처리 시작__
- WebSocket Frame에서 payload 추출
- STOMP Frame 디코딩 (`CONNECT`, `SEND`, `SUBSCRIBE`, `DISCONNECT` 등)

#### 3. `ClientInboundChannel` (Inbound 메시지 처리)
- STOMP로 디코딩된 메시지는 `clientInboundChannel`로 publish 됨
- 주요 구독자
  - `SimpAnnotationMethodMessageHandler` : `@MessageMapping` 메서드 호출
  - `SimpleBrokerMessageHandler` : `/topic`, `/queue` 목적지 처리
  - `UserDestinationMessageHandler` : `/user` 개인 목적지 라우팅

#### 4. 메시지 브로커 처리 (`brokerChannel`)
- `@MessageMapping` 처리 결과 또는 `convertAndSend()`로 발행된 메시지는 `brokerChannel`로 전달
- 주요 구독자
  - `SimpleBrokerMessageHandler`
  - `StompBrokerRelayMessageHandler`
- 메시지 발행(`convertAndSend()`) → Message Broker(`SimpleBrokerMessageHandler`) → 실제 클라이언트에게 메시지 발행(`ClientOutboundChannel`)

#### 5. Outboufnd → WebSocket Frame 전송
- `clientOutboundChannel`로 온 메시지 처리
- `Spring Message` → `STOMP Frame` → `WebSocket Frame` → Tomcat WebSocket 엔진으로 전달 → Worker Thread가 send() 호출


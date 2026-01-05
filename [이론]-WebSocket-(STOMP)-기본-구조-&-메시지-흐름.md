본 문서는 WebSocket(STOMP) 기반 채팅 시스템에서 메시지가 클라이언트에서 서버 어플리케이션까지 전달되는 전체 흐름을 커널 레벨과 애플리케이션 레벨로 나누어 정리한 학습 및 분석 기록이며, 이를 바탕으로 동시 접속이나 메시지 부하 테스트에서 병목 지점을 찾고 개선 방향을 정하는 근거로 활용했습니다.

<br>

## WebSocket 전체 메시지 흐름
<img width="1000" alt="munova (1)" src="https://github.com/user-attachments/assets/2fd44bf3-8ffc-4aa6-b6e6-6d5f28600468" />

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

<br> 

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

<br> 

### 3️⃣ 클라이언트의 HTTP upgrade 요청 전송
#### 1. HTTP upgrade 요청 packet 전송
- `TCP_ESTABLISHED` 상태의 소켓에서 send() 호출, HTTP GET + Upgrade: WebSocket 요청 전송
- 커널 레벨에서 sk_buff로 감싸져서 sk_write_queue에 담김
- TCP/IP/Ethernet 헤더 부착 후 H/W 레벨 NIC로 전송

<br> 

### 4️⃣ 서버에서 요청 수신
- NIC DMA Ring buffer에서 수신
- TCP/IP 스택 처리 후 sk_receive_queue에 적재
- 이벤트 발생(selector) → 애플리케이션 레벨에서 recv()/read() → User space buffer로 이동

> 💡Websocket 통신은 HTTP Upgrade 이후에도 동일한 TCP 소켓을 사용하며, 커널 레벨의 데이터 흐름은 변하지 않는다.
> 변화하는 것은 애플리케이션 레벨에서의 프로토콜 파싱 및 메시지 처리 방식이다.

<br>

## 애플리케이션 레벨 흐름(Tomcat + Spring Websocket(STOMP))

<img width="1000" alt="munova (4)" src="https://github.com/user-attachments/assets/d8c39d3b-0b88-4fb0-ae34-b594e8f6d4e0" />

> *애플리케이션 레벨 메시지 처리 흐름을 직접 정리한 구조도 (Spring 공식 문서의 개념적 흐름을 참고해 재구성)*


### 1️⃣ Tomcat 네트워크 I/O 처리 흐름


#### 1. Spring Boot → Tomcat(NIO Connector)
- Spring 애플리케이션을 기동하면 `SpringApplication.run(...)` 과정에서 `ApplicationContext`가 초기화되고, 웹 애플리케이션의 경우 `ServletWebServerApplicationContext`가 내장 WebServer(Tomcat) 를 생성 및 기동한다. Spring Boot의 기본 설정에서는 Tomcat의 NIO 기반 Connector가 사용되며, 전체적인 기동 흐름은 다음과 같다.

```
SpringApplication.run()
  └─ (context refresh)
        └─ ServletWebServerApplicationContext.onRefresh()
              └─ TomcatServletWebServerFactory.getWebServer()
                    └─ TomcatWebServer.start(
                         └─ StandardService.startInternal()
                              └─ Connector.start()
                                   └─ ProtocolHandler(AbstractProtocol).start()
                                        └─ NioEndpoint.start()
```
> *Spring Boot는 Tomcat을 기동할 뿐이며, 실제 소켓 bind, backlog 설정, accept, 스레드 기동은 Tomcat 내부(NioEndpoint)에서 수행된다.*

<br>

#### 2. NioEndpoint 흐름
- `Connector.start()`가 호출되면, `AbstractProtocol.start()`의 실행으로 `NioEndpoint.start()`가 실행된다. `NioEndpoint.start()`는 크게 `bindWithCleanup()`, `startInternal()` 두 단계를 거쳐 실행된다.

  <img width="400" alt="start" src="https://github.com/user-attachments/assets/7435d44a-8d0d-4ca6-adc6-e381ad385a33" />

<br>

#### 3. `bindWithCleanup()` - acceptCount 적용
- 서버 소켓이 바인딩되는 과정은` bindWithCleanup()` → `bind()` → `initServerSocket()` 순으로 진행된다. 이 과정에서 `acceptCount` 값이 `ServerSocketChannel.bind(address, backlog)` 두 번째 인자인 backlog로 전달되는데, 이는 TCP 3-way handshake 완료 후 `accept()`를 대기하는 accept queue의 최대 크기를 결정한다. Tomcat이 제공하는 기본 acceptCount 값은 100이다.

  <img width="600" alt="getAcceptAccount" src="https://github.com/user-attachments/assets/a44c10be-91c5-4fe1-8bb3-bf5f9de60905" />

  <img width="600" alt="defaultValue100" src="https://github.com/user-attachments/assets/91152840-c823-4b1d-a41a-49e4e77531d6" /><br>

- 커널에서 accept queue의 크기는 최종적으로 다음과 같이 결정된다.

  <img width="400" alt="acceptqueuesize" src="https://github.com/user-attachments/assets/f4d00749-05e1-4921-9ec1-14b5bdbef2fe" />


<br>

#### 4. `startInternal()` - maxConnections와 스레드 기동
- 서버 소켓 bind 이후, startInternal()에서 실제 연결 수용 및 I/O 처리를 담당하는 구성 요소들이 시작된다. `startInternal()`에서 일어나는 주 동작들은 다음과 같다.
  1. `initializeConnectionLatch()` : `LimitLatch(maxConnections)`로 max-connections 값을 지정, 초기 값은 8*1024
  2. `createExecutor()`: worker thread pool 생성 
  3. `pollerThread.start()`: Poller Thread 시작
  4. `startAcceptorThread()`: Accept Thread 시작
<br>
  <img width="600" alt="startInternal" src="https://github.com/user-attachments/assets/11df6cb6-01d5-4ef0-a461-0af6cda58c0c" />

<br>

#### 5. Acceptor Thread
- Acceptor Thread는 서버 소켓에 대해 반복적으로 `accept()`를 호출해 신규 TCP 연결을 수락한다. 이 때 Acceptor Thread는 `maxConnections`을 넘는지 확인한 후에 커널 accept queue에 접근해 신규 연결을 가져온다. 전체적인 흐름은 다음과 같다.

  1. `countUpOrAwaitConnection()` : 현재 연결 수가 `maxConnections`에 도달해 있는지 확인, 도달한 경우 `accept()`를 호출하지 않고 Acceptor는 여기서 대기하게 됨.
  2. `serverSocketAccept()`: 실제 `accept()` 호출 지점. `serverSocketAccept()`에서 예외 발생 시 `countDownConnection()` 을 통해 연결 카운트를 되돌림.
  <br>
  <img width="600" alt="acceptThread" src="https://github.com/user-attachments/assets/23d4c1cb-a15a-4d14-b6bf-dcef994cb439" />

<br>

#### 6. NIO Connector 구성 스레드
- __Acceptor Thread__ 
  - `accept()`호출 → 새 TCP 연결 수락, `SocketChannel` 로 래핑 → Poller Thread의 Selector에 등록
  - `maxConnections` 제한 확인

- __Poller Thread(NIO 기반)__ 
  - selector(epoll)를 통해 소켓 READ/WRITE 이벤트 감시
  - 이벤트 발생 시 Worker thread로 전달 

- __Worker Thread(Executor)__ 
  - 이벤트 발생 시 실제 요청/프레임 처리를 수행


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
- `Spring Message` → `STOMP Frame` → `WebSocket Frame` → Tomcat WebSocket 엔진으로 전달 → Worker Thread가 `send()` 호출


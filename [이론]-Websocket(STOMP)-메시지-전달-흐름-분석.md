본 문서는 Websocket(STOMP) 기반 채팅 시스템에서 메시지가 클라이언트에서 서버 어플리케이션까지 전달되는 전체 흐름을 Kernel 레벨과 Application 레벨로 나누어 정리한 학습 및 분석 기록이며, 이를 바탕으로 동시 접속이나 메시지 부하 테스트에서 병목 지점을 찾고 개선 방향을 정하는 근거로 활용했습니다.

## Websocket
>- Socket : TCP/IP와 같은 네트워크 기능을 User Application이 사용할 수 있도록 추상화한 인터페이스 → 네트워크 연결 하나는 커널 자원, File Descriptor 를 하나씩 점유함
>- Websocket : 클라이언트와 서버 간 지속적으로 유지되는 양방향 통신 프로토콜
<br>

## 웹소켓 전체 흐름
<img width="1000" height="550" alt="munova (1)" src="https://github.com/user-attachments/assets/2fd44bf3-8ffc-4aa6-b6e6-6d5f28600468" />


### 1️⃣ 클라이언트 → 서버 연결 요청
#### 1. 클라이언트 연결 요청 → `new WebSocket()`호출
- 브라우저 네트워크 스택이 OS 커널에 `socket()` 요청 <br>
   → Kernel level에서 `struct file` / `struct socket` / `struct sock` 생성 
#### 2. TCP 3way handshake 연결
- 브라우저 네트워크 스택이 OS 커널에 `connect()` 요청 <br>
  → sock 구조체 TCP 상태 변경 (`sk_state = TCP_SYN_SENT`) <br>
  → `SYN` 전송 → `SYN-ACK` 수신 → `ACK` 전송 <br>
  → sock 구조체 TCP 상태 변경 (`sk_state = TCP_ESTABLISHED`)

### 2️⃣ 서버 연결 준비
#### 0. 서버 가동 시 LISTEN Socket 생성 
- __`socket()`__ → Kernel level에서 `struct file` / `struct socket` / `struct sock` 생성 
- __`bind()`__ → 이 소켓이 어떤 IP/포트로 들어오는 요청을 받을지 결정
- __`listen()`__ → 해당 socket 상태 변경 (`sk_state = TCP_LISTEN`) <br>
> 해당 과정은 서버 애플리케이션 기동 시 한 번만 수행 <br>

#### 1. 클라이언트의 SYN 수신
- Syn queue에 `request_sock` 생성
- 클라이언트에게 `SYN-ACK` 전송

#### 2. 클라이언트의 ACK 수신
- `request_sock` → `child struct sock` (`sk_state = TCP_ESTABLISHED`) 
- accept queue에 `child struct sock`이 등록됨

#### 3. accept() 호출
- Kernel level에서 `struct file` / `struct socket` / `struct sock` 생성
- 새로운 File Descriptor 할당, 애플리케이션에 FD 반환
- 애플리케이션이 연결을 인지하고 사용 가능한 상태가 됨

### 3️⃣ 클라이언트의 HTTP upgrade 요청 전송
#### 1. HTTP upgrade 요청 packet 전송
- `TCP_ESTABLISHED` 상태의 소켓에서 send() 호출, HTTP GET + Upgrade: websocket 요청 전송
- kernel 레벨에서 sk_buff로 감싸져서 sk_write_queue에 담김
- TCP/IP/Ethernet 헤더 부착 후 H/W 레벨 NIC로 전송

### 4️⃣ 서버에서 요청 수신
- NIC DMA Ring buffer에서 수신
- TCP/IP 스택 처리 후 sk_receive_queue에 적재
- 이벤트 발생(selector) → 애플리케이션 레벨에서 recv()/read() → User space buffer로 이동

> 💡WebSocket 통신은 HTTP Upgrade 이후에도 동일한 TCP 소켓을 사용하며, 커널 레벨의 데이터 흐름은 변하지 않는다.
> 변화하는 것은 애플리케이션 레벨에서의 프로토콜 파싱 및 메시지 처리 방식이다.



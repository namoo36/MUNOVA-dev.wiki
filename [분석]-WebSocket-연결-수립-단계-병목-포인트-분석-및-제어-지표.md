본 문서는 WebSocket(STOMP) 기반 서비스에서 대규모 동시 접속이 발생할 때 TCP 연결 수립 단계에서 발생할 수 있는 병목 지점과, 이를 제어하기 위해 사용되는 주요 커널/애플리케이션 레벨 지표들을 정리한 분석 기록이다.

## WebSocket 연결 수립 단계별 병목 지점 분해

<img width="800" alt="munova (2)" src="https://github.com/user-attachments/assets/50765e03-b96b-43fa-a68c-9fb135fdd828" />


> *연결 수립 흐름 요약 : SYN queue → accept queue → accept() → FD 자원 → Poller/Selector*

#### 1️⃣ SYN 수신 (SYN queue)
- __역할__: 클라이언트 `SYN` 수신 후 TCP 3-way handshake가 완료되지 않은 미완성 연결(request_sock) 임시 보관
- __부족 시__: SYN queue 포화 시 SYN drop, 클라이언트 재전송 → handshake 지연 급증
- __제어지표__: `net.ipv4.tcp_max_syn_backlog`

#### 2️⃣ Handshake 완료 대기 (accept queue) 
- __역할__: SYN → SYN-ACK → ACK 완료 후 애플리케이션 `accept()` 호출 전 완성된 TCP 연결(child sock) 보관
- __부족 시__: handshake는 성공하지만, 애플리케이션 초기 연결 지연(`ws_connecting`) 증가 또는 연결 실패
- __제어지표__: `somaxconn`, `listen(backlog)` 
> 💡 실제 accept queue 크기는 `listen(backlog)`와 `somaxconn` 중 더 작은 값이 적용됨

#### 3️⃣ 애플리케이션 accept 처리 (Tomcat Acceptor Thread)
- __역할__: 커널의 accept queue 이후 애플리케이션 레벨로 fd를 가져올 때 Worker Thread 부족 시 acceptCount로 완충
- __부족 시__: `accept()` 호출 지연/중단 → accept queue 연결이 누적되다가 포화 시 연결 실패
- __제어 지표__: `acceptCount`
> 💡 acceptCount는 커널 큐가 아니라 Tomcat이` accept()` 호출을 언제까지 미룰 수 있는지를 정하는 애플리케이션 레벨 제어값

#### 4️⃣ 애플리케이션 연결 유지 (Poller / Selector)
- __역할__: `accept()`된 `SocketChannel`을 Poller Thread의 Selector에 등록
- __부족 시__: WebSocket 신규 연결 실패
- __제어 지표__: `maxConnections`

#### 5️⃣ 소켓 자원 할당 (OS/프로세스)
- __역할__: 연결 하나당 최소 1개의 FD가 필요, 사용 가능한 FD 상한
- __부족 시__: FD 한도를 초과하면 `accept()` 자체가 실패, OS 레벨 에러(`No file descriptors available`) 발생
- __제어 지표__: `ulimit -n`

<br>

## 🔍 단계별 병목 요약
| 단계 | 위치 | 병목 지표 | 부족 시 현상 | 영향 지표 |
|---|---|---|---|---|
| SYN 수신 | Kernel (SYN queue) | `tcp_max_syn_backlog` | SYN drop, 재전송 증가 | `ws_connecting` 증가 |
| Handshake 완료 | Kernel (accept queue) | `somaxconn`, `backlog` | accept 지연 / drop | `ws_connecting` 증가 |
| accept 처리 | App (Tomcat) | `acceptCount` | `accept()` 지연/중단 | 연결 실패 |
| 연결 유지 | App (Tomcat) | `maxConnections` | 신규 연결 거부 | `ONNECTED` 실패 |
| 자원 할당 | OS / Process | `ulimit -n` | FD 부족 에러 | `accept()` 실패 |
## 1️⃣ TCP WebSocket 연결 처리 한계 검증
### 1. 목표
- 메시지 처리 비용을 제외한 상태에서 TCP 연결 수립 구간에서의 대규모 동시 연결 처리 한계 검증<br>
  (TCP 3-way handshake → HTTP Upgrade → STOMP CONNECTED)
- 국내 대표 메신저 서비스 카카오톡의 공개 DAU(약 2,500만 명)를 사용자 규모의 참고 지표로 삼고, 본 서비스의 목표 DAU를 30만 명 수준으로 가정
- 피크 시간대에 실제로 활성화되는 사용자 비율을 약 5%, 실시간 메시지 송신까지 수행하는 비율을 약 20%로 설정하여 피크 동시 접속자 수를 약 3,000명으로 산정

### 2. 테스트 환경
- 로컬 PC에서 Spring 애플리케이션 docker 컨테이너로 실행한 결과
- 테스트 방식: 500 → 1,000 → 2,000 → 5,000 → 10,000 → 15,000명 동시 접속 독립적 발생, 각 구간에서 CONNECTED까지 도달하는 성공률과 초기 연결 지연 측정
- 지표 설명:
  - `ws_connecting`: TCP 3way handshake 연결 및 HTTP Upgrade 완료까지  시간
  - `ws_connect_time`: WebSocket 연결 이후 STOMP 초기화가 완료될 때까지의 시간(`CONNECTED` 될 때까지의 시간)

### 문제 상황
- __TCP 3way Handshake 및 accept 단계 실패 발생__
  - burst 상황에서 WebSocket 연결 지연 급증 및 성공률 급락
  - 일부 연결은 STOMP `CONNECTED` 이전 단계에서 실패했고, OS 레벨 에러(`No file descriptors available`)가 관측됨
    → 애플리케이션 로직 진입 이전(TCP 3way handshake/accept 구간)에서 병목이 발생했다고 판단

### 접근 방식
- 각 컨테이너는 별도의 커널을 갖지 않고, Host의 OS 커널을 공유하되, 프로세스 단위의 상한을 가짐 
  - File Descriptor(`ulimit -n`)
  - TCP accept queue (`somaxconn`)
  - TCP SYN backlog (`tcp_max_syn_backlog`)

- __File descriptor(ulimit) 상향__
  - 기존 `ulimit -n=512` 로 인해 `accept()` 단계에서 신규 소켓을 할당하지 못해 실패 발생
    → 목표 동접(15,000) 및 JVM/프로세스 기본 사용량을 고려해 20,000으로 설정
- __TCP backlog 확장 (SYN queue / accept queue)__
  - burst 상황에서 handshake 대기열이 부족해 drop이 발생 및 재전송으로 인한 지연 누적
    → accept queue(=`somaxconn` 상한)은 일시적 지연 완충 해소를 위해 4,096으로 설정
    → SYN queue(`tcp_max_syn_backlog`)는 네트워크 변동성을 고려해 8,192로 설정

### 결과
- __개선 전__

  <img width="630" height="200" alt="image" src="https://github.com/user-attachments/assets/0aad0b36-e92d-44da-ab66-a0e81995111e" />
  
- __FD(ulimit) 튜닝 결과__
  
  <img width="630" height="200" alt="스크린샷 2025-12-24 153531" src="https://github.com/user-attachments/assets/03a7d2b2-fd85-481d-b579-119418c750bb" />

  - __`No file descriptors available` 에러 제거__
  - __handshake 성공률 최대 3배 이상 개선__
    - 5,000 VUs: 48% → 100% (+51.6%p, 약 2.1배)
    - 10,000 VUs: 30% → 96.7% (+66.5%p, 약 3.2배)
    - 15,000 VUs: 신규 측정 가능(92.5%)
  - __초기 연결 지연 시간도 최대 79% 단축__
    - 5,000 VUs 기준 `ws_connecting`(TCP handshake + accept + Upgrade): 11.42s → 2.39s (약 79% 감소)
  - __10k~15k 구간 여전히 초 단위 지연 발생, 대기열(backlog) 부족 가능성 확인__

- __TCP backlog(somaxconn / tcp_max_syn_backlog) 튜닝 결과__

  <img width="630" height="200" alt="스크린샷 2025-12-24 153531" src="https://github.com/user-attachments/assets/6eeee09f-08cd-4220-ae26-589dc86999d6" />

  - __성공률 추가 개선__
    - 10,000 VUs: 96.7% → 99.18% (+2.46%p)
    - 15,000 VUs: 92.5% → 96.27% (+3.73%p)
  - __handshake 지연 추가 단축__
    - 5,000 VUs:
      - `ws_connecting`(TCP → HTTP Upgrade): 2.39s → 1.15s (약 52% 감소)
      - `ws_connect_time`(Websocket → STOMP CONNECTED): 3.63s → 1.67s (약 54% 감소)
    - 15,000 VUs:
      - `ws_connecting(avg)`(TCP → HTTP Upgrade): 10.76s → 7.44s (약 31% 감소)
      - `ws_connect_time(avg)`(Websocket → STOMP CONNECTED): 15.056s → 10.382s (약 31% 감소)


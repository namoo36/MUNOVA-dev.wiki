
## 1. 목표
- 메시지 처리 비용을 제외한 상태에서 TCP 연결 수립 구간에서의 대규모 동시 연결 처리 한계 검증<br>
  (TCP 3-way handshake → HTTP Upgrade → STOMP CONNECTED)
- 로컬 환경에서 **최대 15,000명 동시 접속 유지**를 목표
> 본 테스트에서 동시 접속자 수 산정 기준은 [⚙️ 테스트 환경 및 성능 목표](https://github.com/namoo36/MUNOVA-dev/wiki/%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%84%B1%EB%8A%A5-%EB%AA%A9%ED%91%9C-%EB%B0%8F-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD) 문서를 따른다.
<br> 

## 2. 부하 테스트 시나리오 및 지표
### Phase 1. WebSocket Handshake 처리 능력
- __테스트 시나리오__:
  - 각 구간별 동시 접속 burst 발생
  - VUs: 500 → 1,000 → 2,000 → 5,000 → 10,000 → 15,000명
- __목적__:
  - 연결 수립 구간의 처리량 한계 확인

### Phase 2. WebSocket Load Test
- __테스트 시나리오__:
  - 점진적 ramp-up(30s) → 유지(1m) → ramp-down(30s)
  - VUs: 500 → 1,000 → 2,000 → 5,000 → 10,000 → 15,000명
- __목적__:
  - 지속적으로 유지 가능한 active WebSocket 세션 수

### 측정 지표
- `ws_connecting`: TCP 3-way handshake → HTTP Upgrade 완료까지의 시간
- `ws_connect_time`: WebSocket 연결 이후 STOMP `CONNECTED`까지의 시간
- `succeeded`: STOMP `CONNECTED`까지 도달한 비율


<br>

## 3. 문제 상황

### Phase 1. TCP 3way Handshake 및 accept 단계 실패 발생
- burst 상황에서 WebSocket 연결 지연 급증 및 성공률 급락
- 일부 연결은 STOMP `CONNECTED` 이전 단계에서 실패했고, OS 레벨 에러(`No file descriptors available`)가 관측됨 <br>
  → 애플리케이션 로직 진입 이전(TCP 3way handshake/`accept()` 구간)에서 병목이 발생했다고 판단

  <img width="800" height="100" alt="NoFD" src="https://github.com/user-attachments/assets/80d1607a-8c2a-407d-8df5-1f98c9608f13" />

### Phase 2. 대기 후 실패
- 일부 연결만 `CONNECTED` 까지 도달, 나머지는 `connecting` 상태로 오래 대기하다가 `timeout`
- 세션 유지 시간(`session_duration`)이 목표보다 짧게 측정됨
<br>

## 4. 접근 방식
- TCP 연결 수립 파이프라인을 단계별로 분해하여 접근해 WebSocket 연결 파이프라인에서 앞단 병목부터 제거하는 방식으로 접근했다.
- 각 컨테이너는 별도의 커널을 갖지 않고, Host의 OS 커널을 공유하되, 프로세스 단위의 제한은 컨테이너 내부 설정을 따름

단계 | 병목 가설 | 제어 지표
-- | -- | --
SYN 수신 | SYN backlog 부족으로 handshake 지연/재전송 | `tcp_max_syn_backlog`
Handshake 완료 | accept queue 포화로 완료 지연 | `somaxconn`, `acceptCount`
accept 처리 | 애플리케이션 수용 한계로 accept 지연 | `maxConnections`
자원 할당 | FD 부족으로 accept 실패 | `ulimit -n`

<br>

### Phase 1. Handshake 병목 제거 접근
#### File descriptor(ulimit) 상향
- 가정
  - `No file descriptors available` 에러 → `accept()` 호출 시 신규 소켓에 대한 FD 할당 실패
- 설정
  - 목표 동접자 수(15,000) 및 JVM/프로세스 기본 사용량을 고려해 20,000으로 설정
  - `ulimit -n = 20000`

#### TCP backlog 튜닝
- 가정
  - FD 문제 제거 후 handshake 성공률은 높아졌으나 `ws_connecting` 지연 여전히 발생
  - handshake 완료 속도 > `accept()` 속도 때문에 커널 큐가 포화된 것으로 판단
- 설정
  - accept queue 실제 크기 = `min(listen(backlog), net.core.somaxconn)`
  - accept queue는 일시적 지연 완충 해소를 위해 4,096으로 설정
  - `net.core.somaxconn = 4096`
  - Tomcat acceptCount = 4096 (listen backlog 힌트값 역할)

#### SYN backlog 튜닝
- 가정
  - `SYN` 단계에서 재전송 및 handshake 지연이 누적될 경우 초기 연결이 급격히 느려짐
- 설정
  - 



- __TCP backlog 확장 (SYN queue / accept queue)__
  - burst 상황에서 handshake 완료 속도 > accept() 속도
  - accept queue가 완충 역할을 하지 못해 대기열이 부족으로 ACK 재전송, connect timeout 발생
    → accept queue(=`somaxconn` 상한)은 일시적 지연 완충 해소를 위해 4,096으로 설정
    → SYN queue(`tcp_max_syn_backlog`)는 네트워크 변동성을 고려해 8,192로 설정



## 5. 결과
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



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

## 3. 단계별 병목 및 해결
WebSocket 연결 및 유지 실패 문제를 TCP 연결 수립 파이프라인을 단계별로 분해하여, 앞단 병목부터 순차적으로 제거하는 방식으로 접근하였다. 각 컨테이너는 별도의 커널을 갖지 않고, Host의 OS 커널을 공유하며 프로세스 단위의 제한은 컨테이너 내부 설정을 따른다.

<br>

### ⚙️ Phase 1. 연결 수립(Handshake) 실패 → 커널/OS 병목 제거
#### 문제 상황
- burst 상황에서 WebSocket 연결 지연 급증 및 성공률 급락
- 일부 연결은 STOMP `CONNECTED` 이전 단계에서 실패했고, OS 레벨 에러(`No file descriptors available`)가 관측됨 <br>
  → 애플리케이션 로직 진입 이전(TCP 3way handshake/`accept()` 구간)에서 병목이 발생했다고 판단

  <img width="800" alt="NoFD" src="https://github.com/user-attachments/assets/80d1607a-8c2a-407d-8df5-1f98c9608f13" />

#### 병목 요약

단계 | 병목 | 제어 지표
-- | -- | --
FD 할당 | FD 부족으로 accept() 실패 | `ulimit -n`
Handshake 완료 | accept queue 포화로 완료 지연 | `net.core.somaxconn`, `acceptCount`
SYN 수신 | SYN backlog 부족으로 재전송/지연 | `tcp_max_syn_backlog`

<br>

#### Phase 1-1. File descriptor(ulimit) 상향
- __접근__
  - `No file descriptors available` 에러 → `accept()` 호출 시 신규 소켓에 대한 FD 할당 실패로 인한 것으로 판단
- __설정__
  - 목표 동접자 수(15,000) 및 JVM/프로세스 기본 사용량을 고려해 20,000으로 설정
  - `ulimit -n = 20000`

#### Phase 1-2. accept queue(backlog) 확장
- __접근__
  - FD 문제 제거 후 handshake 성공률은 높아졌으나 `ws_connecting` 지연 여전히 발생
  - handshake 완료 속도 > `accept()` 속도 때문에 커널 큐가 포화된 것으로 판단
- __설정__
  - accept queue 실제 크기 = `min(listen(backlog), net.core.somaxconn)`
  - accept queue는 일시적 지연 완충 해소를 위해 4,096으로 설정
  - `net.core.somaxconn = 4096`
  - `acceptCount = 4096` (listen backlog 값)

#### Phase 1-3. SYN backlog 튜닝
- __접근__
  - `SYN` 단계에서 재전송 및 handshake 지연이 누적될 경우 초기 연결이 급격히 느려짐
- __설정__
  - SYN backlog가 accept queue보다 작으면 SYN 단계에서 먼저 병목이 발생하기 때문에 최소한 accept queue보다 크기가 커야 함.
  - handshake 지연과 SYN 재전송 변동성의 완충을 위해 `somaxconn`의 2배 값인 8,192로 설정함
  - `tcp_max_syn_backlog = 2 × 4096 = 8192`

<img width="400" alt="os" src="https://github.com/user-attachments/assets/d8a0f906-c9fa-4cd1-a1b6-1b4c412b0889" />
  <br> 
<img width="250" alt="acceptCount" src="https://github.com/user-attachments/assets/12d21d4d-18d7-4b91-a4a9-b5dea01c7531" /> 

<br><br>

### ⚙️ Phase 2. 연결 유지 상한
#### 문제 상황
- 일부만 `CONNECTED`까지 도달, 나머지는 `connecting` 상태로 대기하다 `timeout`
- `session_duration`이 목표보다 짧게 측정됨
- `succeeded`가 특정 수치(8,192)에서 정체되는 패턴 관측

#### 병목 요약

단계 | 병목 | 제어 지표
-- | -- | --
accept 처리/동시 유지 | Tomcat이 동시에 유지 가능한 연결 상한에 도달 | `maxConnections`

#### Phase 2-1. `maxConnections` 확장
- __가정__ 
  - Tomcat 기본 `maxConnections=8192` 가 동시 유지 상한을 만들어 `succeeded` 정체 유발
- __설정__
  - 목표 동접자 수(15,000)를 고려해 20,000으로 설정
  - maxConnections = 20000

<img width="250" alt="maxconnectino" src="https://github.com/user-attachments/assets/7f1021ba-213a-4629-b0fe-6d520fb5ab4a" />

<br><br>

## 5. 결과
### 📌 Phase 1. WebSocket 연결 성능 개선 결과

#### 개선 전

<img width="600" alt="image" src="https://github.com/user-attachments/assets/0aad0b36-e92d-44da-ab66-a0e81995111e" />
  
#### FD(`ulimit`) 튜닝 결과
  
<img width="600" alt="스크린샷 2025-12-24 153531" src="https://github.com/user-attachments/assets/03a7d2b2-fd85-481d-b579-119418c750bb" />


#### 비교 요약

VUs | 지표 | 개선 전 | 개선 후 | 변화
-- | -- | -- | -- | --
5,000 | `succeeded` | 48.36% (2,582) | 100% (5,000) | +51.64%p
10,000 | `succeeded` | 30.18% (3,018) | 96.72% (9,672) | +66.54%p (≈3.2배)
15,000 | `succeeded` | 측정 불가 | 92.54% (13,882) | 신규 측정
5,000 | `ws_connecting` (avg) | 11.42s | 2.39s | -79%
10,000 | `ws_connecting` (avg) | 13.26s | 4.68s | -64.7%


#### 해석
- __`No file descriptors available` 에러 제거__
- __handshake 성공률 최대 3배 이상 개선__
- __초기 연결 지연 시간 최대 79% 단축__
  - 5,000 VUs 기준 `ws_connecting`(TCP handshake + accept + Upgrade): 11.42s → 2.39s (약 79% 감소)
- __10k~15k 구간에서는 여전히 초 단위 지연 발생, 큐(backlog) 병목가능성 확인__

#### TCP backlog(somaxconn / tcp_max_syn_backlog) 튜닝 결과

<img width="600" alt="스크린샷 2025-12-24 153531" src="https://github.com/user-attachments/assets/6eeee09f-08cd-4220-ae26-589dc86999d6" />

#### 비교 요약

VUs | 지표 | backlog 튜닝 전 | backlog 튜닝 후 | 변화
-- | -- | -- | -- | --
5,000 | ws_connecting (avg) | 2.39s | 1.15s | -51.9%
5,000 | ws_connect_time (avg) | 3.633s | 1.675s | -53.9%
10,000 | succeeded | 96.72% | 99.18% | +2.46%p
15,000 | succeeded | 92.54% | 96.27% | +3.73%p
15,000 | ws_connecting (avg) | 10.76s | 7.44s | -30.9%


#### 해석
- SYN backlog 및 accept queue 확장으로 burst 초입의 handshake 재전송/지연 완화
- `ws_connecting`, `ws_connect_time` 추가로 감소

#### 결론 
> TCP handshake 및 accept 단계에서의 커널 큐 병목을 제거하였다. 그 결과, 목표 동접(15,000)에서도 대부분의 연결이 `CONNECTED`까지 도달할 수 있는 상태가 되었으며, 이후 병목은 커널이 아닌 애플리케이션 레벨로 이동하였다.

### Phase 2. 연결 유지(Active Session) 성능 개선 결과
#### 개선 전
- 10,000 VUs 이상에서 `succeeded`가 8,191 근처에서 정체
- `session_duration`이 hold 시간을 넘기지 못함

<img width="600" alt="load 개선전" src="https://github.com/user-attachments/assets/12e17eca-1c12-47d0-9863-b96747cd395d" />

#### `maxConnections` 튜닝 후 결과

<img width="600" alt="maxconnection" src="https://github.com/user-attachments/assets/0996cdf3-7c53-468e-8d91-4c2768a0e334" />

#### 비교 요약

VUs | 지표 | 개선 전 | 개선 후 | 변화
-- | -- | -- | -- | --
10,000 | succeeded | 81.91% (8,191) | 100% (10,000) | +18.09%p
15,000 | succeeded | 54.60% (8,191) | 100% (15,000) | +45.40%p
10,000 | session_duration | 1m16s | 1m30s | 목표 충족
15,000 | session_duration | 56.29s | 1m30s | 목표 충족
18,000 | succeeded | 측정 불가 | 90.81% (16,347) | 한계 구간 진입

#### 해석
- 성공한 연결만 통계에 포함되며 ws_connect_time이 오히려 감소한 것처럼 보였으나, 이는 CONNECT 성공한 소수 세션만 측정되었기 때문
- succeeded 정체 지점이 Tomcat 기본 maxConnections=8192와 정확히 일치
  → 커널 병목이 아닌 애플리케이션 동시 연결 상한 문제로 판단

## 요약
- STOMP 서버에 최대 15,000개의 동시 접속을 걸어 연결 단계의 병목을 계층별로 확인
- FD 한도 → TCP 대기열 → Tomcat 최대 연결 수 순서로 조정
- 점진 접속 기준 15,000개 연결 100% 수립 및 90초 유지, burst 기준 96.27% 성공

<br>

## 1. 목표
- 메시지 처리 비용을 제외한 상태에서 연결 수립 구간(TCP 3-way handshake → HTTP Upgrade → STOMP CONNECTED)에서의 대규모 동시 연결 및 유지 능력만을 검증하는 것을 목표로 진행하였습니다. STOMP CONNECTED 이후 메시지는 전송하지 않으며, Load Test에서는 세션을 idle 상태로 유지하도록 진행했습니다.
- 로컬 환경에서 **최대 15,000개의 동시 연결을 안정적으로 수립 및 유지**할 수 있는지를 목표로 했습니다.

> 본 테스트에서 테스트 환경 및 동시 접속자 수 산정 기준은 [⚙️ 테스트 환경 및 성능 목표](https://github.com/namoo36/MUNOVA-dev/wiki/%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%84%B1%EB%8A%A5-%EB%AA%A9%ED%91%9C-%EB%B0%8F-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD) 문서의 기준을 따릅니다.
<br> 

## 2. 부하 테스트 시나리오 및 지표
### Burst Test: WebSocket Handshake 처리 능력
- __테스트 시나리오__:
  - 각 구간별 동시 접속 burst 발생
  - 각 VU는 STOMP `CONNECTED` 수신 직후 연결 종료 → 연결 수립 처리량을 보는 테스트로, 동시에 열려 있는 연결 수는 VUs보다 적음
  - VUs: 500 → 1,000 → 2,000 → 5,000 → 10,000 → 15,000명
- __목적__:
  - 연결 수립 구간의 처리량 한계 확인
  - 서버 재시작·배포 직후 끊겼던 사용자가 한꺼번에 재접속하는 상황을 가정

### Load Test: WebSocket 동시 연결 유지
- __테스트 시나리오__:
  - 점진적 ramp-up(30s) → 유지(1m) → ramp-down(30s)
  - 각 세션은 연결 후 90초(ramp-up 30s + 유지 1m) 동안 유지한 뒤 종료 → 유지 구간 1분 동안 전체 VUs가 동시에 연결된 상태
  - VUs: 1,000 → 2,000 → 5,000 → 10,000 → 15,000명 (튜닝 후 18,000명 추가)
- __목적__:
  - 지속적으로 유지 가능한 active WebSocket 세션 수

### 측정 지표

단계 | 지표 | 의미
-- | -- | --
WebSocket 연결 | `ws_connecting` |TCP 3-way handshake → HTTP Upgrade 완료까지의 시간
STOMP 연결 | `ws_connect_time` | HTTP Upgrade 완료 → STOMP `CONNECTED` frame 수신까지의 시간
세션 유지 | `session_duration` | 세션이 유지된 시간 (목표 90초)
연결 성공 | `succeeded` | STOMP `CONNECTED`까지 도달한 비율


<br>

## 3. 단계별 병목 및 접근
WebSocket 연결 및 유지 실패 문제를 TCP 연결 수립 단계 별로 분리하여 분석하고, 앞단 병목부터 순차적으로 제거하는 방식으로 접근하였습니다. 
본 테스트는 Docker 환경에서 수행되었으며, 연결 수립 단계의 병목은 `docker-compose`를 통해 컨테이너에 적용한 커널 파라미터(`sysctls`)로 조정하였고, 동시 연결 상한은 애플리케이션(Tomcat) 설정을 통해 분리하여 개선하였습니다.

WebSocket 단계별 내부 동작에 대한 정리 자료와 단계별 병목 지점 분석 및 제어 지표들에 대한 자세한 내용은 아래 문서에 정리해두었습니다.
> → [📚 WebSocket (STOMP) 기본 구조 & 메시지 흐름](https://github.com/namoo36/MUNOVA-dev/wiki/%5B%EC%9D%B4%EB%A1%A0%5D-WebSocket-(STOMP)-%EA%B8%B0%EB%B3%B8-%EA%B5%AC%EC%A1%B0-&-%EB%A9%94%EC%8B%9C%EC%A7%80-%ED%9D%90%EB%A6%84) <br>
> → [📚 WebSocket 연결 수립 단계 병목 포인트 분석 및 제어 지표](https://github.com/namoo36/MUNOVA-dev/wiki/%5B%EB%B6%84%EC%84%9D%5D-WebSocket-%EC%97%B0%EA%B2%B0-%EC%88%98%EB%A6%BD-%EB%8B%A8%EA%B3%84-%EB%B3%91%EB%AA%A9-%ED%8F%AC%EC%9D%B8%ED%8A%B8-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EC%A0%9C%EC%96%B4-%EC%A7%80%ED%91%9C) <br>

<br>

## 3-1. TCP/Handshake 단계 병목 분석 및 커널/OS 튜닝
### 1) 문제 상황
- burst 구간에서 WebSocket 연결 지연 급증, 일부 연결은 `STOMP CONNECTED` 이전 단계에서 실패
- 서버 로그에서 OS 레벨 에러(`No file descriptors available`)가 확인되어, 애플리케이션 로직 진입 이전(`TCP 3-way handshake` / `accept()` 구간)에서 병목이 발생했을 가능성이 높다고 판단됨

  <img width="800" alt="NoFD" src="https://github.com/user-attachments/assets/80d1607a-8c2a-407d-8df5-1f98c9608f13" />

<br>

### 2) 원인 분석

__① File Descriptor 부족__
- `No file descriptors available` 에러는 OS가 새 소켓을 위한 FD를 할당하지 못할 때 발생하는 에러로, `accept()` 호출 시 신규 소켓에 대한 FD 할당에서 실패해 `WebSocket handshake` 단계에서 일부 연결이 처리되지 못했을 가능성이 있음
- 컨테이너의 FD 한도(`ulimit -n`)가 목표 동접자 수(15,000)보다 크게 낮은 기본값임을 확인

__② accept queue(backlog) 포화__
- 초기 연결 지연(`ws_connecting`)의 급증은 handshake 완료 속도가 `accept()` 처리 속도보다 빠를 경우 커널의 `accept queue`가 포화되면서 연결 요청이 지연되거나 일부 요청이 실패하면서 발생할 수 있음
- `accept queue` 크기를 결정하는 `net.core.somaxconn`, `acceptCount` 설정값을 확인

__③ SYN backlog 부족__
- SYN 단계에서 재전송 또는 `handshake` 지연이 발생하면 초기 연결 수립이 느려짐
- 초기 burst 구간에서 handshake 지연 현상이 관찰된 것을 근거로, SYN backlog 부족도 영향을 미쳤을 가능성이 있음

__병목 요약__

단계 | 병목 | 제어 지표
-- | -- | --
FD 할당 | FD 부족으로 accept() 실패 | `ulimit -n`
Handshake 완료 | accept queue 포화로 완료 지연 | `net.core.somaxconn`, `acceptCount`
SYN 수신 | SYN backlog 부족으로 재전송/지연 | `tcp_max_syn_backlog`

<br>

### 3) 개선

__① File Descriptor 상향__
- 목표 동접자 수(15,000) 및 JVM/프로세스 기본 사용량을 고려해 20,000으로 설정
- 신규 소켓 생성 실패 제거
- `ulimit -n = 20000`

__② accept queue(backlog) 확장__
- `accept queue` 실제 크기 = `min(listen(backlog), net.core.somaxconn)`
- `accept queue`는 일시적인 burst 구간에서 발생할 수 있는 연결 지연을 완충하기 위해 4,096으로 설정
- `net.core.somaxconn = 4096`
- `acceptCount = 4096` (listen backlog 값)

__③ SYN backlog 튜닝__
- `SYN backlog`가 `accept queue`보다 작으면 `SYN` 단계에서 먼저 병목이 발생하기 때문에 최소한 `accept queue`보다 크기가 커야 함
- handshake 지연과 `SYN` 재전송 변동성의 완충을 고려했을 때 `somaxconn` 대비 2배 수준으로 조정
- `tcp_max_syn_backlog = 2 × 4096 = 8192`

<img width="400" alt="os" src="https://github.com/user-attachments/assets/d8a0f906-c9fa-4cd1-a1b6-1b4c412b0889" />
<br> 
<img width="250" alt="acceptCount" src="https://github.com/user-attachments/assets/12d21d4d-18d7-4b91-a4a9-b5dea01c7531" /> 

<br><br>

### 4) 결과 

#### ① 개선 전

<img width="600" alt="image" src="https://github.com/user-attachments/assets/ceaf7d44-d977-48a8-ab19-7a567241766c" />


- `succeeded` : 5,000 VUs 51.64%, 10,000 VUs 30.18%
- `ws_connecting` 지연 : 평균 13.26s (10,000 VUs)  

<br> 

#### ② FD(`ulimit`) 튜닝 결과
  
  <img width="600" alt="스크린샷 2025-12-24 153531" src="https://github.com/user-attachments/assets/03a7d2b2-fd85-481d-b579-119418c750bb" />

- __`No file descriptors available` 에러 제거__
- __STOMP CONNECTED 기준 성공률 약 3.2배 개선 (10,000 VUs)__
- __초기 연결 지연 시간 79% 단축 (5,000 VUs)__

<br>

__비교 요약__

VUs | 지표 | 개선 전 | 개선 후 | 변화
-- | -- | -- | -- | --
5,000 | `succeeded` | 51.64% (2,582) | 100% (5,000) | +48.36%p
10,000 | `succeeded` | 30.18% (3,018) | 96.72% (9,672) | +66.54%p (≈3.2배)
15,000 | `succeeded` | 측정 불가 | 92.54% (13,882) | -
5,000 | `ws_connecting` (avg) | 11.42s | 2.39s | -79%
10,000 | `ws_connecting` (avg) | 13.26s | 4.68s | -64.7%
<br>


#### ③ TCP backlog 튜닝 결과

<img width="600" alt="image" src="https://github.com/user-attachments/assets/495f4e7a-5695-4a7d-8a5e-26e6ae0b629f" />


- __SYN backlog 및 accept queue 확장으로 burst 초입의 handshake 재전송/지연 완화__
- __`ws_connecting`, `ws_connect_time` 지표 감소__

<br>

__비교 요약__

VUs | 지표 | backlog 튜닝 전 | backlog 튜닝 후 | 변화
-- | -- | -- | -- | --
5,000 | `ws_connecting` (avg) | 2.39s | 1.15s | -51.9%
5,000 | `ws_connect_time` (avg) | 3.633s | 1.675s | -53.9%
10,000 | `succeeded` | 96.72% | 99.18% | +2.46%p
15,000 | `succeeded` | 92.54% | 96.27% | +3.73%p
15,000 | `ws_connecting` (avg) | 10.76s | 7.44s | -30.9%

<br>

#### ④ 결론
- TCP handshake 및 `accept()` 단계에서 발생했던 커널/OS 레벨 병목은 `FD`, `accept queue`, `SYN backlog` 튜닝으로 완화했습니다.
- 목표 동접(15,000)에서도 대부분(96.27%)의 연결이 `CONNECTED`까지 정상적으로 도달하는 것을 확인했습니다.
- 다만 10,000~15,000 VUs 구간에서는 연결 지연(`ws_connecting`)이 여전히 수 초 단위로 발생했으며, 이 테스트에서는 그 원인을 특정하지 못했습니다.
<br>

## 3-2. WebSocket 동시 연결 유지 한계 분석
### 1) 문제 상황
- burst 테스트는 `CONNECTED` 직후 연결을 종료해 드러나지 않았으나, 연결을 90초 동안 유지하는 Load Test에서 아래 현상이 나타남
- 일부만 `CONNECTED`까지 도달, 나머지는 `connecting` 상태로 대기하다 `timeout` 발생
- `session_duration`이 목표보다 짧게 측정됨
- `succeeded`가 특정 수치(8,191)에서 정체되는 패턴 관측

### 2) 원인 분석
- Tomcat 기본 설정 값인 `maxConnections=8192`가 동시 유지 가능한 연결 수 상한을 만들어 `succeeded` 지표 정체 발생
- `ws_connect_time`은 성공한 연결만 집계되어 실제보다 짧게 측정되고, `session_duration`은 일찍 종료된 실패 연결이 평균에 포함되어 목표(90s)보다 짧게 측정됨

### 3) 개선
- 목표 동접자 수(15,000)를 고려하여 `maxConnections`를 20,000으로 조정
- `maxConnections=20000`

<img width="320" alt="maxconnectino" src="https://github.com/user-attachments/assets/7f1021ba-213a-4629-b0fe-6d520fb5ab4a" />

<br>

### 4) 결과
#### ① 개선 전

<img width="600" alt="image" src="https://github.com/user-attachments/assets/3fa6294e-1194-4b3c-847f-ff85aea7c28b" />

- 10,000 VUs 이상에서 `succeeded`가 8,191 근처에서 정체
- `session_duration`이 목표 hold 시간(90s)을 넘기지 못함
- 일부 구간에서 `ws_connect_time`이 오히려 감소한 것처럼 보이나, 이는 성공한 연결만 통계에 포함된 편향 때문
- succeeded 정체 지점이 Tomcat 기본 `maxConnections=8192`와 정확히 일치

#### ② `maxConnections` 튜닝 결과

<img width="600" alt="maxconnection" src="https://github.com/user-attachments/assets/0996cdf3-7c53-468e-8d91-4c2768a0e334" />

- 10,000~15,000 VUs에서도 모든 연결이 성공적으로 `CONNECTED` 상태에 도달 
- `session_duration`이 목표 hold 시간(90s)을 충족하여, WebSocket 세션 유지 상한 문제가 해소됨
- 18,000 VUs 구간에서는 연결 성공 건수가 16,347(90.81%)에서 정체. 부하를 발생시킨 macOS의 기본 임시 포트 범위(49152~65535, 16,384개)와 거의 같은 값으로, 서버가 아닌 부하 발생기의 포트 고갈로 추정

<br>

__비교 요약__

VUs | 지표 | 개선 전 | 개선 후 | 변화
-- | -- | -- | -- | --
10,000 | succeeded | 81.91% (8,191) | 100% (10,000) | +18.09%p
15,000 | succeeded | 54.60% (8,191) | 100% (15,000) | +45.40%p
10,000 | session_duration | 1m16s | 1m30s | 목표 달성
15,000 | session_duration | 56.29s | 1m30s | 목표 달성
18,000 | succeeded | 측정 불가 | 90.81% (16,347) | 부하 발생기 포트 한계(추정)

<br>

#### ③ 결론
- WebSocket 대규모 동시 접속에서 발생하는 연결 실패는 `FD` → `TCP backlog` → `Tomcat` 동시 연결 상한으로 이어지는 단계별 병목으로 발생한 것을 확인했습니다.
- 각 단계별 개선(`FD` 상향 → `TCP backlog` 확장 → `maxConnections` 확장)으로 목표 동접 15,000 VUs에서도 모든 연결이 성공적으로 `CONNECTED` 상태에 도달하고, `session_duration`도 목표 hold 시간(90s)을 충족함을 확인했습니다.
- 18,000 VUs 구간의 성공률 하락(90.81%)은 부하 발생기의 임시 포트 수(16,384개)에 막힌 것으로 추정되어, 이 환경에서는 서버의 실제 상한을 측정하지 못했습니다. 그 이상을 확인하려면 부하 발생기의 포트 범위를 넓히거나 부하 발생기를 여러 대로 나눠야 합니다.

<br>

## 4. 테스트의 한계

### 1) 부하 발생기와 서버를 같은 로컬 머신에서 실행
- 측정된 연결 지연에 부하 발생기(k6) 자체의 자원 경합이 섞여 있을 수 있음
- 18,000 VUs 구간은 부하 발생기의 임시 포트 수에 막혀 서버의 실제 상한을 확인하지 못함

### 2) 큐 포화를 직접 확인하지 못함
- `accept queue`, `SYN backlog` 포화는 설정값과 튜닝 전후의 결과 변화로 추정한 것
- 커널 통계(큐 overflow, SYN drop 횟수)로는 확인하지 못함

### 3) 설정을 묶어서 조정
- `somaxconn`, `acceptCount`, `tcp_max_syn_backlog`를 한 번에 변경
- 각 설정의 개별 효과는 구분할 수 없음

### 4) burst 15,000 VUs의 잔여 지연 원인 미특정
- 튜닝 후에도 연결 실패(3.73%)와 평균 7.44s의 연결 지연이 남음
- 서버 측 지연인지 부하 발생기 측 지연인지 분리하지 못함
- 평균 연결 지연이 5,000 VUs(1.15s)와 10,000 VUs(4.29s) 사이에서 크게 늘어난 점으로 보아 Tomcat `maxConnections`(8,192) 대기가 원인일 가능성이 있으나, `maxConnections` 확장 후 burst 테스트를 다시 수행하지 않아 확인하지 못함

### 5) 유지 테스트의 범위
- 메시지를 주고받지 않는 idle 연결을 90초 동안 유지한 결과
- 메시지 송수신 시의 자원 사용(메모리, 스레드)은 이 테스트에서 다루지 않음

<br>

## 5. 다음 단계

이번 테스트를 통해 TCP 연결 수립부터 WebSocket(STOMP) `CONNECTED` 단계까지의 커널 및 애플리케이션 레벨 병목을 단계적으로 해소하고, 점진적으로 접속하는 조건에서 15,000개의 동시 연결을 90초 동안 유지할 수 있음을 확인하였습니다. 접속이 한꺼번에 몰리는 burst 조건에서는 15,000 VUs 기준 96.27%가 연결에 성공했습니다.

연결 수립 단계에 대한 검증이 완료됨에 따라, 이후 테스트에서는 실제 메시지 전송 및 처리 경로의 병목을 분석하여 전체 메시지 흐름에 대한 안정성 및 성능을 평가했습니다.

> → [Phase 2. RSocket(Netty) vs STOMP(Tomcat) 비교](https://github.com/namoo36/MUNOVA-dev/wiki/Phase-2.-RSocket(Netty)-vs-STOMP(Tomcat)-%EB%B9%84%EA%B5%90)
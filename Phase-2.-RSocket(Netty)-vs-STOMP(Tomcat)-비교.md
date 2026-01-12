
## 1. 목표
- WebSocket 기반 STOMP(Tomcat) 방식과 RSocket(Netty) 기반 메시지 전달 방식의 처리 성능 및 안정성을 비교·검증하고 실제 서비스 환경에서 채팅 인프라의 구조를 결정하기 위한 근거를 확보고자 합니다.
- 실제 서비스 환경을 가정해, 최대 3,000명의 동시 사용자가 참여하는 **1:1 채팅방 생성 → 메시지 전송 → DB 저장 → 메시지 정상 전달**까지의 전체 흐름이 안정적으로 유지되는지 확인해 운영 가능 범위를 정의하는 것을 목표로 합니다.

> 본 테스트에서 동시 접속자 수 산정 기준은 [⚙️ 테스트 환경 및 성능 목표](https://github.com/namoo36/MUNOVA-dev/wiki/%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%84%B1%EB%8A%A5-%EB%AA%A9%ED%91%9C-%EB%B0%8F-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD) 문서의 기준을 따릅니다.
<br> 

## 2. 부하 테스트 시나리오 및 지표
__테스트 시나리오__
- 각 WebSocket 세션은 연결 완료 후 **초당 1회 메시지를 전송**하도록 구성
- 사용자 ramp-up(30s) → 유지(60s동안 메시지 초당 1회 전송) → ramp-down(30s)
- 1:1 채팅방 생성 → 메시지 1초 1회 전송 → 응답 수신
- VUs: 1,000 → 1,500 → 2,000 → 3,000

__목적__ <br>

대규모 WebSocket 동시 연결 환경에서 STOMP + Servlet(Tomcat) 구조와 RSocket + Netty 기반 구조의 성능 특성을 정량적으로 검증하는 것을 목적으로 하며, 이를 위해 다음 항목들을 비교합니다.
- 연결 안정성: 고부하 상황에서 세션이 얼마나 안정적으로 유지되는지
- 메시지 처리 지연(Latency): 메시지 송신 → 서버 처리 → 수신까지 구간별 지연
- 처리량(Throughput): 단위 시간당 처리 가능한 메시지 양
- 오류 / 손실률: timeout, 메시지 유실, 서버 오류 발생 비율


### 측정 지표

단계 | 지표 | 의미
-- | -- | --
채팅방 생성 | `HTTP_req_failed` | 1:1 채팅방 생성 요청 시 병목 발생
메시지 전송 | `msg_send_latency` | 클라이언트 → 서버 메시지 전송 지연 시간
DB 처리 | `db_commit_time` | 메시지 insert 완료까지 시간
전달 완료 | `delivery_latency` | 서버 처리 → 상대방 수신까지 시간
총 처리 | `e2e_latency` | Send → DB 저장 → 수신 완료까지 전체 시간
성공률 | `succeeded` | End-to-End 성공 비율
안정성 | `session_duration` | 세션 유지 지속 시간
오류 | `failed` | timeout · dropped · server error 비율


<br>

## 3. 단계별 병목 및 접근
STOMP + Servlet 기반 구조에서 WebSocket 연결 후, 1:1 채팅방 생성 및 메시지 전송이 동시에 발생하는 환경을 대상으로 수행되었습니다. 테스트 결과, 사용자 수가 증가함에 따라 HTTP 요청 실패율과 메시지 처리 지연이 급격하게 증가했으며, 해당 현상이 어떤 지점에서 발생했는지를 시스템 레이어 별로 분석하였습니다.

### __3-1. WebSocket & Application Layer__
- VUs 증가에 따라 `HTTP_req_failed` 비율이 급격히 상승
- 특히 채팅방 생성 및 메시지 저장 API 처리 실패 비율이 집중적으로 증가
- 모니터링 결과 CPU 사용률 급증, Thread가 `DB Connection` 대기로 `Blocking` → Thread Pool Max 도달
- WebSocket 세션 수는 정상적으로 유지됨(File Descriptor / Heap Memory 모두 안정적이며 Peak 미도달) <br>
  
> 📌 __*병목은 WebSocket 연결 자체가 아닌, 연결 이후 처리되는 HTTP + DB + Blocking 구조에서 발생했다고 판단*__

<img width="600" alt="image" src="https://github.com/user-attachments/assets/059342c8-cb9a-43ef-bd31-fe1799fd4444" />

<br> <br> 

### 3-2. 채팅방 생성 단독 수행 결과 
- 채팅방 생성만 단독 수행했을 때 Latency도 크지 않고 실패율도 0%로 유지되었음
- 아래 표는 채팅방 단독 생성 결과

VUs | HTTP_req_failed | APILatency (avg)
-- | -- | --
1,000 | 0 | 18.55ms
1,500 | 0 | 29.43ms
2,000 | 0 | 385.24ms
<br>

> 📌__*채팅방 생성 API 자체는 고부하를 견딜 수 있었지만, 채팅방 생성 부터 메시지 전송 및 지속적인 DB Write 부하가 동시에 발생하면서 병목이 발생했다고 판단*__

<br>

### 3-3. DB Layer
- __커넥션 비효율__
  - MySQL 내부 메모리 사용은 안정적이며 OOM 위험 없음 → 메모리 병목 아님
  - `INSERT` + `COMMIT` 동일 패턴으로 증가 <br>
    → 대부분의 요청이 `WRITE` 중심 트랜잭션 <br>
    → 서비스 동작 구조와 유사 (채팅방 생성 시 다수 `INSERT` 수행 / 메시지 전송 시 `INSERT`+ `UPDATE` 수행)
  - `Com_select` 증가 → 채팅방 존재 여부 확인 / 참여자 및 방 정보 조회 등으로 `SELECT` 트래픽 증가
  - `Com_set_option` 증가 → 커넥션 생성·종료 반복 또는 Connection Pool 재사용 비효율 발생 <br>
> 📌 메모리 여유는 있지만, 커넥션 관리 및 Write 중심 트래픽 증가로 DB 부담이 증가했음을 확인

  <img width="600" alt="image (1)" src="https://github.com/user-attachments/assets/61a782ae-a6e3-46e6-b3ae-061550942185" />

<br><br>

- __Lock 경쟁 발생__
  - `write`, `update`, `read_key` 증가 → 읽기 / 쓰기 혼합 부하
  - `external_lock` 급증 → 동시 요청을 처리하지 못해 내부적으로 대기열 형성 <br>
> 📌 `SELECT` / `INSERT` / `UPDATE` 동시 폭주를 처리 못해서 InnoDB Lock 경쟁 발생, 처리 지연 발생

<br> 

- __Transaction 처리 오버헤드 증가__
  - `prepare` / `commit` 증가 → 동시에 처리해야 할 트랜잭션 수 증가
> 📌 Lock 경합 + Transaction Context Switching 누적으로 처리 지연 확대

  <img width="600" alt="image (2)" src="https://github.com/user-attachments/assets/2bf620e2-085c-4c6e-8819-22ebfdfad8b7" />







## 4. 결과

## 5. 다음 단계


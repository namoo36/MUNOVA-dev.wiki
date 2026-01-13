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
- `closeOutboundBufferForShutdown` 에러 발생
  <img width="800" alt="image (4)" src="https://github.com/user-attachments/assets/9c744e02-4793-4ed5-8989-bf22be9c7aca" />

- `keepalive` 지연 발생 → 일부 TCP 연결 종료
  <img width="800" alt="image (5)" src="https://github.com/user-attachments/assets/ad0dcc36-86db-46ec-a3e1-2d83835d469b" />


### 2) 접근
#### Backpressure 조정
- __접근__
  - 서버가 클라이언트가 처리할 수 있는 속도보다 메시지를 빨리 발행하면서 `Backpressure`가 제대로 작동하지 못하게 된 것으로 판단
  - 그 결과 `Outbound buffer` 포화로 메시지 `flush` 지연이 발생하면서 `Keepalive` 전송 지연 발생 → Netty에 의한 `closeOutboundBufferForShutdown` 호출로 TCP 연결 종료 발생
  - 이를 근거로 `Backpressure`를 조정, 서버가 클라이언트 처리 속도 범위 내에서만 메시지를 발행하도록 설계

- __설정__





#### Reactive 저장소 도입(MongoDB)
- __접근__

- __설정__


### 3) 결과 

#### 개선 전

<img width="600" alt="STOMP delivery" src="https://github.com/user-attachments/assets/7dc3a4a0-474e-4f60-a669-b200980d5d63" />

#### 개선 후




## 1. 목표
- WebSocket 기반 STOMP(Tomcat) 방식과 RSocket(Netty) 기반 메시징 방식의 메시지 처리 성능 및 안정성을 비교한다. 
- 최대 3,000명의 사용자의 1:1 채팅방 생성부터 메시지 전송 및 DB 저장, 메시지 정상 전달까지 일련의 과정이 일정 시간 동안 안정적으로 유지되는지 실제 서비스 흐름을 기준으로 성능을 테스트한다.

> 본 테스트에서 동시 접속자 수 산정 기준은 [⚙️ 테스트 환경 및 성능 목표](https://github.com/namoo36/MUNOVA-dev/wiki/%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%84%B1%EB%8A%A5-%EB%AA%A9%ED%91%9C-%EB%B0%8F-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD) 문서를 따른다.
<br> 

## 2. 부하 테스트 시나리오 및 지표
__테스트 시나리오__:
- 각 WebSocket 세션은 연결 완료 후 **초당 1회 메시지를 전송**하도록 구성
- 사용자 ramp-up(30s) → 유지(60s동안 메시지 초당 1회 전송) → ramp-down(30s)
- 1:1 채팅방 생성 → 메시지 1초 1회 전송 → 응답 수신
- VUs: 1,000 → 1,500 → 2,000 → 3,000
__목적__:
- 

### 측정 지표

단계 | 지표 | 의미
-- | -- | --
메시지 전송 | `msg_send_latency` | 클라이언트 → 서버 메시지 전송 완료
DB 처리 | `db_commit_time` | 메시지 insert 완료까지 소요
전달 완료 | `delivery_latency` | 서버 처리 → 상대방 수신까지 소요
총 처리 | `e2e_latency` | Send → DB 저장 → 수신 완료까지 전체 시간
성공률 | `succeeded` | End-to-End 성공 비율
안정성 | `session_duration` | 세션 유지 지속 시간
오류 | `failed` | timeout · dropped · server error 비율

<br>

## 3. 단계별 병목 및 접근
이번 테스트에서 메시지 처리 능력은 네트워크 연결 성능 문제보다, 메시지 처리 경로의 구조 차이에 의해 병목이 달라진다.


## 4. 결과

## 5. 다음 단계


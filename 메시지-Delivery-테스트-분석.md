
## 1. 목표
- 연결 수립 이후 단계인 메시지 전송 처리 한계를 검증하는 테스트로, 메시지 DB 저장 로직은 제외하고 1:1 채팅방에서 메시지 전달(latency / throughput) 성능만 측정한다.
- 로컬 환경에서 **최대 15,000개의 연결을 유지한 상태에서의 메시지 전송 및 수신 성능**을 검증한다.
> 본 테스트에서 동시 접속자 수 산정 기준은 [⚙️ 테스트 환경 및 성능 목표](https://github.com/namoo36/MUNOVA-dev/wiki/%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%84%B1%EB%8A%A5-%EB%AA%A9%ED%91%9C-%EB%B0%8F-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD) 문서를 따른다.
<br> 

## 2. 부하 테스트 시나리오 및 지표
__테스트 시나리오__:
- 각 WebSocket 세션은 연결 완료 후 **초당 1회 메시지를 전송**하도록 구성
- 점진적 ramp-up(20s) → 유지(20s) → ramp-down(20s)
- VUs: 5,000 → 8,000 → 15,000
__목적__:
- 연결 유지 상태에서의 메시지 전달 지연(latency) 및 처리량(throughput) 한계 확인

### 측정 지표
- `ws_connecting`: TCP 3-way handshake → HTTP Upgrade 완료까지의 시간
- `send_latency(avg)`: 클라이언트 메시지 → 서버 처리 → 클라이언트 응답 수신까지의 왕복 시간
- `msgs_sent / msgs_received`: 초당 메시지 송수신 처리량
- `data_sent / data_received` : 네트워크 대역폭 소모량
- `ws_sessions`: 연결된 WebSocket 세션 수(재연결 포함)

<br>

## 3. 단계별 병목 및 접근
WebSocket 연결 및 유지 실패 문제를 TCP 연결 수립 단계 별로 나누고, 앞단 병목부터 순차적으로 제거하는 방식으로 접근하였다. 
본 테스트는 Docker 환경에서 수행되었으며, 연결 수립 단계의 병목은 `docker-compose`를 통해 설정한 Host 커널 파라미터로, 동시 연결 상한은 애플리케이션(Tomcat) 설정으로 분리하여 개선하였다.

WebSocket 단계별 내부 동작에 대한 정리 자료와 단계별 병목 지점 분석 및 제어 지표들에 대한 자세한 내용은 아래 위키에 정리해두었다.
> → [📚 WebSocket (STOMP) 기본 구조 & 메시지 흐름](https://github.com/namoo36/MUNOVA-dev/wiki/%5B%EC%9D%B4%EB%A1%A0%5D-WebSocket-(STOMP)-%EA%B8%B0%EB%B3%B8-%EA%B5%AC%EC%A1%B0-&-%EB%A9%94%EC%8B%9C%EC%A7%80-%ED%9D%90%EB%A6%84) <br>
> → [📚 WebSocket 연결 수립 단계 병목 포인트 분석 및 제어 지표](https://github.com/namoo36/MUNOVA-dev/wiki/%5B%EB%B6%84%EC%84%9D%5D-WebSocket-%EC%97%B0%EA%B2%B0-%EC%88%98%EB%A6%BD-%EB%8B%A8%EA%B3%84-%EB%B3%91%EB%AA%A9-%ED%8F%AC%EC%9D%B8%ED%8A%B8-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EC%A0%9C%EC%96%B4-%EC%A7%80%ED%91%9C) <br>

<br><br>

## 5. 결과

## 6. 다음 단계


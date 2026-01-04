본 문서는 WebSocket(STOMP) 기반 서비스에서 대규모 동시 접속이 발생할 때 TCP 연결 수립 단계에서 발생할 수 있는 병목 지점과, 이를 제어하기 위해 사용되는 주요 커널/애플리케이션 레벨 지표들을 정리한 분석 기록이다.

## WebSocket 연결 수립 단계별 병목 지점 분해

<img width="1000" height="550" alt="munova (1)" src="https://github.com/user-attachments/assets/2d1e86b7-5281-4286-aa53-faee883aa415" />


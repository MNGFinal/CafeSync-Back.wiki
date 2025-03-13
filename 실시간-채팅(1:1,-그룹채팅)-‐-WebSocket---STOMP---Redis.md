## 📌 개요
- 실시간 채팅 메시지를 바로 MySQL(DB)에 저장하면 DB 부하가 발생할 수 있어서 조금 더 성능 개선의 방향이 없는 지 고민던중 Redis 를 도입하기로 하였음


## ❓ 왜 STOMP와 Redis를 활용했는가?
- **STOMP(WebSocket 메시지 브로커)**를 사용하여 실시간 채팅을 안정적으로 관리
- Redis를 메시지 캐시로 활용하여 성능 최적화
- Redis에 메시지를 먼저 저장 후, 일정 주기로 MySQL에 배치 저장하여 DB 부하 최소화

## ✅ 기능 정리
#### 1️⃣ WebSocket + STOMP 기반 실시간 메시지 전송
- ws:// 프로토콜을 사용하여 WebSocket 연결
- STOMP 프로토콜을 적용하여 구독(Subscribe) / 발행(Publish) 방식으로 메시지 송수신
- 사용자 간 1:1 채팅, 그룹 채팅 가능

#### 2️⃣ Redis Pub/Sub을 활용한 채팅 동기화
- Redis의 Pub/Sub 기능을 활용하여 멀티 서버에서도 실시간 동기화
- 채팅 서버가 여러 개일 경우, 모든 서버가 동일한 채팅 메시지를 받을 수 있도록 처리

#### 3️⃣ 채팅 내역 저장 및 조회
메시지를 DB(MySQL)에 저장하여 재접속 시 채팅 내역 불러오기 가능
채팅방별 메시지 내역을 페이징 처리하여 로드 성능 최적화

#### 4️⃣ 읽음 처리
- 사용자가 채팅을 확인하면 읽음 처리 기능 적용 
- 채팅방에서 읽지 않은 메시지 수 표시

## 채팅 메세지 저장
![image](https://github.com/user-attachments/assets/179acea5-9f33-4b9c-b95e-cc4955b537a7)

## 30초마다 Redis -> MySQL 로 배치 처리
![image](https://github.com/user-attachments/assets/261edd28-a526-4f4f-9c7c-08e4cc9a0456)


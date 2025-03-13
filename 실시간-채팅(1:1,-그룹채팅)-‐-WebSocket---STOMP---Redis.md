## 📌 개요
- 실시간 채팅 메시지를 바로 MySQL(DB)에 저장하면 DB 부하가 발생할 수 있어서 조금 더 성능 개선의 방향이 없는 지 고민던중 Redis 를 도입하기로 하였음


## ❓ 왜 STOMP와 Redis를 활용했는가?
- **STOMP(WebSocket 메시지 브로커)**를 사용하여 실시간 채팅을 안정적으로 관리
- Redis를 메시지 캐시로 활용하여 성능 최적화
- Redis에 메시지를 먼저 저장 후, 일정 주기로 MySQL에 배치 저장하여 DB 부하 최소화

## ✅ 기능 정리
#### 1️⃣ WebSocket + STOMP 기반 실시간 메시지 전송
- ws:// 프로토콜을 사용하여 WebSocket 연결
- STOMP 프로토콜 적용 → 구독(Subscribe) / 발행(Publish) 방식으로 메시지 송수신
- 1:1 채팅 및 그룹 채팅 지원
- 채팅 메시지는 Redis에 임시 저장 후 일정 시간 후 배치 저장

#### 2️⃣ Redis를 활용한 채팅 성능 최적화
- Redis를 메시지 캐시로 활용하여 DB 부하 방지
- Redis에 메시지를 저장 후, 일정 주기로 MySQL에 배치 저장
- 실시간 메시지를 빠르게 처리하면서도 데이터 일관성 유지

#### 3️⃣ 채팅 내역 저장 및 조회
- DB(MySQL)에 채팅 내역 저장 → 재접속 시 메시지 불러오기 가능

#### 4️⃣ 읽음 처리
- 사용자가 채팅을 확인하면 읽음 처리 기능 적용
- 읽지 않은 메시지 개수 표시하여 UX 개선

## 채팅 메세지 저장
![image](https://github.com/user-attachments/assets/179acea5-9f33-4b9c-b95e-cc4955b537a7)

## 30초마다 Redis -> MySQL 로 배치 처리
![image](https://github.com/user-attachments/assets/261edd28-a526-4f4f-9c7c-08e4cc9a0456)


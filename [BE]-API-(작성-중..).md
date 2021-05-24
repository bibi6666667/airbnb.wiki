https://hackmd.io/7fB_MAUsR9qTdtxT_dAevQ

# [BE] API
| No | Method | URL | 기능 |
| --- | --- | --- | --- | 
| 1 | GET | `/api/rooms` | 모든 방을 조회함 |
| 2 | GET | `/api/rooms/.../...` | 날짜, 요금, 인원 정보를 받아 가능한 방을 조회함 |
| 3 | POST | `/api/booking` | 로그인 후 숙소 예약 가능 | 



## 숙소 조회
- GET `/api/rooms`
모든 방을 조회함

- GET `/api/rooms`
날짜(체크인/체크아웃), 요금, 인원 기준 가능한 방 조회
  - queryString 으로 받기

## 숙소 예약 및 취소
### 로그인 후 숙소예약, 숙소예약취소 가능.
숙소 예약
userId, roomId, checkIn, checkOut, 인원 정보 필요.
- POST `/api/booking`
- JSON으로 하자.
- checkIn, checkOut, 인원, 총 금액을 JSON형식으로 Request 서버로 보내주세요 
숙소 예약 취소

## 위시리스트 등록 및 해제
### 로그인 후 위시리스트 등록, 위시리스트 해제 가능
userId, roomId 정보 필요.
위시리스트 등록
- POST
`/api/rooms/{userId}/wish/{roomId}`
위시리스트 해제
- 

---

## 가격 그래프 그리기 (3주차로 보류 - 구현 해봐야 알거 같습니다)
- POST 
  - 전체 숙소 갯수와 가격을 다 드리면 알아서 그려주시는 건지..
  - 아니면 범위를 보내주시면 해당하는 숙소 갯수를 리턴해 드리면 되는 건지..
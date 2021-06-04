https://hackmd.io/7fB_MAUsR9qTdtxT_dAevQ

# [BE] API
| No | Method | URL | 기능 |
| --- | --- | --- | --- | 
| 1 | GET | `/api/rooms` | 모든 방을 조회함 |
| 2 | GET | `/api/rooms` | 체크인 날짜, 체크아웃 날짜, 최소요금, 최대요금, 인원 정보를 받아 가능한 방을 조회함 |
| 3 | POST | `/api/booking` | 숙소 예약 | 
| 4 | DELETE | `/api/booking/{bookingId}` | 숙소 예약 취소 |
| 5 | POST | `/api/rooms/{userId}/wish/{roomId}` | 위시리스트 등록 |
| 6 | DELETE | `/api/rooms/{userId}/wish/{roomId}` | 위시리스트 해제 |
| 7 | GET | `/api/rooms/{userId}/wish` | 위시리스트 조회 |
| 8 | GET | `/login` | 로그인 (구글OAuth로 리다이렉트됨) |


## 숙소 조회
#### GET `/api/rooms`
- 모든 방을 조회함
```
{
  rooms: [
    {
      id: 1,
      max: 3,
      name: "숙소1",
      rating: 4.82,
      latitude: 37.49784,
      longitude: 127.03029,
      bedroomCount: 1,
      bedCount: 1,
      bathroomCount: 1,
      address: "서울특별시 강남구 역삼동",
      detailAddress: "824-7번지 4층",
      commentCount: 62,
      originalPrice: 80000,
      salePrice: 72000,
      flexibleRefund: false,
      immediateBooking: true,
      thumbnails: [
            "https://a0.muscache.com/im/pictures/c45d08e5-f560-44f0-83fc-83290ccd1670.jpg?im_w=720",
            "https://a0.muscache.com/im/pictures/e3258341-b4f3-4988-b958-bec903936a0b.jpg?im_w=720"
      ],
      options: {
            kitchen: true,
            airConditioner: true,
            wifi: true,
            freeParkingLot: true,
            hairDryer: true
      },
      badges: [
            "슈퍼호스트"
      ]
},
...

```


#### GET `/api/rooms?checkIn=2021-05-20&checkOut=2021-05-21&minPrice=55000&maxPrice=80000&numberOfPeople=2`
- 체크인 날짜, 체크아웃 날짜, 최소요금, 최대요금, 인원 정보를 queryString으로 받아 가능한 방을 조회함

## 숙소 예약 및 취소
### 로그인 후 숙소예약, 숙소예약취소 가능.
#### POST `/api/booking`
- 숙소 예약
- userId, roomId, checkIn, checkOut, price (총 가격), 인원 정보 필요.
- 필요한 정보를 JSON형식으로 Request, 서버로 전송

#### DELETE `/api/booking/{bookingId}`
- 숙소 예약 취소

## 위시리스트 등록 및 해제
### 로그인 후 위시리스트 등록, 위시리스트 해제 가능
#### POST `/api/rooms/{userId}/wish/{roomId}`
- 위시리스트 등록
- userId, roomId 정보 필요.

#### DELETE `/api/rooms/{userId}/wish/{roomId}` 
- 위시리스트 해제

#### GET `/api/rooms/{userId}/wish`
- 위시리스트 조회 
- return 예시
```json
{
    "wishList": [
        1,
        2,
        3
    ]
}
```

## 로그인
####  GET `/login`
- 로그인 (구글OAuth로 리다이렉트됨) 
- response
```
{
accessToken: "액세스토큰",
tokenType: "bearer"
}
```
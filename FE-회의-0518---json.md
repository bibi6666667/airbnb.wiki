### 숙소 리스트 데이터 예시

**JSON**  
```json
{
    status: 200,
    reserve_info: {
        guest_count: 1,
        check_in_date: "05-18",
        check_out_date: "05-20"
    },
    rooms: [
        {
            title: "Spacious and Comfortalbe...",
            information: {
                maximum_people_count: 3,
                bedroom_count: 1,
                bed_count: 1,
                bathroom_count: 1,
                options: {
                    room_type: "원룸",
                    kitchen: true/false,
                    air_conditioner: true/false,
                    wifi: true/false,
                    free_parking_lot: true/false,
                    hair_dryer: true/false,
                }
            },
            thumbnails: [
                "https:// ... /",
                "https:// ... /",
                "https:// ... /",
            ],
            badges: [
                {
                    type: "super_host",
                    #FE_message: "슈퍼호스트"
                },
                {
                    type: "low_price", 
                    #FE_message: "더 낮아진 요금"
                },
                {
                    type: "reserve_quickly", 
                    #FE_message: "예약이 금방 마감되는 숙소 · 이 숙소는 보통 예약이 가득 차있습니다."
                },
            ],
            rating: 4.85,
            comment_count: 5,
            original_price: 100000,
            sale_price: 90000,
            is_user_wished: true/false,
            
            address: "경기도 수원시 영통구",
            detail_address: "매탄동 123-12 1층"
            &house_type: "아파트/콘도/레지던스/집/아파트호텔/호스텔/호텔/로프트",
            &using_type: "전체/객실/개인실/다인실/침대",
            
            유연한 환불정책: true/false,
            즉시 예약: true/false,
    },
    {
        ...
    },
    {
        ...
    },
  ]

}
```

**부가 설명**  
- 공동사용(욕실) / 단독사용(욕실) 관련 컬럼은 제외.
- 다다미방 같은 경우, 침실 옵션만 있기를.

- `#FE_`가 붙은 컬럼은 생각하지 않으셔도 됩니다.
- `&`가 붙은 컬럼은 옵셔널 조건입니다.

**참고 이미지**  
- FE가 만들어야 하는 필터
<img src="https://user-images.githubusercontent.com/33610315/118601974-07bea980-b7ed-11eb-9702-a6f6e3724e6e.png" width="250" />

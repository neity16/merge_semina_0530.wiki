### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /coupon/:select| 쿠폰 조회|

* select : 선택한 메뉴에 대한 배열


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "쿠폰 조회 성공",
    "data":       //(변수)가변데이터
    [
        {
            "class" : "burger" // burger, set, macmorning, side
            "name" : "에그 불고기 버거",
            "price" : "1000",
            "img" : "https://~",
            "expiration_data ": "~",
            "discount_pst" : ""
        },
        {
           //위와동일
        },
    ]
}
```

#### ㅤ
### < Fail >

- 아이디 중복

```json
{
    "status": 500,
    "success": false,
    "message": "내부 서버 오류"
}
```


- 데이터 누락 
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다. (select)"
}
```
### ㅤ
### ㅤ
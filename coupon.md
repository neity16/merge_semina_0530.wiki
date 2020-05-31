### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /coupon/:select| 쿠폰 조회|

* select : 선택한 메뉴에 대한 배열
버거(1) 세트(2) 맥모닝(3) 사이드&디저트(4) 맥커피(5) <br>
ex)<br>
 select = [1,2] 일 때 --> 버거,세트<br>
 select = [1,4,5] 일 때 --> 버거, 사이드&디저트, 맥커피

#### ㅤ
## Response

### < Success >
```json
{
   "status": 200,
    "success": true,
    "message": "쿠폰 조회 성공",
    "data": [
        {
            "class": "burger",
            "name": "허니크림치즈상하이버거",
            "price": 5500,
            "img": "https://www.mcdonalds.co.kr/upload/product/pcList/1587529480803.png",
            "discount_pst": 10,
            "expiration_date": "2020/05/27",
            "price_discount": 4950
        },
        {
            "class": "burger",
            "name": "빅맥",
            "price": 5200,
            "img": "https://www.mcdonalds.co.kr/upload/product/pcList/1583727841393.png",
            "discount_pst": 8,
            "expiration_date": "2020/05/25",
            "price_discount": 4784
        },
        {
            "class": "dessert",
            "name": "오레오맥플러리",
            "price": 3200,
            "img": "https://www.mcdonalds.co.kr/uploadFolder/product/prol_201905140116054120.png",
            "discount_pst": 20,
            "expiration_date": "2020/05/29",
            "price_discount": 2560
        }
    ]
}
```

#### ㅤ
### < Fail >

- 내부서버 오류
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
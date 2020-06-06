<h1>ERD</h1>
<img width="716" alt="mercy_api" src="https://user-images.githubusercontent.com/52529595/83955374-3322df80-a88d-11ea-9365-c9cf7d00d9da.png">

<h1>API 명세서</h1>
<img width="716" alt="mercy_api" src="https://user-images.githubusercontent.com/52529595/83955325-af68f300-a88c-11ea-86a2-80ed798d634f.PNG">

<h1>/login</h1>
<img width="531" alt="mercy_login" src="https://user-images.githubusercontent.com/52529595/83955336-c90a3a80-a88c-11ea-81fd-d7904432e5f1.PNG">

<h1>/symptom</h1>
<img width="527" alt="mercy_symptom" src="https://user-images.githubusercontent.com/52529595/83955338-d293a280-a88c-11ea-87ff-09da97abdc55.PNG">

<h1>ubuntu server</h1>
<img width="304" alt="mercy_ubuntu" src="https://user-images.githubusercontent.com/52529595/83955342-da534700-a88c-11ea-90c4-699bc9e45af0.PNG">


### 배너ㅤ

| 메소드 | 경로         | 설명 |
| ------ | ------------ | ---- |
| GET    | /home/banner | 배너 |

ㅤ

## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ

#### ㅤ

## Response   

### < Success >

```json
{
    "status": 204,
    "success": true,
    "message": "배너조회 성공",
    "data" : { "bannerIdx": 3,
  "title": "단조로운 일상 속 작은 귀여움",
  "subtitle": "탁상 위 버섯 조명",
  "image": "https://user-images.githubusercontent.com/61861809/83358528-2004a100-a3af-11ea-8ee5-a92a071641ba.png",} 
}
```

#### ㅤ

### < Fail >


- 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다. banner"
}
```

### 홈화면 (default 가구)

| 메소드 | 경로  | 설명               |
| ------ | ----- | ------------------ |
| GET    | /home | default 가구나오게 |

ㅤ

### 카테고리(가구,조명 등등 조회)

| 메소드 | 경로               | 설명     |
| ------ | ------------------ | -------- |
| GET    | /home/category/:id | 카테고리 |


### ㅤ

## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ

## Response

### < Success >

```json
{
    "status": 204,
    "success": true,
    "message": "카테고리조회성공",
    "data": {
              "name" : "가구이름", 
              "content" : "내용",
              "like" : 1,
              "image" : "https://user-images.githubusercontent.com/61861809/83473063-ad391a00-a4c3-11ea-9187-cb3d5fd1c1d8.png",
        ///여기부터 옵션 항목들 두개 불러오기 가능
              "d_name" : "옵션1 가구이름",
              "d_content" : "옵션1 가구내용",
              "d_price" : 23000,
              "d_color" : "옵션1 가구색깔",
              "d_size" : "옵션1 사이즈",
              "d_sale" : "옵션1 할인율",
             "d_deliveryprice" : "옵션1 배송비",
             "d_deliverykind" : "옵션1 배송종류",
             "d_accum" : "옵션1 적립금",
              "d_image" : "{옵션1 url}",
              
              
             }
```

#### ㅤ

### < Fail >


- 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "조회에 실패했습니다."
}
```

### 

### 장바구니



| 메소드 | 경로         | 설명     |
| ------ | ------------ | -------- |
| GET    | /shoppingbag | 장바구니 |


### ㅤ

## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ

#### 

## Response

### < Success > 수량 추가 

```json
{
    "status": 204,
    "success": true,
    "message": "회원가입 성공",
    "data": [{"image":"url", "name" : "제품명", "option" : ["옵션1","옵션2"], "price" : 100, "subidx" : ["하위인덱스1",",하위인덱스2"], "delivery" : 0}] 
}
```

#### ㅤ///기본 개별 따른 걸로

### < Fail >

- 아이디 중복

```json
{
    "status": 200,
    "success": false,
    "message": "존재하는 ID 입니다."
}
```


- 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다. phone"
}
```

### ㅤ

### 상품삭제

| 메소드 | 경로             | 설명              |
| ------ | ---------------- | ----------------- |
| POST   | /shoppingbag/:id | 장바구니 제품삭제 |


### ㅤ

## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ

## Request Body

```json
{
  "Userid": "",
   ""
}
```

* id : 사용자 아이디
* password : 사용자 비밀번호
* name : 사용자 이름
* email : 사용자 이메일
* phone : 사용자 핸드폰 번호


#### ㅤ

## Response

### < Success >

```json
{
    "status": 204,
    "success": true,
    "message": "회원가입 성공"
}
```

#### ㅤ

### < Fail >

- 아이디 중복

```json
{
    "status": 200,
    "success": false,
    "message": "존재하는 ID 입니다."
}
```


- 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다. phone"
}
```

### ㅤ

### 

### ㅤ

### ㅤ
1)회원시스템
-----------
### 사용자는 회원 등록(회원가입)한다.</br>
계정을 만드는 상황
`**POST** / 서버주소 / members /
* Request<br>
   {
      <br>"id" : string
      <br>"password" : string 
      <br>"name" : string 
      <br>"sex" : string 
      <br>"phone_number" : string<br>
   }<br><br>
* Response<br>
   {<br>
      "code" : 200, <br>
      "message" : "Success"<br>
      "id" : string<br>
      "password" : string <br>
   }<br>

### 사용자는 회원 수정(개인정보 수정)한다.
개인정보 수정하는 상황 

**PATCH** / 서버주소 / members / {userID} <br>
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
      "sex" : string <br>
      "phone_number" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
      "id" : string <br>
      "password" : string <br>
   } <br>

### 사용자는 회원 삭제(계정 삭제)한다.
계정 삭제 하는 상황 

**DELETE** / 서버주소 / members / {userID} <br>
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
   } <br>

### 사용자는 회원 삭제(계정 삭제)한다.
계정 삭제 하는 상황 

**DELETE** / 서버주소 / members / {userID} <br>
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
   } <br>

2)주문시스템 
---------
### 사용자는 주문 등록한다.
장바구니에 담는 상황

**POST** / 서버주소 / orders / {userID} <br>
* Request <br>
   {
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
      "order" : string <br>
      "order_cnt : integer <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
      "order" : string <br>
      "order_cnt" : integer <br>
   } <br>

### 사용자는 주문 수정한다.
장바구니의 요소(ex : 수량)를 수정하는 상황 

**PATCH** / 서버주소 / orders / {userID} <br>
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
      "order" : string <br>
      "order_cnt : integer <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
      "order" : string <br>
      "order_cnt" : integer <br>
   } <br>

### 사용자는 주문 삭제한다.
장바구니의 요소를 삭제하는 상황 

**DELETE** / 서버주소 / orders / {userID} <br>
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
   } <br>

### 사용자는 주문 조회한다.
지금 어떤 품목을 장바구니에 담겨있는지 조회한다. 

**GET** / 서버주소 / orders / {userID} <br>
* Request <br>
   { <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
   } <br>
* Response <br>
   { <br>
      "code" : 200, <br>
      "message" : "Success" <br>
      "id" : string <br>
      "password" : string <br>
      "name" : string <br>
      "order" : string <br>
      "order_cnt : integer <br>
   } <br>



 

 

 

 


 

 

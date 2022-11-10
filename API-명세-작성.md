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
   }<br>
* Response
   {
      "code" : 200, 
      "message" : "Success"
      "id" : string
      "password" : string 
   }

### 사용자는 회원 수정(개인정보 수정)한다.</br>
개인정보 수정하는 상황 

**PATCH** / 서버주소 / members / {userID}
* Request
   {
      "id" : string
      "password" : string 
      "name" : string 
      "sex" : string 
      "phone_number" : string
   }
* Response
   {
      "code" : 200, 
      "message" : "Success"
      "id" : string
      "password" : string 
   }

### 사용자는 회원 삭제(계정 삭제)한다.</br>
계정 삭제 하는 상황 

**DELETE** / 서버주소 / members / {userID}
* Request
   {
      "id" : string
      "password" : string 
   }
* Response
   {
      "code" : 200, 
      "message" : "Success"
   }

### 사용자는 회원 삭제(계정 삭제)한다.</br>
계정 삭제 하는 상황 

**DELETE** / 서버주소 / members / {userID}
* Request
   {
      "id" : string
      "password" : string 
   }
* Response
   {
      "code" : 200, 
      "message" : "Success"
   }

2)주문시스템 
---------
### 사용자는 주문 등록한다.</br>
장바구니에 담는 상황 
**POST** / 서버주소 / orders / {userID}
* Request
   {
      "id" : string
      "password" : string 
      "name" : string 
      "order" : string
      "order_cnt : integer
   }
* Response
   {
      "code" : 200, 
      "message" : "Success"
      "order" : string
      "order_cnt" : integer
   }

### 사용자는 주문 수정한다.</br>
장바구니의 요소(ex : 수량)를 수정하는 상황 
**PATCH** / 서버주소 / orders / {userID}
* Request
   {
      "id" : string
      "password" : string 
      "name" : string 
      "order" : string
      "order_cnt : integer
   }
* Response
   {
      "code" : 200, 
      "message" : "Success"
      "order" : string
      "order_cnt" : integer
   }

### 사용자는 주문 삭제한다.</br>
장바구니의 요소를 삭제하는 상황 
**DELETE** / 서버주소 / orders / {userID}
* Request
   {
      "id" : string
      "password" : string 
      "name" : string 
   }
* Response
   {
      "code" : 200, 
      "message" : "Success"
   }

### 사용자는 주문 조회한다.</br>
지금 어떤 품목을 장바구니에 담겨있는지 조회한다. 
**GET** / 서버주소 / orders / {userID}
* Request
   {
      "id" : string
      "password" : string 
      "name" : string 
   }
* Response
   {
      "code" : 200, 
      "message" : "Success"
      "id" : string
      "password" : string 
      "name" : string 
      "order" : string
      "order_cnt : integer
   }



 

 

 

 


 

 

1)회원시스템
-----------
### 사용자는 회원 등록(회원가입)한다.</br>
계정을 만드는 상황
`**POST** / 서버주소 / members /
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
   }




 

사용자는 회원 삭제(계정 삭제)한다. => 계정 삭제 하는 상황 
DELETE / 서버주소 / members / {userID}
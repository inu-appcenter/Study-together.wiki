# 네이버 로그인
~~~javascript
GET /naver_login
~~~
- Response
~~~
네이버 로그인을 할 URL : string
~~~
- 네이버 로그인 성공하면 localStorage에 "token"의 이름으로 토큰 생성하는 자바스크립트 실행

# 회원정보 가져오기
~~~javascript
GET /get_member/:access_token
~~~
-Response
회원가입이 돼있으면
~~~javascript
"{registered: Yes, user: 유저 정보}" : JSON
~~~
회원이 아니면
"{registered: No, profile: 네이버 프로필}" : JSON

# 회원 가입
~~~javascript
POST /sign_up
~~~
-Request body
~~~
~~~
-Response
~~~
~~~
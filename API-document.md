# 네이버 로그인
~~~javascript
GET /naver_login
~~~
- Response
~~~
Type: string
네이버 로그인을 할 URL (클라이언트에서 이 URL로 redirect 해야함)
~~~
- 네이버 로그인 성공하면 토큰을 클라이언트에 저장하기 위해 아래의 코드를 보냄
~~~javascript
<script>
      localStorage.setItem('access_token', ACCESS TOKEN);
      localStorage.setItem('refresh_token', REFRESH TOKEN);
</script>
~~~
---
# access token 재발급
~~~javascript
POST /refresh_access_token
~~~
- Request body
~~~
Type: JSON
{refresh_token: REFRESH TOKEN}
~~~
- Response
~~~
Type: string
New access token
~~~
---
# 회원정보 가져오기
~~~javascript
POST /get_member
~~~
- Request body
~~~
Type: JSON
{access_token: ACCESS TOKEN}
~~~
- Response

회원가입이 돼있으면
~~~
Type: JSON
{registered: Yes, user: 유저 정보}
~~~
회원이 아니면
~~~
Type: JSON
{registered: No, profile: 네이버 프로필}
~~~

# 회원 가입
~~~javascript
POST /sign_up
~~~
- Request body
~~~javascript
Type: FormData
{
    username: ,
    password: ,
    name: ,
    nickname: ,
    email: ,
    gender: ,
    birthday: ,
    img:
}
~~~
- Response

성공
~~~
Type: string
"User successfully added"
~~~
실패
~~~
status code: 409
Type: string
"ID already in use or DB error"
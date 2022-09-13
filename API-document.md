# 네이버로 로그인
~~~javascript
GET /naver_OAuth/login
~~~
- Response
~~~
Type: string
네이버 로그인을 할 URL (클라이언트에서 이 URL로 redirect 해야함)
~~~
- 네이버 로그인 성공하면 access token과 refresh token을 클라이언트에 저장하기 위해 아래의 코드를 보냄
~~~javascript
<script>
      localStorage.setItem('access_token', ACCESS TOKEN);
      localStorage.setItem('refresh_token', REFRESH TOKEN);
</script>
~~~
**access token은 1시간 후 만료돼 쓸 수 없게됨**
---
# 네이버 access token 재발급
~~~javascript
POST /naver_OAuth/refresh_access_token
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
# 네이버로 로그인했을 때 회원정보 가져오기
~~~javascript
POST /naver_OAuth/get_member
~~~
- Request body
~~~
Type: JSON
{access_token: ACCESS TOKEN}
~~~
- Response

회원가입이 돼있으면(username으로 회원여부 판단)
~~~
Type: JSON
{registered: Yes, user: 유저 정보}

user
{
    username,
    password,
    name, : 실명
    nickname,
    email,
    gender,
    birthday,
    interest, : 관심사
    img : 서버에서 이미지 파일이 저장돼있는 URI
}
~~~
회원이 아니면
~~~
Type: JSON
{registered: No, profile: 네이버 프로필}

profile{
birthday, : 월, 일
birthyear, : 태어난 year
email, : 네이버 이메일
gender, : M 혹은 F
id, : 고유 아이디
name, : 실명
}
~~~

# 회원 가입
~~~javascript
POST /sign_up
~~~
- Request body
~~~javascript
Type: FormData
{
    username : 아이디,
    password : 비밀번호,
    name : 실명,
    nickname : 별명,
    email : abc@qwert.com,
    gender : M 혹은 F,
    birthday : 년 원 일,
    interest : 관심사,
    img : 이미지 파일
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

~~~

# 일반 로그인

~~~javascript
GET /auth/login
~~~
- Response

성공
~~~
Type: JSON
{User 정보, JWT Token}
~~~

실패
~~~
Type: JSON
{message: 'Invalid id or password'}
~~~
---

# 일반 로그인했을 때 회원정보 가져오기
~~~javascript
POST /auth/get_member
~~~
- Request body
~~~
X
~~~
- Response

성공
~~~
Type: JSON
{token: req.token, user: user}
~~~

실패
~~~
Type: JSON
{message: 'User not Found!'}
~~~

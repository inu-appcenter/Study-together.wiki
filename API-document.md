# 회원가입
부가 설명(생략 가능)
~~~javascript
POST /signup
~~~
- ## Request body
~~~
{
"id": "abc",
"password": "123",
"name": "John"
}
~~~
- ## Response
~~~
status code 200
{"message": "회원가입 성공"}

status code 409
{"message": "이미 존재하는 ID입니다"}
~~~

# 글 목록 가져오기
~~~javascript
GET /posts
~~~
## Request body
~~~
~~~
## Response
~~~
~~~
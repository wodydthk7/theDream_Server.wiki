# 로그인

|     메소드      |      경로      |      설명     |    
|----- |----- |-----|
|     POST      |      /user/signin     |      로그인      |    


# 요청 헤더
```
Content-Type: application/json
```

# 요청 바디

|변수 |타입 |설명 |
|----- |----- |-----|
|pnumber |String |전화번호 |
|password |String |비밀번호 |
|name |String |이름 |
|jeja |Int |제자 기수 
|isTheDream |Boolean |더드림 여부 |


### 예시
```
{
    "pnumber": "01012345678",
    "password": "password",
    "name" : "홍길동",
    "jeja" : 1,
    "isTheDream" : 1
}
```

# 응답 바디

## 회원가입 성공
```
{
    "status": 200,
    "success": true,
    "message": "회원가입 성공"
}
```

## 이미 존재하는 회원
```
{
    "status": 400,
    "succecss": false,
    "message": "이미 존재하는 회원입니다."
}
```

## 입력값 부족
```
{
    "status": 400,
    "succecss": false,
    "message": "입력값이 부족합니다."
}
```

## 서버 에러
```
{
    "status": 500,
    "succecss": false,
    "message": "서버 내부 에러"
}
```
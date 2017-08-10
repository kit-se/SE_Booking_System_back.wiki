호출 url: POST /login

반환 값: 
```
{
    status: string, // ex: success, fail
    result: string,
    isAdmin: boolean // 로그인 실패시 추가되지 않음.
}
```

설명: Header에 Authorize에 아이디와 비밀번호를 Bearer 방식으로 인코딩하여 넣으면 서버에서 디코딩하여 학교 API로 연결하여 로그인 여부를 판단하고, 로그인 성공시 관리자 여부를 판단하여 프론트로 전달.


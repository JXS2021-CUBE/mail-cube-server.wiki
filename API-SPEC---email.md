# API SPEC 
## email API 

> mail-cube-server API documentation


## 해당 명단에 이메일 보내기

```http
POST /excels/{id}/email
```

>  엑셀 파일의 리스트 명단으로 하여 이메일을 보낸다. 템플릿 양식은 저장되지만, 양식은 보내면서 수정할 수도 있으므로 request body로 받는다. 

### request body

| field name | type   | require? | description |
| ---------- | ------ | -------- | ----------- |
| title      | VARCHAR(50) | required | 보낼 이메일 제목 |
| content    | VARCHAR(3000) | required | 보낼 이메일 내용 (표현어 (`#{name}`)를 넣으면 리스트 명단의 이름이 이메일 내용으로 들어가게 된다.)  |
| senderName | VARCHAR(20) | required | 보여질 전송자 이름 (주로 인사담당자의 성함) |
| senderEmail| VARCHAR(30) | required | 보여질 전송자 이메일 (주로 인사담당자의 이메일이거나 noreply) |


#### request body exmaple
```json
{
    "title": "[CUBE] CUBE 백엔드 인턴 서류 결과 안내 ", 
    "content": "안녕하세요. ${name}님. 2021년 CUBE 백엔드 인턴에 관심을 갖고 지원해주셔서 감사합니다. 어쩌고..",
    "senderName": "통키",
    "senderEmail": "tonkey@gmail.com"
}
```


### response

#### success

- `200 ok` : 전송 성공

#### fail

- `400 Bad Request` : 필수 항목 누락

```
{
    "status": 400,
    "message": "필수항목을 입력해주세요. "
}
```




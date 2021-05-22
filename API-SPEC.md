# API SPEC
> mail-cube-server API documentation


## 템플릿 생성
```http
POST /templates
```

### request body

| field name | type | require? | description |
| ---| --- | --- | --- |
| title | String | required | 이메일 제목 |
| content | String | required | 이메일 내용 |



#### request body example
```json
{
    "title": "new title2", 
    "content": "new content2"
}
```

### response
#### success
- `201 CREATED` : 헤더 `location`에 생성된 자원의 URI가 반환됩니다. 

#### fail
- `400 Bad Request` : 필수 항목 누락
```
{
    "status": 400,
    "message": "필수항목을 입력해주세요. "
}
```


## 모든 템플릿 조회
```http
GET /templates
```


### response
#### success
- `200 OK`
```
[
    {
        "id": 1,
        "name": "new title",
        "content": "new content"
    },
    {
        "id": 2,
        "name": "new title2",
        "content": "new content2"
    }
]
```


## 템플릿 하나 조회
```http
GET /templates/:id
```

### path variable

| field name | type | require? | description |
| ---| --- | --- | --- |
| id | number | required | 템플릿 ID |



#### request HTTP example
```http
GET /templates/1
```


### response
#### success
- `200 OK`
```
{
    "id": 1,
    "name": "new title",
    "content": "new content"
}
```
#### fail
- `400 Bad Request` : 필수 항목 누락
```
{
    "status": 400,
    "message": "필수항목을 입력해주세요. "
}
```

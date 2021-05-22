# API SPEC 
## excel API 

> mail-cube-server API documentation


## 엑셀 파일 업로드

```http
POST /excels
```

> 파일 이름이 같으면 자동으로 교체되므로, 자체 DB의 id 및 저장된 경로가 변경되지 않습니다. 

### request body

| field name | type   | require? | description |
| ---------- | ------ | -------- | ----------- |
| file      | multipart/form | required | 엑셀파일(사실 확장자 필터링도 안해서 아무파일 심지어 그냥 바이너리도 올라가긴함) |


### response

#### success

- `201 CREATED` : 헤더 `Location`에 생성된 자원의 URI가 반환됩니다. 

#### fail

- `400 Bad Request` : 필수 항목 누락

```
{
    "status": 400,
    "message": "필수항목을 입력해주세요. "
}
```


## 저장되어 있는 모든 엑셀 파일들 이름

```http
GET /excels
```


### response

#### success

- `200 OK`

```
[
    {
        "id": 1,
        "blob_url": "https://amymeme.blob.core.windows.net/mail-cube/template1.xlsx",
        "name": "template1.xlsx",
        "datetime": "2021-05-22T17:31:44.000+00:00"
    },
    {
        "id": 2,
        "blob_url": "https://amymeme.blob.core.windows.net/mail-cube/template2.xlsx",
        "name": "template2.xlsx",
        "datetime": "2021-05-22T17:32:44.000+00:00"
    },
    {
        "id": 3,
        "blob_url": "https://amymeme.blob.core.windows.net/mail-cube/template3.xlsx",
        "name": "template3.xlsx",
        "datetime": "2021-05-22T17:34:40.000+00:00"
    }
]
```


## 엑셀파일 조회 및 파싱

```http
GET /excels/:id
```

### path variable

| field name | type   | require? | description |
| ---------- | ------ | -------- | ----------- |
| id         | number | required | 선택된 엑셀파일 고유 ID   |



#### request HTTP example

```http
GET /excels/1
```


### response

#### success

- `200 OK`

```
[
    {
        "name": "홍길동",
        "email": "abc123@gmail.com"
    },
    {
        "name": "김정션",
        "email": "rka12@gmail.com"
    },
    {
        "name": "김진영",
        "email": "abc12@gmail.com"
    },
]
```

#### fail

- `400 Bad Request` : 필수 항목 누락

```
{
    "status": 400,
    "message": "필수항목을 입력해주세요. "
}
```


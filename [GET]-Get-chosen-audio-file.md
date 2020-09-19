## Get chosen audio file

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `GET` | /select/audio-file | bring |

### 📧 Request Header
```
Content-Type: application/json
```

### ✉️ Request Body
```
NONE
```

### 📧 Response Header
```
Content-Type: application/json
```

### ✉️ Response Body
### 😄 Success
```json
{
    "status": 200,
    "message": "검색결과 저장 성공"
}
```

### 🤦 Access Failure (추후 보완)
```json
{
    "status": 400,
    "message": "Not found"
}
```

### 🤦 Internal Server Error
```json
{
    "status": 500,
    "message": "Internal sever error"
}
```

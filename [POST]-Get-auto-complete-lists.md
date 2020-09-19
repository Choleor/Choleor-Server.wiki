## Selected music

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /home/search/ | send selected song_idx after click next button |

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

### 🤦 Database Error
```json
{
    "status": 600,
    "message": "Database insertion failed"
}
```
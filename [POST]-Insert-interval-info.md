## Interval Selection

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /home/select-interval/ | interval to make choreography |

### 📧 Request Header
```
Content-Type: application/json
```

### ✉️ Request Body
```json
{
    "music_start" : "35.73",
    "music_end" : "120.64"
}
```

### 📧 Response Header
```
Content-Type: application/json
```

### ✉️ Response Body
### 😄 Success
```json
{
    "status": 201,
    "message": "Insertion success"
}
```
### DataBase Error
```json
{
    "status": 600,
    "message": "데이터베이스 에러"
}
```

### 🤦 Bad Request
```json
{
    "status": 404,
    "message": "Type Error"
}
```

### 🤦 Internal Server Error
```json
{
    "status": 500,
    "message": "Internal Server Error"
}
```
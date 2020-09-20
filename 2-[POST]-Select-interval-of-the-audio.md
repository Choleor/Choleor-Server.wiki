## Interval Selection

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /audio/interval | interval to make choreography |

### 📧 Request Header
```
Content-Type: application/json
```

### ✉️ Request Body
```json
{
    "metasong_id" : "ws9obk0skm9",
    "song_start" : 35.73,
    "song_end" : 120.64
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
    "message": "Insertion success",
    "data": {
            "start_song_piece_id": "q0wlek2k8a_9",
            "song_piece_number" : 17
            }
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
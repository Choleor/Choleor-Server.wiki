## Upload audio file

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /select/upload/ | upload file |

### 📧 Request Header
```
Content-Type: multipart/form-data
```

### ✉️ Request Body
```
audio file from user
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
    "message": "Music source retrieval success"
}
```

### 🤦 Not Found Error
```json
{
    "status": 404,
    "message": "Music source not found"
}
```

### Internal Server Error
```json
{
    "status": 500,
    "message": "Internal Server Error"
}
```

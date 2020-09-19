## Embed youtube url
## Selected music

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /home/embed/ | selected song_idx after click search button |

### 📧 Request Header
```
Content-Type: application/json
```

### ✉️ Request Body
```json
{
    "search_content" : "https://www.youtube.com/watch?v=cqjNuSkbO6A"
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
    "status": 200,
    "message": "Music source extraction success"
}
```

### 🤦 Not Acceptable Error
```json
{
    "status": 406,
    "message": "Invalid url resource"
}
```

### 🤦 Internal Server Error
```json
{
    "status": 500,
    "message": "Internal Server Error"
}
```

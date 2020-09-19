## Search song info lists for auto-completion

| METHOD | PATH | DESCRIPTION |
|:---|:---:|:---:|
| `POST` | /select/search | Get recommended song information lists |

### 📧 Request Header
```
Content-Type: application/json
```

### ✉️ Request Body
```json
{
    "search_content": "Ba"
}
```
### 📧 Response Header
```
Content-Type: application/json
```

### ✉️ Response Body
| key | type | DESCRIPTION |
|:---|:---:|:---:|
| song_idx | String | index for meta_song |
| song_title | String | title of song |
| song_artist | String | artist of song |

### 😄 Success - Existing matching lists (Max 4)
```json
{
    "status": 200,
    "message": "음악 리스트 가져오기 성공",
    "data": [
            {
               "song_idx" : "j0PuRkwsg",
               "song_title" : "Bad Boy",
               "song_artist" : "Red Velvet"
            },
            {
               "song_idx" : "skpekkwsg",
               "song_title" : "Bad Boy",
               "song_artist" : "Rain"
            },
            {
               "song_idx" : "e50skap3kjn",
               "song_title" : "Bad Girl Good Girl",
               "song_artist" : "Miss A"
            },
            {
               "song_idx" : "plqkb0k2b92",
               "song_title" : "Bang Bang",
               "song_artist" : "Ariana Grande, Jessi J, Nicki Minaj"
            }
            ]
}
```

### 😄 Success - No matching lists
```json
{
    "status": 204,
    "message": "추천 검색 결과 없음",
    "data" : {
             "song_list":[
                 
                ]
             }
}
```

### 🤦 Bad Request
```json
{
    "status": 400,
    "message": "Null answer"
}
```

### 🤦 API Server Error (추후 추가)
```json
{
    "status": ,
    "message": "",
    "data" : {
             }
}
```

### 🤦 Internal Server Error
```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

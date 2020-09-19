## Selected music

| METHOD | PATH | DESCRIPTION |
|:---|:---:|:---:|
| `POST` | /home/search/:song_idx | selected song_idx after click search button |

### Request Header
```
Content-Type: application/json
```

### Request Body
```
NONE
```

### Response Header
```
Content-Type: application/json
```

### Response Body
### Success
```json
{
    "status": 200,
    "message": "검색결과 저장 성공"
}
```

### Access Failure (추후 보완)
```json
{
    "status": 400,
    "message": "Not found"
}
```

```

### Internal Server Error
```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

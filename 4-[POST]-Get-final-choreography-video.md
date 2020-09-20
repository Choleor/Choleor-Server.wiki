## Get cross-edited video

| METHOD | PATH | DESCRIPTION |
|:---:|:---:|:---:|
| `POST` | /choreo/result/show | Get final cross-edited video after selection finished |

### 📧 Request Header
```
Content-Type: application/json
```

### ✉️ Request Body
| key | type | DESCRIPTION |
|:---|:---:|:---:|
| metasong_piece_start_id | String | starting piece id of metasong |
| interval_number | int | number of intervals(or stages) |
| selected_choreo_id | List | lists of selected chreography ids |

```json
{
    "metasong_piece_start_idx": "q0wlek2k8a_9",
    "interval_number": "17"
    "selected_choreo_id": [
                           "qoiql902mnbd_29",
                           "slddsl-4abo_3",
                                ...
                           "dxm9kthn_13"
                           ]
}
```

### 📧 Response Header
```
Content-Type: multipart/data-form
```

### ✉️ Response Body
### 😄 Success
```json
{
    "status": 200,
    "message": "비디오 썸네일 가져오기 성공",
    "data": {
            "result_video": .mp4
            }
```

### 🤦 Bad Request
```json
{
    "status": 400,
    "message": "Null answer"
}
```

### 🤦 Internal Server Error
```json
{
    "status": 500,
    "message": "서버 내부 에러"
}
```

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
    "audio_id" : "ws9obk0skm9",
    "start" : 35.73,
    "end" : 120.64
}
```

### 📧 Response Header
```
Content-Type: multimedia/form-data
```

### ✉️ Response Body
### 😄 Success
```json
{
    "status": 201,
    "message": "Insertion success",
    "data": {
            "start_audio_slice_id": "q0wlek2k8a_9",
            "interval_number" : 17,
            "thumbnail": {
                         "choreo1": ["wlldkfjdfj_8", wlldkfjdfj_8.jpg],
                         "choreo2": ["ckskq03k_20", ckskq03k_20.jpg],
                         "choreo3": ["dkfj3kd0_28", dkfj3kd0_28.jpg],
                         "choreo4": ["qqllzzkl9_3", qqllzzkl9_3.jpg],
                         "choreo5": ["zpdk1e2k4_15", zpdk1e2k4_15.jpg],
                         "choreo6": ["vm-0diqk_7", vm-0diqk_7.jpg]
                         },
            "first_video": .mp4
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
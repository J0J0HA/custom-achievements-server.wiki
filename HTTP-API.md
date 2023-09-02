# HTTP API

## Request user achievements and stats

**Request**: `GET /user/<username>.json`  
**Response**:  
(Ran with `<username>`==`admin`)

```json
{
  "username": "admin",
  "achievements": [
    {
      "name": "VSCode Fan",
      "level": 2,
      "description": "You opened VSCode 50 times!",
      "phrase": "admin likes coding in VSCode!",
      "user_count": 1
    },
    ...
  ],
  "stats": {
    "ide": 3,
    "type.css": 1
  }
}
```

## Request own achievements and stats

**Request**: `GET /.json`  
**Response**:

```json
{
  "username": "admin",
  "achievements": [
    {
      "name": "VSCode Fan",
      "level": 2,
      "description": "You opened VSCode 50 times!",
      "phrase": "admin likes coding in VSCode!",
      "user_count": 1
    },
    ...
  ],
  "stats": {
    "ide": [
      {"timestamp": 1685527696902},
      {"timestamp": 1685527769723},
      {"timestamp": 1685527879996},
      ...
    ],
    "type.css": [
      {"timestamp": 1685636811987}
    ]
  }
}
```

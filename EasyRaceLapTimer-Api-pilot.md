# pilot
| info ||
| --- | --- |
| URL | /api/v1/pilot|
| Method | GET|

## request
empty

## response
Array of `Pilot` object

#### Pilot object
| field | type |
| --- | --- |
| id | integer |
| name | string| 
| image| `image` object|
| image.url | string |
| transponder_token| integer |
| deleted_at | date |
| quad | string |
| team | string |

### Sample response
```json
[{
    "id": 1,
    "name": "fape",
    "image": {
      "url": null
    },
    "transponder_token": "8",
    "deleted_at": null,
    "quad": "foxy",
    "team": "A"
  }, {
    "id": 2,
    "name": "Test pilot",
    "image": {
      "url": null
    },
    "transponder_token": "63",
    "deleted_at": null,
    "quad": "zmr",
    "team": "B"
  }
]
```

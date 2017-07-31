| info ||
| --- | --- |
| URL | /api/v1/monitor/|
| Method | GET |

## request
empty

## response
| info ||
| --- | --- |
| http status codes | 200 |
| content | json |

### response content
| field | type |
| --- | --- |
| session| [`Session` object](#session-object) |
| data| array of [`Data` object](#data-object) | 

#### Session object
| field | type |
| --- | --- |
| title | string |
| maps_laps | integer | 
| current_lap_count | integer |

#### Data object
| field | type |
| --- | --- |
| position | integer|
| pilot | [`Pilot` object](#pilot-object) |
| lap_count | integer |
| avg_lap_time | integer |
| fastest_lap | [`Lap` object](#lap-object) |
| last_lap | [`Lap` object](#lap-object) |
| latest_tracked| boolean |

#### Pilot object
| field | type |
| --- | --- |
| id | integer |
| name | String |
| image | [`Image` object](#image-object) |
| transponder_token | date |
| deleted_at | string |
| team | string |

#### Image object
| field | type |
| --- | --- |
| url | string |

#### Lap object
| field | type |
| --- | --- |
| lap_num | integer|
| lap_time | integer|

### Sample response
```json
{
  "session": {
    "title": "Awesome race",
    "maps_laps": 0,
    "current_lap_count": 2
  },
  "data": [{
      "position": 1,
      "pilot": {
        "id": 1,
        "name": "fape",
        "image": {
          "url": null
        },
        "transponder_token": "8",
        "deleted_at": null,
        "quad": "foxy",
        "team": "A"
      },
      "lap_count": 1,
      "avg_lap_time": 20000,
      "fastest_lap": {
        "lap_num": 1,
        "lap_time": 20000
      },
      "last_lap": {
        "lap_num": 1,
        "lap_time": 20000
      },
      "latest_tracked": true
    }, {
      "position": 2,
      "pilot": {
        "id": 2,
        "name": "Test pilot",
        "image": {
          "url": null
        },
        "transponder_token": "63",
        "deleted_at": null,
        "quad": "zmr",
        "team": "B"
      },
      "lap_count": 2,
      "avg_lap_time": 21000,
      "fastest_lap": {
        "lap_num": 1,
        "lap_time": 21000
      },
      "last_lap": {
        "lap_num": 2,
        "lap_time": 21000
      },
      "latest_tracked": false
    }
  ]
}
```

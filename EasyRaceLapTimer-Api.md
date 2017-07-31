Table of Contents
=================
 * [lap_track](#lap_track)

# lap_track
| info ||
| --- | --- |
| URL | /api/v1/lap_track |
| Method | POST |
|Content-Type | application/x-www-form-urlencoded|

## request
| name | type | info |
| --- | --- | --- |
| transponder_token | integer | 0 - 63, mandatory |
| lap_time_in_ms | integer | mandatory |

### sample request
```
transponder_token=63&lap_time_in_ms=21000
```

## response
| info ||
| --- | --- |
| http status codes | <ul><li>200</li><li>403</li><li>409 </li></ul> |
| content | error message |

### Responses:

| status | message | 
| --- | --- |
| 200 | `PilotRaceLap` object |
| 409 | no running race session |
| 409 | one or more tracking params are blank: `{json}` |
| 403 | NOT TRACKED: request successfull but lap time was less than min lap time: `{min_time}` t: `{lap_time_in_ms}` |
| 403 | NOT TRACKED: request successfull but lap time reached max lap time max: `{max_time}` t: `lap_time_in_ms}` |
| 403 | no registered pilot with the transponder token `{transponder_token}` |
| 403 | request successfull but tracking was too fast concering the last track |
| 403 | no registered pilot in competition mode with the transponder token `{transponder_token}` |
| 403 | request successfull but tracking was too fast concering the last track token: `{transponder_token}` time: `{lap_time_in_ms}` last track: `{json}` |
| 403 | pilot reached max lap in competition mode |
| 403 | `{Exception.message}` |

#### PilotRaceLap object
| field | type |
| --- | --- |
| id | integer |
| created_at | date | 
| created_at_timestamp | integer |
| lap_num | integer |
| lap_time | integer |
| pilot_id | integer |
| pilot | `Pilot object` |
| pilot.name | string |
| pilot.quad | string |
| pilot.team | string |
| race_session_id | integer |
| race_session | `RaceSession` object |
| race_session.title | string |
| race_session.mode | enum (string), lov: <ul><li>standard</li><li>competition</li></ul> |
| invalidated | boolean |

### Sample response
```json
{
  "id": 26,
  "created_at": "2017-07-31T12:49:53.890Z",
  "created_at_timestamp": 1501505393,
  "lap_num": 1,
  "lap_time": 21000,
  "pilot_id": 2,
  "pilot": {
    "name": "Test pilot",
    "quad": "zmr",
    "team": "B"
  },
  "race_session_id": 3,
  "race_session": {
    "title": "Awesome race",
    "mode": "standard"
  },
  "invalidated": false
}
```

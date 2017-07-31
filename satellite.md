| info ||
| --- | --- |
| URL | /api/v1/satellite |
| Method | POST/GET |

## request
| name | type | info |
| --- | --- | --- |
| transponder_token | integer | 0 - 63, mandatory |

### sample request
```
transponder_token=63
```

## response
| info ||
| --- | --- |
| http status codes | <ul><li>200</li><li>409</li></ul> |
| content | error message |

### responses:

| status | message | 
| --- | --- |
| 200 | true/false |
| 409 | no running race session |
| 409 | one or more tracking params are blank: `{json}` |

### Sample response
```json
false
```

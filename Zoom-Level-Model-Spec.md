# Zoom Level Model

## zoom-level.js

```
{
  "name": "ZoomLevel",
  "base": "PersistedModel",
  "strict": "throw",
  "indexes": {
    "zoom-unique": {
      "keys": {
        "zoom-level": 1,
        "minutes-ago": 1
      },
      "options": {
        "unique": true
      }
    }
  },
  "options": {
    "validateUpsert": true
  },
  "mixins": {
    "Timestamp": {}
  },
  "properties": {
    "zoom-level": {
      "type": "number",
      "required": true
    },
    "minutes-ago": {
      "type": "number",
      "required": true
    },
    "clusters": {
      "type": [
        {
           "end-date",
           "zoom-level",
           [
             "eventId"
           ]
        }
      ],
      "required": true
    },
    "center-lng": {
      "type": "number",
      "required": true
    },
    "center-lat": {
      "type": "number",
      "required": true
    },
    "child-id": {
      "type": "string"
    },
    "cluster-type": {
      "type": "string",
      "required": true
    }
  },
  "validations": [],
  "relations": {},
  "acls": [],
  "methods": {}
}
```
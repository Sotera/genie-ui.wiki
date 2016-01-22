# Zoom Level Model

## zoom-level.js

```
{
  "name": "ZoomLevel",
  "base": "PersistedModel",
  "strict": "throw",
  "indexes": {
    "zoom_unique": {
      "keys": {
        "zoom_level": 1,
        "minutes_ago": 1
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
    "zoom_level": {
      "type": "number",
      "required": true
    },
    "minutes_ago": {
      "type": "number",
      "required": true
    },
    "clusters": {
      "type": [
        {
         lat,
         lng,
         weight,
         events:[{event_id: <some-string>, event_source: 'hashtag'}]
        }
      ],
      "required": true
    },
    "center_lng": {
      "type": "number",
      "required": true
    },
    "center_lat": {
      "type": "number",
      "required": true
    },
    "child_id": {
      "type": "string"
    },
    "cluster_type": {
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
# Base Event Source Model

## events-source-base.js

```
{
  "name": "EventsSourceBase",
  "base": "PersistedModel",
  "strict": "throw",
  "idInjection": true,
  "options": {
    "validateUpsert": true
  },
  "properties": {
    "event_id": {
      "type": "string",
      "required": true
    },
    "event_source": {
      "type": "string",
      "required": true
    },
    "num_users": {
      "type": "number"
    },
    "indexed_date": {
      "type": "date",
      "required": true
    },
    "post_date": {
      "type": "date",
      "required": true
    },
    "lat": {
      "type": "number",
      "required": true
    },
    "lng": {
      "type": "number",
      "required": true
    }
  },
  "validations": [],
  "relations": {},
  "acls": [],
  "methods": {}
}
```

## sandbox-events-source.js

```
{
  "name": "SandboxEventsSource",
  "base": "EventsSourceBase",
  "properties": {
    "num_images": {
      "type": "number"
    },
    "network_graph":{
      "type": "object"
    },
    "node_to_url":{
      "type": "array"
    }
  },
  "validations": [],
  "relations": {},
  "acls": [],
  "methods": {}
}
```

## hashtag-events-source.js

```
{
  "name": "HashtagEventsSource",
  "base": "EventsSourceBase",
  "properties": {
    "num_posts": {
      "type": "number"
    },
    "hashtag": {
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
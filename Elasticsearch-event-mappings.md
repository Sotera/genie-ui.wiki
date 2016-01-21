### Expectation

To facilitate data imports into genie, event detection systems will create an ES index with the following index characteristics and field mappings.

### Index name

```
Form: 1.2.3.4:9200/<source>/event

source should be a genie-specified, unique name
```
### Current (20-JAN-2016) Loopback Config on Branch 28

```
{
  "name": "SandboxEventsSource",
  "properties": {
    "eventId": {
      "type": "string"
    },
    "post_date": {
      "type": "date"
    },
    "indexed_date": {
      "type": "date"
    },
    "lat": {
      "type": "number"
    },
    "lng": {
      "type": "number"
    },
    "event_source": {
      "type": "string"
    },
    "num_images": {
      "type": "number"
    },
    "extra": {
      "type": "object"
    }
  },
  "validations": [],
  "relations": {},
  "acls": [],
  "methods": {}
}
```

### Required fields

```
eventId: alphanumeric, globally unique
post_date: UTC date, format: "date_optional_time" (YYYY-MM-DD) # human-readable date will ease updates for demos
indexed_date: UTC date, format: "date_optional_time" (YYYY-MM-DD) # for stats
location: array in form [latitude, longitude] # irregular order is from legacy hashtag source
event_source: string, ex. "sandbox" or "hashtag")
```

### Optional fields

```
num_images: num. of images (for heatmap weight)
num_users: num. of users (for heatmap weight)
tag: hashtag (tag cloud)
extra: object, arbitrary data for i.e. network graphs
```
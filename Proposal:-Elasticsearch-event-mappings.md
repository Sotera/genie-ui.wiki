### Required fields

```
id: alphanumeric, globally unique
post_date: UTC date, format: "date_optional_time" (YYYY-MM-DD) # human-readable date will ease updates for demos
location: array in form [latitude, longitude] # irregular order is from legacy hashtag source
eventSource: string, ex. "sandbox" or "hashtag")
```

### Optional fields

```
num_images: num. of images (for heatmap weight)
num_users: num. of users (for heatmap weight)
tag: hashtag (tag cloud)
```
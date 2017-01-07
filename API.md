## GET /api/feed

Returns the feed collection of a user. Sorted by createdAt

### Query Params:
- uid -- User Id. Returns feed items of a given user id
- type -- PUBLIC, PRIVATE. When no value specified all types will be returned.
- t -- Returns feed items which were added after a given timestamp.

### Allowed type values:
- PUBLIC -- can be visible by other users
- PRIVATE -- can't be visible by other users

### Response:
- person -- Owner of the feed
- timestamp -- Contains a date when was the last request. In milliseconds. 
- feed -- Array of feed items. Note: If parameter `t` is specified `feed` contains items which were added after `t` date.


### Example
```json
{
  "status": 200,
  "data": {
    "person": {},
    "feed": [],
    "timestamp": "1483783679380"
  }
}
```

## DELETE /api/feed

Removes a post by its id from the user's feed.

### Query Params
- id -- Post id.

### Example
```json
{
  "status": 204,
  "data": {}
}
```
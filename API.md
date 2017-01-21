## Create a post
```
POST /api/feed
```

#### Parameters

|Name|Type|Description
|----|:----:|-----------|
|data|object||
|data.graphId|string|A graph id


## Create a graph
```
POST /api/graph
```

#### Parameters
|Name|Type|Description
|----|:----:|-----------|
|url |string|URL

#### Response
Status: 201 OK

```json
{
  "status": 201,
  "data": {
    "_id": "588350a74f5ec505bd33235a",
    "urlHash": "b3ac1631d69fe9a591479936fd37153548f933fafca7dd90a06afc37e436c418",
    "updatedAt": "2017-01-21T12:14:32.289Z",
    "createdAt": "2017-01-21T12:14:32.289Z",
    "url": "https://code.tutsplus.com/courses/git-basics-states",
    "title": "Git Basics: States",
    "description": "Git has become the most widely used system for version control and sharing code. If you want to help build open-source software, or if you want to work on a professional team, understanding Git is...",
    "site": "@tutsplus",
    "hostname": "code.tutsplus.com",
    "image": {
      "_id": "588350a74f5ec505bd33235b",
      "originalUrl": "https://cms-assets.tutsplus.com/uploads/users/16/courses/1004/preview_image/states400.jpg",
      "originalUrlHash": "4f6a82cbcd68a4c5875b21cfbcc317f69f44cc447c7ef5a16289bb16f8218545",
      "s3Bucket": "linkmator",
      "s3Key": "imageObjects/cms-assets.tutsplus.com/4f6a82cbcd68a4c5875b21cfbcc317f69f44cc447c7ef5a16289bb16f8218545",
      "protocol": "https"
    }
  }
}
```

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
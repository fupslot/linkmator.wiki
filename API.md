## Delete a post

```
DELETE /api/posts?id=
```

#### Parameters

|Name|Type|Description
|----|:----:|-----------|
|id|string|A post id

#### Response
Status: 200 OK

```json
{
  "status": 200,
  "data": {}
}
```

## Get posts

```
GET /api/posts
```

#### Response
Status: 200 OK

```json
{
  "status": 200,
  "data": {
    "person": {
      "_id": "586f896fa6b5ac97377a7d61",
      "updatedAt": "2017-01-06T12:11:27.929Z",
      "createdAt": "2017-01-06T12:11:27.929Z",
      "username": "fupslot@gmail.com",
      "email": "fupslot@gmail.com",
      "href": "https://api.stormpath.com/v1/accounts/1vA6ZYC7O23VSMGwTN29kQ",
      "givenName": "Eugene",
      "surname": "Brodsky",
      "gravatarUrl": "//www.gravatar.com/avatar/0f5bf15ab9f380f877db48b86566c08e?d=identicon",
      "emailMd5Hash": "0f5bf15ab9f380f877db48b86566c08e"
    },
    "posts": [
      {
        "_id": "588361fbbb1a171201ddd359",
        "updatedAt": "2017-01-21T13:28:27.722Z",
        "createdAt": "2017-01-21T13:28:27.722Z",
        "owner": "586f896fa6b5ac97377a7d61",
        "graph": {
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
            "originalUrl": "https://cms-assets.tutsplus.com/uploads/users/16/courses/1004/preview_image/states400.jpg",
            "originalUrlHash": "4f6a82cbcd68a4c5875b21cfbcc317f69f44cc447c7ef5a16289bb16f8218545",
            "s3Bucket": "linkmator",
            "s3Key": "imageObjects/cms-assets.tutsplus.com/4f6a82cbcd68a4c5875b21cfbcc317f69f44cc447c7ef5a16289bb16f8218545",
            "protocol": "https"
          }
        },
        "clickCount": 0
      }
    ],
    "timestamp": 1485005811290
  }
}
```

## Create a post
```
POST /api/posts
```

#### Parameters

|Name|Type|Description
|----|:----:|-----------|
|graphId|string|A graph id

#### Response
Status: 201 OK

```json
{
  "status": 201,
  "data": {
    "post": {
      "_id": "58835f0e58e1a0106a3ed746",
      "updatedAt": "2017-01-21T13:15:58.635Z",
      "createdAt": "2017-01-21T13:15:58.635Z",
      "owner": {
        "_id": "586f896fa6b5ac97377a7d61",
        "updatedAt": "2017-01-06T12:11:27.929Z",
        "createdAt": "2017-01-06T12:11:27.929Z",
        "username": "fupslot@gmail.com",
        "email": "fupslot@gmail.com",
        "href": "https://api.stormpath.com/v1/accounts/1vA6ZYC7O23VSMGwTN29kQ",
        "givenName": "Eugene",
        "surname": "Brodsky",
        "gravatarUrl": "//www.gravatar.com/avatar/0f5bf15ab9f380f877db48b86566c08e?d=identicon",
        "emailMd5Hash": "0f5bf15ab9f380f877db48b86566c08e"
      },
      "graph": {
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
          "originalUrl": "https://cms-assets.tutsplus.com/uploads/users/16/courses/1004/preview_image/states400.jpg",
          "originalUrlHash": "4f6a82cbcd68a4c5875b21cfbcc317f69f44cc447c7ef5a16289bb16f8218545",
          "s3Bucket": "linkmator",
          "s3Key": "imageObjects/cms-assets.tutsplus.com/4f6a82cbcd68a4c5875b21cfbcc317f69f44cc447c7ef5a16289bb16f8218545",
          "protocol": "https"
        }
      },
      "clickCount": 0
    }
  }
}
```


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
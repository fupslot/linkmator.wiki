## Share a post

```
POST /api/share/post
```

#### Parameters

|Name|Type|Description
|----|:----:|-----------|
|postId|string|A post id
|recipients|array|A list of users which this post will be shared with. Id or a user mail|
#### Response
Status: 200 OK

```json
{
  "status": 200,
  "data": {}
}
```
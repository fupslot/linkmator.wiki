## Get a friend list

```
GET /api/friends
```
Returns a list of friends. (Only who approved the friendship)

#### Parameters

|Name|Type|Description
|----|:----:|-----------|
|query|string| When this parameter is specified it will return a list where each person name matches its value

#### Response
Status: 200 OK

```json
{
  "status": 200,
  "data": {
    "friends":[]
  }
}
```
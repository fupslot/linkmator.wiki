## Post

Stores user's posts

#### Attributes
- owner `mongoId` -- owner of a post
- graph `object` -- graph object, when available
- sharedBy `mongoId` -- user how shared a post, when available
- clickCount `number` -- number of clicks
- upvoteCount `number` -- number of up votes, when availbale


## Graph

Stores graphs that user add

#### Attributes
- url `string`
- urlHash `string`
- hostname 
- title
- desc
- image `object`
  - url `string` -- image's original url
  - urlHash `string` -- image's url hash
  - s3Key `string` -- amazon s3 object key (doesn't contain an `endpoint` and a bucket name)
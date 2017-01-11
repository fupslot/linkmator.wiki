## Post

Stores user's posts

#### Attributes
- owner `mongoId` -- owner of a post
- graph `object` -- graph object, when available
- comment `string` -- this text will be added above the graph
- sharedBy `mongoId` -- user how shared a post, when available
- clickCount `number` -- number of clicks
- upvoteCount `number` -- number of up votes, when availbale


## Graph

Stores graphs that user add

#### Attributes
- url `string` -- graph's url
- urlHash `string` -- graph's url hash string
- hostname -- graph's hostname
- title -- graph's title
- desc -- graph's description, when available
- image `object`
  - url `string` -- image's original url
  - urlHash `string` -- image's url hash
  - s3Key `string` -- amazon s3 object key (doesn't contain an `endpoint` and a bucket name)


## User

Stores users

#### Attributes
- email `string`
- emailMd5Hash `string`
- gravatarUrl `string`
- username `string`
- givenName `string`
- surname `string`
- stormpathHref `string`

# MongoDB

### User collection
Basics:
* UserId:generated
* UserName:String
* UserPreference:arr[String]
* UserRating:Number -> cumulated, avg
* RatingCount:Number
* PostInvolvedCount:Number
* ~~UserPostHistory?:arr[Number] -> arr of post id(s)~~ -> can be queried by Post collection, otherwise will explode user
* ...

### UserAuthentication collection
* ID:Number Unique
* Name:String
* Email: String:email
* Password: String

### Post collection
* PostId:generated
* PostDate: Date
* UserId: Number
* RestId: Number
* DishesWanted:arr[String]
* PriceRange:String
* MeetingAddress:String
* MinWantedPPL:Number
* MaxWantedPPL:Number
* Participants:arr[Number] -> user id(s)
* CommentsOnRest:arr[Number] -> arr of comment id(s)
* RestRating:Number -> avg by all participants
* ...

### Restaurant Collection
* RestId: Generated
* RestName: String
* PlaceAddress: String
* Rate: Number
* Latitude: Number
* Longitude: Number -> Future GMap API use

### RestComment collection
* CommentId:generated
* PostId: Number
* UserId: Number
* RestId: Number
* Comment: String

### UserComment collection
* CommentId:generated
* PostId: Number
* CommenterId: Number
* CommenteeId: Number
* Comment: String
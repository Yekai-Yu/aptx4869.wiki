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
* RestuarantName:String
* Latitude: Number
* Longitude: Number -> Future GMap API use
* DishesWanted:arr[String]
* PriceRange:String
* PlaceAddress:String
* MeetingAddress:String
* MinWantedPPL:Number
* MaxWantedPPL:Number
* Participants:arr[Number] -> user id(s)
* CommentsOnRest:arr[Number] -> arr of comment id(s)
* RestRating:Number -> avg by all participants
* ...

### RestComment collection
* CommentId:generated
* PostId: Number
* UserId: Number
* Comment: String

### UserComment collection
* CommentId:generated
* PostId: Number
* CommenterId: Number
* CommenteeId: Number
* Comment: String
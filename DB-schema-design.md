# MongoDB

### User collection
Basics:
* UserId:generated
* UserName:String
* UserPreference:String
* UserRating:Number -> cummulated
* RatingCount:Number
* PostInvolvedCount:Number
* ~~UserPostHistory?:arr[Number] -> arr of post id(s)~~ -> can be queried by Post collection, otherwise will explode user
* ...

### UserAuthentication collection
* ID:Number
* Name:String
* Password: String

### Post collection
* PostId:generated
* PlaceName:String
* DishesWanted:arr[String]
* PriceRange:String
* PlaceAddress:String
* MeetingAddress:String
* WantedPPL:String -> (> < = etc..)
* Participants:arr[Number] -> user id(s)
* CommentsOnPlace:arr[Number] -> arr of comment id(s)
* RatingOnPlace:Number -> avg by all participant
* ...

### Comment collection
* CommentId:generated
* UserId:num
* Comment:string
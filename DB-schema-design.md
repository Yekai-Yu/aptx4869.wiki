# MongoDB

### User collection
Basics:
* UserId:generated
* UserPWD:string
* UserName:string
* UserPreference:string
* UserRating:num -> cummulated
* RatingCount:num
* PostInvolvedCount:num
* UserPostHistory?:arr[num] -> arr of post id(s)
* ...

### Post collection
* PostId:generated
* PlaceName:string
* DishesWanted:arr[string]
* PriceRange:string
* PlaceAddress:string
* MeetingAddress:string
* WantedPPL:string -> (> < = etc..)
* Participants:arr[num] -> user id(s)
* CommentsOnPlace:arr[num] -> arr of comment id(s)
* RatingOnPlace:num -> avg by all participant
* ...

### Comment collection
* CommentId:generated
* UserId:num
* Comment:string
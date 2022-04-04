


table Users {
  id serial [pk]
  username varcharacter [not null, unique]
  password varcharacter [not null]
  email varcharacter [not null, unique]
}

table JoinFriends {
  id serial [pk]
  userId integer [not null]
  friendId integer [not null]
}


table Difficulties {
  id serial [pk]
  level varcharacter [not null]
}

table Cities {
  id seiral [pk]
  name varcharacter [not null]
}

table States {
  id serial [pk]
  name varcharacter [not null]
}

table Tags {
  id serial [pk]
  name varcharacter
}

table Hikes {
  id serial [pk]
  userId integer
  cityId integer
  stateId integer
  elevation integer
  difficultyId integer
}

table Collections {
  id serial [pk]
  userId integer
  name varcharacter
}

table JoinHikeCollections {
  id serial [pk]
  hikeId integer
  collectionId integer
}

table JoinHikeTags {
  id serial [pk]
  hikeId integer
  tagId integer
}

table Reviews {
  id serial [pk]
  hikeId integer [not null]
  rating integer
  title varcharacter
  comment text
  dateHike dateonly
}

table JoinReviewLikes {
  id serial [pk]
  reviewId integer
  userId integer
}


Ref: "Hikes"."cityId" < "Cities"."id"

Ref: "Hikes"."stateId" < "States"."id"

Ref: "Hikes"."difficultyId" < "Difficulties"."id"


Ref: "Hikes"."id" < "JoinHikeTags"."hikeId"

Ref: "Tags"."id" < "JoinHikeTags"."tagId"

Ref: "Hikes"."id" < "Reviews"."hikeId"

Ref: "Reviews"."id" < "JoinReviewLikes"."reviewId"

Ref: "Users"."id" < "JoinReviewLikes"."userId"

Ref: "Users"."id" < "Collections"."userId"

Ref: "Hikes"."id" < "JoinHikeCollections"."hikeId"

Ref: "Collections"."id" < "JoinHikeCollections"."collectionId"

Ref: "Users"."id" < "JoinFriends"."userId"

Ref: "Users"."id" < "JoinFriends"."friendId"
![Screen Shot 2022-04-04 at 4 56 09 PM](https://user-images.githubusercontent.com/97005157/161652814-8cd3e1f5-5cce-4c0e-97ce-2af564fb8a5d.png)

```
table Users {
  id serial [pk]
  username varcharacter [not null, unique]
  password varcharacter [not null]
  email varcharacter [not null, unique]
}
```
```
table JoinFriends {
  id serial [pk]
  userId integer [not null]
  friendId integer [not null]
}
Ref: "Users"."id" < "JoinFriends"."userId"
Ref: "Users"."id" < "JoinFriends"."friendId"
```
```
table Difficulties {
  id serial [pk]
  level varcharacter [not null]
}
```
```
table Cities {
  id seiral [pk]
  name varcharacter [not null]
}
```
```
table States {
  id serial [pk]
  name varcharacter [not null]
}
```
```
table Tags {
  id serial [pk]
  name varcharacter
}
Ref: "Tags"."id" < "JoinHikeTags"."tagId"
```
```
table Hikes {
  id serial [pk]
  userId integer
  cityId integer
  stateId integer
  elevation integer
  difficultyId integer
}
Ref: "Hikes"."cityId" < "Cities"."id"
Ref: "Hikes"."stateId" < "States"."id"
Ref: "Hikes"."difficultyId" < "Difficulties"."id"
```
```
table Collections {
  id serial [pk]
  userId integer
  name varcharacter
}
Ref: "Users"."id" < "Collections"."userId"
```
```
table JoinHikeCollections {
  id serial [pk]
  hikeId integer
  collectionId integer
}
Ref: "Hikes"."id" < "JoinHikeCollections"."hikeId"
Ref: "Collections"."id" < "JoinHikeCollections"."collectionId"
```
```
table JoinHikeTags {
  id serial [pk]
  hikeId integer
  tagId integer
}
Ref: "Hikes"."id" < "JoinHikeTags"."hikeId"
```
```
table Reviews {
  id serial [pk]
  userId integer [not null]
  hikeId integer [not null]
  rating integer
  title varcharacter
  comment text
  dateHike dateonly
}
Ref: "Hikes"."id" < "Reviews"."hikeId"
```
```
table JoinReviewLikes {
  id serial [pk]
  reviewId integer
  userId integer
}
Ref: "Reviews"."id" < "JoinReviewLikes"."reviewId"
Ref: "Users"."id" < "JoinReviewLikes"."userId"
```

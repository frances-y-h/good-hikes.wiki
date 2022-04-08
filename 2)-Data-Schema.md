![Screen Shot 2022-04-08 at 12 54 45 PM](https://user-images.githubusercontent.com/97005157/162517342-cff9d161-0cb2-4067-bfa3-ae0b86aa90fb.png)

```
table Users {
  id serial [pk]
  username varcharacter [not null, unique]
  password varcharacter [not null]
  email varcharacter [not null, unique]
}
```

```
table Difficulties {
  id serial [pk]
  level varcharacter [not null]
}
```
```
table CityParks {
  id seiral [pk]
  name varcharacter [not null]
}
```
```
table States {
  id serial [pk]
  abbriviation varchar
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
table RouteTypes {
  id serial [pk]
  name varcharacter
}
```
```
table Hikes {
  id serial [pk]
  cityParkId integer
  stateId integer
  name varcharacter [not null]
  length numeric
  elevationChange integer
  difficultyId integer
  parking boolean
  restrooms boolean
  paved boolean
  routeTypeId integer
  dogFriendly boolean
  imgUrl text
}
Ref: "Hikes"."cityParkId" < "CityParks"."id"
Ref: "Hikes"."stateId" < "States"."id"
Ref: "Hikes"."difficultyId" < "Difficulties"."id"
Ref: "Hikes"."id" < "Reviews"."hikeId"
Ref: "Hikes"."routeTypeId" < "RouteTypes"."id"
```
```
table Collections {
  id serial [pk]
  userId integer
  name varcharacter
}
Ref: "Collections"."id" < "JoinHikeCollections"."collectionId"
Ref: "Users"."id" < "Collections"."userId"
```
```
table JoinHikeCollections {
  id serial [pk]
  hikeId integer
  collectionId integer
}
Ref: "Hikes"."id" < "JoinHikeCollections"."hikeId"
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
Ref: "Reviews"."userId" < "Users"."id"
```

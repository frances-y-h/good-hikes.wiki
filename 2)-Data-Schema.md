<img width="771" alt="Screen Shot 2022-04-09 at 8 19 05 PM" src="https://user-images.githubusercontent.com/97005157/162599963-362a70b4-aae3-4ad1-89fd-347402f2e9d0.png">


```
npx sequelize model:generate --name Tag --attributes name:string
npx sequelize model:generate --name CityPark --attributes name:string
npx sequelize model:generate --name State --attributes abbreviation:string,state:string
npx sequelize model:generate --name RouteType --attributes name:string
npx sequelize model:generate --name Difficulty --attributes level:string
npx sequelize model:generate --name User --attributes username:string,email:string,hashedPassword:string
npx sequelize model:generate --name Hike --attributes cityParkId:integer,stateId:integer,name:string,length:numeric,elevationChange:integer,difficultyId:integer,routeTypeId:integer,imgUrl:text
npx sequelize model:generate --name Collection --attributes userId:integer,name:string
npx sequelize model:generate --name Review --attributes userId:integer,hikeId:integer,rating:integer,title:string,comment:text,dateHike:dateonly
npx sequelize model:generate --name JoinHikeCollection --attributes hikeId:integer,collectionId:integer
npx sequelize model:generate --name JoinHikeTag --attributes hikeId:integer,tagId:integer

npx dotenv sequelize db:migrate

npx sequelize seed:generate --name tag-data &&
npx sequelize seed:generate --name cityPark-data &&
npx sequelize seed:generate --name state-data &&
npx sequelize seed:generate --name routeType-data &&
npx sequelize seed:generate --name difficulty-data &&
npx sequelize seed:generate --name user-data &&
npx sequelize seed:generate --name hike-data &&
npx sequelize seed:generate --name collection-data &&
npx sequelize seed:generate --name review-data &&
npx sequelize seed:generate --name joinHikeCollection-data &&
npx sequelize seed:generate --name joinHikeTag-data

npx dotenv sequelize db:seed:all

```



```
table Users {
  id serial [pk]
  username varcharacter [not null, unique]
  email varcharacter [not null, unique]
  hashedPassword varcharacter [not null]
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
  routeTypeId integer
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
  comment text
  dateHike dateonly
}
Ref: "Reviews"."userId" < "Users"."id"
```

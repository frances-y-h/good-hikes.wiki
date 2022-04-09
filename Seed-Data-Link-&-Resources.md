[Seed Data Google Doc](https://docs.google.com/spreadsheets/d/1DlXcmttC2I4ck66_5scPWm3lKQj1VHfdb2s-GnpV4w4/edit#gid=1546219720)



Loyalty Free images: https://unsplash.com/

Pexels: https://www.pexels.com/search/loyalty/


JoinHikeTags  Table Data Generator:
```js
let numOfHikes = 48;
let numOfTags = 15;
let tagArr = [];
for (let k = 1; k <= numOfTags; k++) {
  tagArr.push(k);
}

let seed = [];


for (let hikeId = 1; hikeId <= numOfHikes; hikeId++) {
  let min = 4;
  let max = 6;
  let totalTags = Math.floor(Math.random() * (max - min + 1) + min);
  let tagArrCopy = tagArr.slice();
  for (let j = 1; j <= totalTags; j++) {
    let random = Math.floor(Math.random() * tagArrCopy.length);
    let randomTagId = tagArrCopy.splice(random, 1);
    seed.push(`{hikeId: ${hikeId}, tagId: ${randomTagId}, createdAt: new Date(), updatedAt: new Date()},`)
  }
}

console.log(seed.join(''))
```

object version
```js
let numOfHikes = 48;
let numOfTags = 15;
let tagArr = [];
for (let k = 1; k <= numOfTags; k++) {
  tagArr.push(k);
}

let seed = [];


for (let hikeId = 1; hikeId <= numOfHikes; hikeId++) {
  let min = 4;
  let max = 6;
  let totalTags = Math.floor(Math.random() * (max - min + 1) + min);
  let tagArrCopy = tagArr.slice();
  for (let j = 1; j <= totalTags; j++) {
    let random = Math.floor(Math.random() * tagArrCopy.length);
    let randomTagId = tagArrCopy.splice(random, 1)[0];
    let obj = {};
    obj.hikeId = hikeId;
    obj.tagId = randomTagId;
    obj.createdAt = new Date();
    obj.updatedAt = new Date();

    seed.push(obj)
  }
}

console.log(seed);

```
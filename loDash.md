## _.fill()
> fill special data to data
```
_.fill(Array(3), true)
// [true, true, true]
```

## _.pluck()
> extract the value of specific key for object in the array constructed object.
```
var users = [
  {
    id: 1,
    name: "Chris",
  },
  {
    id: 2,
    name: "Mike",
  },
  {
    id: 3,
    name: "Sam",
  },
]

_.pluck(users, "id")
// [1, 2, 3]
```

### _.every() every(collection, [predicate=.identity], [thisArg])
> check all data in array or object by iterating and then this will return true when all data get true.
> Actually, this is useful on unit test.
```
it("should filtered by gift id", function (done) {
  request(app)
    .get("/api/giftTakings?GiftId=1")
    .end(function (err, res) {
      if (err) throw err

      _.every(res.body, function (giftTaking) {
        return giftTaking.GiftId === 1
      }).should.be.true
      done()
    })
})
```

### _.omit() and _.remove()
> omit will remove specific key or value for object, and this will return new object from original object.
```
function update(req, res) {
  var value = _.omit(req.body, _.isUndefined);
  if (_.isEmpty(value)) {
    return res.status(400).json({error: 'parameter is empty'});
  }

  // ...
}
```
> .remove(array, [predicate=.identity], [thisArg])
> remove return the removed array from original array. this is for array.
```
var array = [1, 2, 3, 4]
var evens = _.remove(array, function (n) {
  return n % 2 == 0
})

console.log(array)
// → [1, 3]

console.log(evens)
// → [2, 4]
```

### _.toArray()
> this is to generate the array from the object. And this will return a split word when the spring came into.
```
function update(req, res) {
  var ids = _.toArray(req.params.id) // req.params.id = '1,2,3';
  // ids = ['1', '2', '3'] 이렇게 나올줄 알았다.
  // 그러나
  // ids = [ '1', ',', '2', ',', '3' ] 이렇게 나온다.
}
```

### _.includes. _.includes(collection, target, [fromIndex=0])
> check the value is in or not.
```
// 배열에 값이 있는지 찾습니다.
_.includes([1, 2, 3], 1);
// → true

// index에 해당 값이 있는지 찾습니다.
_.includes([1, 2, 3], 1, 2);
// → false

// 일치하는 값이 있는지 찾습니다.
_.includes({ 'user': 'fred', 'age': 40 }, 'fred');
// → true

// 일치하는 값이 문자열 안에 있는지 찾습니다.
_.includes('pebbles', 'eb');
// → true
```

### _.filter .filter(collection, [predicate=.identity], [thisArg])
> return array of mached values
```
// 콜백함수를 실행하여 true를 반환하는 값들의 배열을 반환합니다.
_.filter([4, 5, 6], function(n) {
  return n % 2 == 0;
});
// → [4, 6]

var users = [
  { 'user': 'barney', 'age': 36, 'active': true },
  { 'user': 'fred',   'age': 40, 'active': false }
];

// 입력한 object의 key와 value들을 모두 포함하는 객체들을 배열로 반환합니다.
_.filter(users, { 'age': 36, 'active': true });
// → [{ 'user': 'barney', 'age': 36, 'active': true }]

// 입력한 key와 value가 있는 객체들을 배열로 반환합니다.
_.filter(users, 'active', false);
// → [{ 'user': 'barney', 'age': 36, 'active': true }]

// 입력한 key값이 true인 객체들을 배열로 반환합니다.
_.filter(users, 'active');
// → [{ 'user': 'barney', 'age': 36, 'active': true }]
```
### _.map.  .map(collection, [iteratee=.identity], [thisArg])
> return computed array
```
function timesThree(n) {
  return n * 3;
}

// 해당함수를 실행하고 그 결과를 배열로 반환합니다.
_.map([1, 2], timesThree);
// → [3, 6]

// 해당함수를 실행하고 그 결과를 배열로 반환합니다.
_.map({ 'a': 1, 'b': 2 }, timesThree);
// → [3, 6]

var users = [
  { 'user': 'barney' },
  { 'user': 'fred' }
];

// key값만 집어넣을 경우 해당 value값들을 배열로 반환해줍니다.
_.map(users, 'user');
// → ['barney', 'fred']
```

### _,find find(collection, [predicate=.identity], [thisArg])
> return the first value to be ture
```
var users = [
  { 'user': 'barney',  'age': 36, 'active': true },
  { 'user': 'fred',    'age': 40, 'active': false },
  { 'user': 'pebbles', 'age': 1,  'active': true }
];

// 콜백함수가 처음으로 참이되는 객체를 반환
_.find(users, function(chr) {
  return chr.age < 40;
});
// → { 'user': 'barney',  'age': 36, 'active': true }

// 객체의 키와 value가 모두 일치하는 처음의 객체 반환
_.find(users, { 'age': 1, 'active': true });
// → { 'user': 'pebbles', 'age': 1,  'active': true }

// 객체의 키와 value가 모두 일치하는 처음의 객체 반환
_.find(users, 'active', false);
// → { 'user': 'fred',    'age': 40, 'active': false }

// 해당 키가 처음으로 true가 되는 객체 반환
_.find(users, 'active');
// → { 'user': 'barney',  'age': 36, 'active': true }
```

### _.forEach  forEach(collection, [iteratee=.identity], [thisArg])
```
// 배열은 한개의 값씩 대입하여 함수를 실행시킵니다.
_([1, 2]).forEach(function(n) {
  console.log(n);
}).value();
// 1
// 2

// object는 한개의 value와 키를 대입하여 함수를 실행시킵니다.
_.forEach({ 'a': 1, 'b': 2 }, function(n, key) {
  console.log(n, key);
});
// 1
// "a"
// 2
// "b"
```

### _.reduce  .reduce(collection, [iteratee=.identity], [accumulator], [thisArg])
> return computed value
```
// reduce는 콜백함수의 첫번째 인자로 전의 함수가 실행시킨 결과를 받습니다.
// 그리고 함수가 모두 실행된 뒤에 결과를 반환합니다.
_.reduce([1, 2], function(total, n) {
  return total + n;
});
// → 3

// reduce는 콜백함수의 첫번째 인자로 전의 함수가 실행시킨 결과를 받습니다.
// 그리고 함수가 모두 실행된 뒤에 결과를 반환합니다.
_.reduce({ 'a': 1, 'b': 2 }, function(result, n, key) {
  result[key] = n * 3;
  return result;
}, {});
// → { 'a': 3, 'b': 6 }
```

### deepClone()
```
import * as _ from 'lodash';
 
const object1 = {
  a: 1,
  b: 2
};

const object2 = _.cloneDeep(object1);
object2.a = 100;

console.log(object2.a); //100
console.log(object2.b); //2
```

### chain
Creates a lodash wrapper instance that wraps value with explicit method chain sequences enabled. The result of such sequences must be unwrapped with _#value.
```
var users = [
  { 'user': 'barney',  'age': 36 },
  { 'user': 'fred',    'age': 40 },
  { 'user': 'pebbles', 'age': 1 }
];
 
var youngest = _
  .chain(users)
  .sortBy('age')
  .map(function(o) {
    return o.user + ' is ' + o.age;
  })
  .head()
  .value();
```
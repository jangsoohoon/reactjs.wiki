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

### _.every()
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


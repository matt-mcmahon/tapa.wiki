An *Invariant* is an object specification that describes a condition that should be true.
Specifically, it's an object with one or more of the following properties:

* `message`
  A _string_ that identifies the invariant being tested, 
  for example: `"adding 5, 6 should return 11"`.
  It will be included in the [[report]].

* `predicate`
  A _function_ that returns `true` if the invariant holds.
  See [[predicate]] for more information.
 
* `actual`
  The JavaScript value that should satisfy the invariant.
  This property is required if _expected_ exists.

* `expected`
  The JavaScript value we want to compare _actual_ to.
  If this property exists, you must also define _actual_.

A property exists if the invariant object's `hasOwnProperty(propertyName)` method 
returns **true** for that _propertyName_.
For example, the following invariant will be satisfied if `shouldReturnUndefined()` returns `undefined`:

```js
invariant({ 
  actual: shouldReturnUndefined(), 
  expected: undefined
})
```


## Assert

The [[assert]] function expects an _invariant_ as it's only argument.

```
Assert :: Object -> Invariant
```

If instead of an object, you pass _string_ or a _function_, 
assert will treat its argument as a comment or predicate, respectively.
Specifically:

* `Assert :: String -> Invariant`
  This is the same as defining only the _message_ property on the object you pass to assert,
  and will create a comment-style invariant.
  Comments are not counted as passing/failing, and are simply added to the [[report]].

* `Assert :: Predicate -> Invariant`
  This is the same as defining only the _predicate_ property on the object you pass to assert.
  This is a good option if you're testing something that can't be easily represented as a JavaScript value.
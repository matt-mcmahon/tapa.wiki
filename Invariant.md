An *invariant* is an object which describes a condition that should be true.
The invariant definition object should have one or more of the following properties:

* `message {string}` -
  Description of the invariant being tested.
  Will be included in the test results.

* `predicate {function}` -
  A function that returns `true` if the invariant holds.
  See [[predicate]] for more information.
 
* `actual {any}` -
  The actual value being tested. 
  This property is required if _expected_ exists.

* `expected {any}` -
  The expected value being tested.
  If this property is defined, you must also define _actual_.

Properties are considered to exist if the object's `hasOwnProperty(propertyName)` method returns **true** for that _propertyName_.
For example, the following Invariant holds if `shouldReturnUndefined()` returns `undefined`:

```js
invariant({ 
  actual: shouldReturnUndefined(), 
  expected: undefined
})
```


## Overrides

You may pass a _string_ or _[[predicate]]_ function as the only argument to invariant.

* `invariant :: String -> Invariant`
  This is the same as defining only the _message_ property on your invariant object,
  and will create a comment-style invariant.
  Comments are not counted as passing/failing, and are simply added to the [[report]].

* `invariant :: Predicate -> Invariant`
  This is the same as defining only the _predicate_ property on your invariant object.
  This is a good option if you're testing something that can't be easily described as a JavaScript value.
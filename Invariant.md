`invariant :: Object|String|Function -> Invariant`

An *Invariant* is an object with one or more of the following properties.

* **message**, _string_: a description of the invariant being tested.
  Will be included in the test results.

* **[[predicate]]**, _function_: a function that returns `true` if the invariant holds.
  Will function will receive _expected_ and/or _actual_, if one or both properties exist.
 
* **[[actual]]**, _any_: the actual value being tested. 
  This property is required if _expected_ exists.

* **[[expected]]**, _any_: the expected value being tested.
  If this property is defined, you must also define _actual_.

Properties are considered to exist if the object's `hasOwnProperty(propertyName)` method returns true.
For example, the following Invariant holds if `shouldReturnUndefined()` returns `undefined`:

```js
invariant({ 
  actual: shouldReturnUndefined(), 
  expected: undefined
})
```


## Signature

The `invariant` function takes an object that defines the conditions that must hold for the invariant to pass.
There are two shortcut signatures:

* `invariant :: String -> Invariant`
  This is the same as defining only the _message_ property on your invariant object,
  and will create a comment-style invariant.
  Comments are not counted as passing/failing, and are simply added to the [[report]].

* `invariant :: Predicate -> Invariant`
  This is the same as defining only the _predicate_ property on your invariant object.
  This is a good option if you're testing something that can't be easily described as a JavaScript value.
An *Invariant* is an _object_ specification that describes an [[Assertion|Assert]], and must have one or more of the following properties:

* **`message`**:
  A _string_ that identifies what we want to assert, for example: `"adding 5, 6 should return 11"`.
  This message will be included in the [[report]].

* **`predicate`**:
  A _function_ that returns `true` if the assertion is true.
  See [[predicate]] for more information.
 
* **`actual`**:
  The JavaScript value that should satisfy the assertion.
  This property is required if _expected_ exists.

* **`expected`**:
  The JavaScript value we want to compare _actual_ to.
  If this property exists, you must also define _actual_.


## Existence

A property is exist if the invariant object's `hasOwnProperty(propertyName)` method returns **true** for that _propertyName_.
For example, the following assertion will be satisfied if `shouldReturnUndefined()` returns `undefined`:

```js
assert({ 
  actual: shouldReturnUndefined(), 
  expected: undefined
})
```
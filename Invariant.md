`invariant :: Object|String|Function -> Invariant`

An *Invariant* is an object with one or more of the following properties.

* **message**, _string_: a description of the invariant being tested.

* **[[predicate]]**, _function_: a function that returns `true` if the invariant holds.
 
* **[[actual]]**, _any_: the actual value being tested.

* **[[expected]]**, _any_: the expected value being tested.
  If you define an **expected** value you _must_ also define an **actual** value.
  If you define a **predicate**, 
  the _expected_ and _actual_ values will be passed as arguments to the _predicate_, 
  in that order.

Properties are considered to exist if the object's `hasOwnProperty(propertyName)` method returns true.
For example, the following Invariant holds if `somefunc()` returns `undefined`:

```js
invariant({ 
  actual: somefunc(), 
  expected: undefined
})
```

Tapas will consider `undefined` to be the literal value of _expected_, 
and will compare _actual_ to `undefined`, 
and would have passed `undefined` as the first argument if a predicate were assigned.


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


## Actual Values

Unless a _predicate_ exists, objects (including Arrays, etc.) will be compared to the _expected_ value 
using [Ramda's _equals_ algorithm](http://ramdajs.com/docs/#equals).
If you omit both an _expected_ value and a _predicate_, 
then the invariant will hold unless the actual value is empty,
[according to Ramda's _isEmpty_ algorithm](http://ramdajs.com/docs/#isEmpty).
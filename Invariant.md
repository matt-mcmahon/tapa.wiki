An *Invariant* is an object with one or more of the following properties.

* `message` _string_: a description of the invariant being tested.

* `predicate` _function_: a function that should return `true` if the invariant holds.
  If any value other than `true` is returned, Tapa will assume that the invariant failed.
  For example, if your predicate function returns `1`, Tapa will report that the invariant failed.
 
* `actual` _any_: the actual value being tested.
  Non-object values are treated literally, and can be any valid JavaScript value including `undefined`.
  Unless a _predicate_ exists, objects (including Arrays, etc.) will be compared to the _expected_ value 
  using [Ramda's _equals_ algorithm](http://ramdajs.com/docs/#equals).
  If you omit both an _expected_ value and a _predicate_, 
  then the invariant will hold unless the actual value is empty,
  [according to Ramda's _isEmpty_ algorithm](http://ramdajs.com/docs/#isEmpty).

* `expected` _any_: the expected value being tested.
  If you define an **expected** value you _must_ also define an **actual** value.
  If you define a **predicate**, 
  the _expected_ and _actual_ values will be passed as arguments to the _predicate_, 
  in that order.

Properties are considered to exist if the object's `hasOwnProperty(propertyName)` method returns true.
This means that given the expression `invariant({ actual: undefined })`,
Tapas will consider `undefined` to be the literal value of _actual_, 
and will compare it to _expected_, pass it as the actual value to _predicate_, etc.


## Signature

`invariant :: Object|String|Function -> Invariant`

The `invariant` function takes an object that defines the conditions that must hold for the invariant to pass.
There are two shortcut signatures:

* `invariant :: String -> Invariant`
  This is the same as defining only the _message_ property on your invariant object,
  and will create a comment-style invariant.
  Comments are not counted as passing/failing, and are simply added to the [[report]].

* `invariant :: Predicate -> Invariant`
  This is the same as defining only the _predicate_ property on your invariant object.
  This is a good option if you're testing something that can't be easily described as a JavaScript value.


## Predicates

`Predicate :: [Expected, ] [Actual] => True|Any`

A predicate is a function that should return **true** if the invariant holds, 
and it will be counted as a passing test.
If your predicate returns _anything other than `true`_, 
Tapas will count the invariant as a failing test and will print details about the returned value in the report.

The properties you include in your invariant can change how the predicate function is invoked.

- `predicate(expected, actual)`: 
  if both an _expected_ and _actual_ value exist, 
  then Tapas will pass these values (in that order) to your predicate function.

- `predicate(actual)`: 
  if only the _actual_ value exists,
  then Tapas will pass that value as the only argument to the predicate function.

- `predicate()`: 
  if neither _expected_ nor _actual_ exist,
  then Tapas will execute your predicate function without any arguments.

Finally, if your predicate _throws_ or returns an _Error_ object,
the invariant will fail, and Tapas will include the Error's details in the report.
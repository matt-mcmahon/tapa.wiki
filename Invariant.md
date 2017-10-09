An *Invariant* is an object with one or more of the following properties.

* `message` _string_: a description of the invariant being tested.

* `predicate` _function_: a function that should return `true` if the invariant holds.
  If any value other than `true` is returned, Tapa will assume that the invariant failed.
  For example, if your predicate function returns `1`, Tapa will report that the invariant failed.
 
* `actual` _any_: the actual value being tested. 
  This value is treated literally, and can be any valid JavaScript value including `undefined`.
  If an **expected** value is given, but not a **predicate**, 
  then the actual and expected values are compared using Node's deep equal algorithm.
  If you omit both an expected value and a predicate, 
  then the invariant will hold unless the actual value is [[empty]].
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
  Will create a comment-style invariant.
  Comments are not counted as passing/failing invariants, and are simply added to the [[report]].

* `invariant :: Predicate -> Invariant`
  If a test doesn't have a good value to use as the actual value, 
  you can pass a simple function that will be invoked when the plan is executed.
  No arguments will be passed to the predicate.
  If it returns true, then the invariant passes.
  If it returns any other value, then the invariant fails.
  The predicate function's name will be used as the _message_ on the report.


## Predicates

A predicate is a function that should return either **true** or **false**.
If your predicate returns `true`, Tapas will count the invariant as a passing test.
If your predicate returns _anything other than `true`_, Tapas will count the invariant as failing.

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
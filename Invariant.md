An *Invariant* is an object with one or more of the following properties:

* `message` _string_: a description of the invariant being tested.
* `predicate` _function_: a function that returns `true` if the invariant holds.
  It will be given one or two arguments,
  depending on if the _expected_, and _actual_ values are defined.
  For example, `predicate(expected, actual)`, `predicate(actual)`, or just `predicate()`.
  
* `actual` _any_: the actual value being tested. 
  This value is treated literally, and can be any valid JavaScript value including `undefined`.
  If an **expected** value is given, but not a **predicate**, 
  then the actual and expected values are compared using Node's deep equal algorithm.
  If you omit both an expected value and a predicate, 
  then the invariant will hold unless the actual value is [[empty]].
* `expected` _any_: the expected value being tested.
  If you define an **expected** value you _must_ also define an **actual** value.
  If you define a **predicate**, 
  the expected and actual values will be passed as arguments to the predicate, 
  in that order.

# Signature

`invariant :: Object|String|Function -> Invariant`

The `invariant` function takes an object that defines the conditions that must hold for the invariant to pass.

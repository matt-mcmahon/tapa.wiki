An *Invariant* is an object with one or more of the following properties:

* `message`, string: a description of the invariant being tested.
* `predicate`, function: a function that returns `true` if the invariant holds.
  It may be passed two optional arguments,
  an _expected_, and _actual_ value (in that order),
  if they are present on the Invariant object.
* `actual`, any: the actual value being tested. 
  This value is treated literally, and can be any valid JavaScript value including `undefined`.
  If an expected value is given, but not a predicate, 
  then the actual and expected values are compared using Node's deep equal algorithm.
  If you omit both an expected value and a predicate, 
  then the invariant will hold unless the actual value is [[empty]].
* `expected`, any: the expected value being tested.
  If you define an expected value you _must_ also define an actual value.
  If you define a predicate, 
  the expected and actual values will be passed as arguments to that predicate, 
  in that order.
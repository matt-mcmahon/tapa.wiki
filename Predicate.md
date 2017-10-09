`Predicate :: [Expected, ] [Actual] => True|Any`

A predicate is a function that takes one or more arguments and returns **true** if some condition holds, and **false** if it doesn't.
When given as a property of an [[Invariant]], Tapas will handle a predicate function intelligently:

- `predicate(expected, actual)`: 
  If the invariant has both an _expected_ and _actual_ property, 
  Tapas will pass these arguments to the predicate function in that order.

- `predicate(actual)`: 
  If the invariant has only _actual_ value, 
  Tapas will pass the actual value as the only argument to the predicate.

- `predicate()`: 
  If neither an expected or actual property is present,
  Tapas will invoke the predicate without passing in any arguments.


## Return Value

If your predicate returns _anything other than `true`_, 
then Tapas will count the invariant as a failing test.

Finally, if your predicate `throws` or returns an _Error_,
the invariant will fail, 
and Tapas will include the Error's details in the report.
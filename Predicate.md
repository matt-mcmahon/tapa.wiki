`Predicate :: [Expected], [Actual] => True|Error|Any`

A _predicate_ is a function that takes one or more arguments and returns **true** if some condition holds, and **false** if it doesn't.
When given as a property of an [[Invariant]], Tapas will handle a predicate function intelligently:

- **`predicate(expected, actual)`**
  if the invariant has both an _expected_ and _actual_ property, 
  Tapas will pass these arguments to the predicate function in that order.

- **`predicate(actual)`**
  if the invariant has only an _actual_ value,
  Tapas will pass the actual value as the only argument to the predicate.

- **`predicate()`**
  if neither an expected or actual property is present,
  Tapas will invoke the predicate without passing in any arguments.


## Return Value

If your predicate returns _anything other than **true**_, 
then Tapas will count the invariant as a failing test.
If your predicate functions `throws`, or if it returns an _Error_ object,
then the invariant will not only fail, 
but Tapas will print the error message as part of it's report.
`Predicate :: [Expected, ] [Actual] => True|Any`

A predicate is a function that takes one or more arguments and returns **true** if some condition holds, and **false** if it doesn't.
Tapas will automatically pass the _expected_ and _actual_ values (in that order, if they're both defined),
the _actual_ value (if it's defined),
or nothing as arguments when invoking the predicate function.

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
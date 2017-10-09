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


## Explicit or Implicit

If you explicitly define a predicate function to an invariant's `predicate` property,
Tapa will always use that predicate to determine if the invariant holds.
You may also omit the predicate and let Tapa determine it automatically depending on if you've assigned an _actual_ value, or an _actual_ and _expected_ value.

If you assign both an _actual_ and _expected_ value, 
Tapa will compare them using [Ramda's _equals_ algorithm](http://ramdajs.com/docs/#equals). 
For example, the following invariant will pass because the actual and expected arrays are equivalent:

```
Invariant.of({ 
  actual: [1, 2, 3], 
  expected: [1, 2, 3]
})
```

If your assign only an _actual_ value (and not an _expected_ value or a _predicate_),
then the invariant will pass if as long as the actual value is [[something]].


## Return Value

If your predicate returns _anything other than **true**_, 
then Tapa will count the invariant as a failing test.
If your predicate functions `throws` or returns an _Error_ object,
the invariant will fail and Tapas will print the Error _message_ and _stack_ as part of it's report.
`Predicate :: [Expected], [Actual] => True|Error|Any`

A _predicate_ is a function that takes one or more arguments and returns **true** if some condition holds, and **false** if it doesn't.
When given as a property of an [[Invariant]], Tapa will handle a predicate function intelligently:

- **`predicate(expected, actual)`**
  if the invariant has both an _expected_ and _actual_ property, 
  Tapas will pass these arguments to the predicate function in that order.

- **`predicate(actual)`**
  if the invariant has only an _actual_ value,
  Tapas will pass that value as the only argument to the predicate.

- **`predicate()`**
  if neither an expected or actual property is present,
  Tapas will invoke the predicate without passing in any arguments.


## Explicit and Implicit Predicates

If you don't assign a predicate property to an Invariant,
Tapa is smart enough to guess your intention in these two cases:

1. If you assign both an _actual_ and _expected_ value, 
   Tapa will assume you want to make sure these two values are equivalent,
   and it will compare them using [Ramda's _equals_ algorithm](http://ramdajs.com/docs/#equals).
   For example, the following invariant will pass because the two arrays are equivalent:

   ```
   Invariant.of({ 
     actual: [1, 2, 3], 
     expected: [1, 2, 3]
   })
   ```

2. If your assign only an _actual_ value (and not an _expected_ value or a _predicate_),
   then Tapa will assume that you just want to make sure the value is something rather than nothing.
   The test will pass **unless** the actual value is any of the following:

   - `undefined`,
   - `null`,
   - `0`,
   - `false`,
   - `NaN`,
   - an empty object, `{}`,
   - an empty array, `[]`, or 
   - an empty string, `''`.

## Return Value

If your predicate returns _anything other than **true**_, 
then Tapa will count the invariant as a failing test.
If your predicate functions `throws` or returns an _Error_ object,
the invariant will fail and Tapas will print the Error _message_ and _stack_ as part of it's report.
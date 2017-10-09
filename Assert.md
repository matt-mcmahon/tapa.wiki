```
Assert :: Object -> Invariant
```
The __assert__ function expects an Object that conforms to the [[invariant]] specification as it's only argument.
It's passed as the only argument to a [[Plan's|Plan]] _definition_ function.

It does allow for two alternate invocations:

* `Assert :: String -> Invariant`
  This is the same as defining only the _message_ property on the object you pass to assert,
  and will create a comment-style invariant.
  Comments are not counted as passing/failing, and are simply added to the [[report]].

* `Assert :: Predicate -> Invariant`
  This is the same as defining only the _predicate_ property on the object you pass to assert.
  This is a good option if you're testing something that can't be easily represented as a JavaScript value.
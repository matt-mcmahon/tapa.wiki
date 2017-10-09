```
Assert :: Object -> Invariant
```
The __assert__ function expects an Object that conforms to the [[invariant]] specification as it's only argument.
Each assertion function is specific to an [[Plan's|Plan]] instance, and is passed as the only argument to that plan's _implementation_ function. 
For example:

```js
Plan('to test something', assert => {
  assert({
    message: 'this should pass',
    actual: 1,
    expected: 1
  })
})
```

The expression `assert => { /*...*/ }` is an arrow function that contains this plan's implementation,
and the function it receives as it's `assert` argument applies to this plan specifically.


## Alternate Invocations

There are two alternate invocation forms:

```
Assert :: String -> Invariant
```
This is the same as defining only the _message_ property on the object you pass to assert,
and will create a comment-style invariant.
Comments are not counted as passing/failing, and are simply added to the [[report]].

```
Assert :: Predicate -> Invariant
```
This is the same as defining only the _predicate_ property on the object you pass to assert.
This is a good option if you're testing something that can't be easily represented as a JavaScript value.
If the predicate has a `name` property, it will be used in place of a message in the plan's report.
A plan is a list of instructions created by your test scripts.
Plans work by building a test environment, using a magical [[Assert]] function provided by the library,
and one or more [[Invariant]] objects which you provide.
For example:

```js
// my.test.js

const { plan } = require('tapa')
const my = require('./my.js')

plan('To test my.js', assert => {
  assert({
    message: 'my.js should export something',
    actual: my
  })
  assert({
    message: 'my should be an object',
    expected: 'object',
    actual: typeof my
  })
  assert({
    message: 'and it should have the expected shape',
    expected: ['a', 'b'].sort()
    actual: Object.keys(my).sort()
  })
})
.run()
```

Assert takes a single argument, an Object which conforms to the [[Invariant]] specification.
**Tapa** records each call to ``assert`` in the Plan's [[Environment]].
When you `run` this test script,
**Tapa** will build transform each object that it recorded using `assert` into a [[Future]],
that will eventually either [[Pass]] or [[Fail]] depending on the invariant being examined.

Plan has the following type signature:

```
Plan :: (Iterable, String, assert -> ()) -> Iterable, Function
```

It takes an [iterable], such as an Array to serve as the Plan's _environment_;
a string _description_ of what's being tested;
and a function, which adds one or more _assertions_ to the environment.

It returns a new `iterable` of the same type, which contains the new environment,
and a [future] which can be run to execute the plan.

[iterable]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#The_iterable_protocol
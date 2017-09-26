A **Plan** is a list of instructions created by your test scripts.

Plans work by building a test *environment*, using a magical [Assert] function provided by the library,
and one or more [Invariant] objects which you provide.

For example, given the following scripts:

```js
// my.js

module.exports = {
  a: 'a',
  b: 'b'
}
```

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

Each call to `assert` takes a single argument,
an *object* which conforms to the [Invariant specification][invariant].
*Tapa* records each call to ``assert`` by adding it to the plan's [Environment].

Finally, when you execute the `run` method on plan,
*tapa* will process each invariant in the environment,
and return a JSON-compatible object that can be stored, printed to standard out, or otherwise processed.

Plan has the following type signature:

```
Plan :: Iterable, String, Function -> Iterable, Future
```

It takes an optional [iterable], such as an Array to serve as the Plan's _environment_;
an option string _description_ of what's being tested;
and a required function, which adds one or more _assertions_ to the environment.

It returns a new `iterable` of the same type, which contains the new environment,
and a [future] which can be run to execute the plan.

[assert]: ./Assert.md
[invariant]: ./Invariant.md
[environment]: ./Environment.md
[future]: ./Future.md

[iterable]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#The_iterable_protocol
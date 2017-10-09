The _Actual Value_ is the value you want to examine as part of an [[Invariant]] test.
Primitive values and functions that you assigned to the `actual` property of the Invariant object will be treated literally;
this **includes** the primitive value `undefined`.

If the value satisfies the [[predicate]] (when compared to an optional [[expected]] value), 
then the invariant is said to hold and it will be counted as a [[passing]] test.

If you provide an expected value, but no predicate,
then the _actual_ value will be compared to the _expected_ value using 
[Ramda's _equals_ algorithm](http://ramdajs.com/docs/#equals).

If you omit both an _expected_ value and a _predicate_,
then the test will pass if the _actual_ value is [[something]],
i.e. not `null`, `undefined`, `false`, `zero`, or "empty" using 
[Ramda's _isEmpty_ function](http://ramdajs.com/docs/#isEmpty).
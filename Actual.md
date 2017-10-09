As part of an [[Invariant]], the _Actual_ value is the value that's being examined.
If the value satisfies the [[Predicate]], when compared with [[Expected]] value (if any), the invariant is said to hold.

Non-object values are treated literally, and can be any valid JavaScript value including `undefined`.
Unless a _predicate_ exists, objects (including Arrays, etc.) will be compared to the _expected_ value 
using [Ramda's _equals_ algorithm](http://ramdajs.com/docs/#equals).
If you omit both an _expected_ value and a _predicate_, 
then the invariant will hold unless the actual value is empty,
[according to Ramda's _isEmpty_ algorithm](http://ramdajs.com/docs/#isEmpty).

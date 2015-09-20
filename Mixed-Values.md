#Mixed Values

A mixed/pseudo value can be one of the following:

#### - Actual Value

Anything other than a function or a promise. The value is resolved with immediately.

#### - Function

The function to be called in order acquire the actual value.
If the return result is a function or a promise, the resolution attempt will continue accordingly.
All function calls inherit `this` context and parameters as provided by the original caller.

#### - Promise

The object is to resolve with the data that represents the actual value.
If the return result is a function or a promise, the resolution attempt will continue accordingly.

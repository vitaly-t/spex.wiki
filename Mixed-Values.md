#Mixed Values

A mixed / pseudo value is to be resolved either into an actual value or an error, if the resolution fails.

#### - Actual Value

Anything other than a function or a promise. The value is resolved with immediately.

#### - Function

The function to be called in order to acquire the actual value.
If the return result is again a function or a promise, the resolution attempt will continue accordingly.

Nested functions on all levels receive the same `this` context and the list of parameters as provided by the original caller.

#### - Promise

The object is to resolve with the data that represents the actual value.
If the return result is again a function or a promise, the resolution attempt will continue accordingly.

A rejected promise terminates the resolution chain immediately, providing the reason to the original caller.

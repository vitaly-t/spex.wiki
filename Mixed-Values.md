#Mixed Values

A mixed / pseudo value is one of the three types listed further, and it is to be resolved into:
* the actual value, if successful;
* an error, if the resolution fails.

#### - Actual Value

Anything other than a function or a promise. The value is resolved with immediately.

#### - Function

The function to be called in order to acquire the actual value.
If the return result is again a function or a promise, the resolution attempt will continue accordingly.

If the function throws an error, the resolution chain terminates immediately, with the error reported to the original caller.

Nested functions on all levels receive the same `this` context and the list of parameters as provided by the original caller.

#### - Promise

The object is to resolve with the data that represents the actual value.
If the resolved data is again a function or a promise, the resolution attempt will continue accordingly.

A rejected promise terminates the resolution chain immediately, reporting the reason to the original caller.

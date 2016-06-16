Just some random notes to revisit, to avoid polluting the code with them.

---

Following this: http://stackoverflow.com/questions/37865168/combine-array-with-error-in-a-single-type

Consider adding a custom error type for every method:

* `BatchError` (have the array as `data`)
* `SequenceError`
* `PageError`
* `StreamError`

This would be a major break in compatibility though. But I could add very nice console formatting.


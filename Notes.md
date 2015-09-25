Just some random notes to revisit, to avoid polluting the code with them.

## Sequence Termination

It is possible that returning `undefined` isn't the best way to end a sequence, because the standard promise approach allows return of any value. Non-promise values are all to be resolved with.

## Promise Adapters
Idea for a promise adapter support for non-standard promises, like AngularJS $q:

```javascript
main.PromiseAdapter = function (create, resolve, reject) {
    this.create = create;
    this.resolve = resolve;
    this.reject = reject;
};
// Example of Angular JS $q adapter;
var adapter = new PromiseAdapter(function (cb) {
    return $q(cb);
}, function (data) {
    return $q.when(data);
}, function (reason) {
    return $q.reject(reason);
});
```

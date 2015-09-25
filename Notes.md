Just some random notes to revisit, to avoid polluting the code with them.

## Sequence Termination

Remove use of `undefined` as the signal for terminating sequences. Use reject/error only!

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

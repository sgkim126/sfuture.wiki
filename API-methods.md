## onComplete
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| Function | This callback is executed when the future completed(both on succeeded and fialed) | required |

### Result
Return itself.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
import assert = require('assert');

let successfulFuture = Future.successful(100);
let failedFuture = Future.failed<number>(new Error('error message'));

successfulFuture.onComplete((err: Error, result: number) => {
  assert.ifError(err);
  assert.equal(result, 100);
}).onComplete((err: Error, result: number) => {
  assert.ifError(err);
  assert.equal(result, 100);
});

failedFuture.onComplete((err: Error, result: number) => {
  assert(err);
  assert.equal(err.message, 'error message');
  assert.equal(result, undefined);
}).onComplete((err: Error, result: number) => {
  assert(err);
  assert.equal(err.message, 'error message');
  assert.equal(result, undefined);
});
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var assert = require('assert');

var successfulFuture = Future.successful(100);
var failedFuture = Future.failed(new Error('error message'));

successfulFuture.onComplete(function (err, result) => {
  assert.ifError(err);
  assert.equal(result, 100);
}).onComplete(function (err, result) => {
  assert.ifError(err);
  assert.equal(result, 100);
});

failedFuture.onComplete(function (err, result) => {
  assert(err);
  assert.equal(err.message, 'error message');
  assert.equal(result, undefined);
}).onComplete(function (err, result) => {
  assert(err);
  assert.equal(err.message, 'error message');
  assert.equal(result, undefined);
});
```

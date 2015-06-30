## onComplete
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| [[Function|API-callback#futurecallback]] | This callback is executed when the future completed(both on succeeded and fialed) | required |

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

## onSuccess
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| [[Function|API-callback#futuresuccesscallback]] | This callback is executed when the future succeeded | required |

### Result
Return itself.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
import assert = require('assert');

let successfulFuture = Future.successful(100);
let failedFuture = Future.failed<number>(new Error('error message'));

successfulFuture.onSuccess((result: number) => {
  assert.equal(result, 100);
}).onSuccess((result: number) => {
  assert.equal(result, 100);
});

failedFuture.onSuccess((result: number) => {
  assert(false, 'cannot reach here');
}).onSuccess((result: number) => {
  assert(false, 'cannot reach here');
});
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var assert = require('assert');

var successfulFuture = Future.successful(100);
var failedFuture = Future.failed(new Error('error message'));

successfulFuture.onSuccess(function (result) {
  assert.equal(result, 100);
}).onSuccess(function (result) {
  assert.equal(result, 100);
});

failedFuture.onSuccess(function (result) {
  assert(false, 'cannot reach here');
}).onSuccess(function (result) {
  assert(false, 'cannot reach here');
});
```

## onFailure
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| [[Function|API-callback#futurefailurecallback]] | This callback is executed when the future failed | required |

### Result
Return itself.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
import assert = require('assert');

let successfulFuture = Future.successful(100);
let failedFuture = Future.failed<number>(new Error('error message'));

successfulFuture.onFailure((err: Error) => {
  assert(false, 'cannot reach here');
}).onFailure((err: Error) => {
  assert(false, 'cannot reach here');
});

failedFuture.onFailure((err: Error) => {
  assert(err);
  assert.equal(err.message, 'error message');
}).onFailure((err: Error) => {
  assert(err);
  assert.equal(err.message, 'error message');
});
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var assert = require('assert');

var successfulFuture = Future.successful(100);
var failedFuture = Future.failed(new Error('error message'));

successfulFuture.onFailure(function (err) {
  assert(false, 'cannot reach here');
}).onFailure(function (err) {
  assert(false, 'cannot reach here');
});

failedFuture.onFailure(function (err) {
  assert(err);
  assert.equal(err.message, 'error message');
}).onFailure(fuction (err) {
  assert(err);
  assert.equal(err.message, 'error message');
});
```


## map
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| [[Function|API-callback#futuremapcallback]] | This callback executed when the future suceeded. | required |

### Result
Return new Future with the return value. It will be failed future when the callback throws error.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
import assert = require('assert');

let f = Future.successful(100);

f.map((result: number) => {
  assert.equal(result, 100);
  return 101;
}).map((result: number) => {
  assert.equal(result, 101);
  throw new Error('error in map');
}).map((result: number) => {
  assert(false, 'map is not executed on failed future');
}).onFailure((err: Error) => {
  assert(err);
  assert.equal(err.message, 'error in map');
});
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var assert = require('assert');

var f = Future.successful(100);

f.map(function (result) => {
  assert.equal(result, 100);
  return 101;
}).map(function (result) {
  assert.equal(result, 101);
  throw new Error('error in map');
}).map(function (result) {
  assert(false, 'map is not executed on failed future');
}).onFailure(function (err) {
  assert(err);
  assert.equal(err.message, 'error in map');
});
```


## foreach
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| [[Function|API-callback#futuresuccesscallback]] | This callback is executed when the future succeeded | required |

### Result
Return nothing

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
import assert = require('assert');

let successfulFuture = Future.successful(100);
let failedFuture = Future.failed<number>(new Error('error message'));

successfulFuture.foreach((result: number) => {
  assert.equal(result, 100);
});

failedFuture.foreach((result: number) => {
  assert(false, 'cannot reach here');
});
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var assert = require('assert');

var successfulFuture = Future.successful(100);
var failedFuture = Future.failed(new Error('error message'));

successfulFuture.foreach(function (result) {
  assert.equal(result, 100);
});

failedFuture.foreach(function (result) {
  assert(false, 'cannot reach here');
});
```


## transform
### Arguments
| type     | description                                         | optional |
|----------|-----------------------------------------------------|----------|
| Function | This callback is executed when the future succeeded | required |
| Function | This callback is executed when the future failed    | required |

### Result
New future by applying the given callback

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');

let f = Future.successful(100);
f.transform((n) => {
  return n * 2;
}, (err) => {
  return new Error(err.message + ' 2');
});
```

#### JavaScript
```JavaScript
var Future = require('sfuture');

var f = Future.successful(100);
f.transform(function (n) {
  return n * 2;
}, function (err) {
  return new Error(err.message + ' 2');
});
```


## flatMap
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| [[Function|API-callback#futureflatmapcallback]] | This callback is executed when the future succeeded | required |

### Result
Return new Future that calback returns.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
import assert = require('assert');

let f = Future.successful(100);

f.flatMap((result: number) => {
  assert.equal(result, 100);
  return Future.successful(101);
}).flatMap((result: number) => {
  assert.equal(result, 101);
  throw new Error('error in flatMap');
}).flatMap((result: number) => {
  assert(false, 'flatMap is not executed on failed future');
}).onFailure((err: Error) => {
  assert(err);
  assert.equal(err.message, 'error in flatMap');
});

f.flatMap((result: number) => {
  assert.equal(result, 100);
  return Future.failed('flatMap can return failed future);
}).flatMap((result: number) => {
  assert(false, 'flatMap is not executed on failed future');
}).onFailure((err: Error) => {
  assert(err);
  assert.equal(err.message, 'flatMap can return failed future');
});
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var assert = require('assert');

var f = Future.successful(100);

f.flatMap(function (result) => {
  assert.equal(result, 100);
  return Future.successful(101);
}).flatMap(function (result) => {
  assert.equal(result, 101);
  throw new Error('error in flatMap');
}).flatMap(function (result: number) => {
  assert(false, 'flatMap is not executed on failed future');
}).onFailure((err) => {
  assert(err);
  assert.equal(err.message, 'error in flatMap');
});

f.flatMap(function (result) => {
  assert.equal(result, 100);
  return Future.failed('flatMap can return failed future);
}).flatMap(function (result) => {
  assert(false, 'flatMap is not executed on failed future');
}).onFailure((err) => {
  assert(err);
  assert.equal(err.message, 'flatMap can return failed future');
});
```


## filter
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| [[Function|API-callback#futurefiltercallback]] | This callback is executed when the future succeeded | required |

### Result
Return successful future with current result if callback returns true.
Otherwise it returns failed future.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
import assert = require('assert');

let f = Future.successful(100);

f.filter((result: number) => {
  assert.equal(result, 100);
  return true;
}).filter((result: number) => {
  assert.equal(result, 100);
  return false ;
}).onSuccess((result: number) => {
  assert(false, 'filter returns failed future when callback returns false');
}).filter((result: number) => {
  assert(false, 'filter is not executed on failed future');
  return false;
}).onFailure((err: Error) => {
  assert(err);
});

f.filter((result: number) => {
  throw new Error('error in filter');
}).filter((result: number) => {
  assert(false, 'filter is not executed on failed future');
  return false;
}).onFailure((err: Error) => {
  assert(err);
  assert.equal(err.message, 'error in filter');
});
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var assert = require('assert');

var f = Future.successful(100);

f.filter(function (result) => {
  assert.equal(result, 100);
  return true;
}).filter(function (result) => {
  assert.equal(result, 100);
  return false ;
}).filter(function (result) => {
  assert(false, 'filter is not executed on failed future');
  return false;
}).onFailure(function (err) => {
  assert(err);
});

f.filter(function (result) => {
  throw new Error('error in filter');
}).onSuccess((result: number) => {
  assert(false, 'filter returns failed future when callback throws error');
}).filter(function (result) => {
  assert(false, 'filter is not executed on failed future');
  return false;
}).onFailure(function (err) => {
  assert(err);
  assert.equal(err.message, 'error in filter');
});
```


## withFilter
* same with [[filter method|API-methods#filter]].


## recover
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| [[Function|API-callback#futurerecovercallback]] | This callback is executed when the future failed | required |

### Result
If the current future is failed, executing callback and return new future with the result of callback.
If the current future is successful, execute nothing and return new future with the current result.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
import assert = require('assert');

let f = Future.failed<number>('failed future');

f.recover((result: number) => {
  assert(err);
  assert.equal(err.message, 'failed future');

  throw new Error('error in recover');
}).recover((result: number) => {
  assert(err);
  assert.equal(err.message, 'error in recover');

  return 100;
}).recover((result: number) => {
  assert(false, 'recover is not executed on failed future');
  return 101;
}).onSuccess((result: number) => {
  assert.equal(result, 100);
}).onFailure((err: Error) => {
  assert(false, 'recover returns successful future');
});
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var assert = require('assert');

let f = Future.failed('failed future');

f.recover(function (result) {
  assert(err);
  assert.equal(err.message, 'failed future');

  throw new Error('error in recover');
}).recover(function (result) {
  assert(err);
  assert.equal(err.message, 'error in recover');

  return 100;
}).recover(function (result) {
  assert(false, 'recover is not executed on failed future');
  return 101;
}).onSuccess((result) {
  assert.equal(result, 100);
}).onFailure((err: Error) {
  assert(false, 'recover returns successful future');
});
```


## recoverWith
* same as [[recover method|API-methods#recover]], but the callback should return Future.
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| [[Function|API-callback#futurerecovercallback]] | This callback is executed when the future failed | required |

### Result
If the current future is failed, executing callback and return new future with the result of callback.
If the current future is successful, do nothing and return new future with the current result.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
import assert = require('assert');

let f = Future.failed<number>('failed future');

f.recoverWith((result: number) => {
  assert(err);
  assert.equal(err.message, 'failed future');

  throw new Error('error in recover');
}).recoverWith((result: number) => {
  assert(err);
  assert.equal(err.message, 'error in recover');

  return Future.successful(100);
}).recoverWith((result: number) => {
  assert(false, 'recover is not executed on failed future');
  return Future.successful(100);
}).onSuccess((result: number) => {
  assert.equal(result, 100);
}).onFailure((err: Error) => {
  assert(false, 'recover returns successful future');
});
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var assert = require('assert');

let f = Future.failed('failed future');

f.recoverWith(function (result) {
  assert(err);
  assert.equal(err.message, 'failed future');

  throw new Error('error in recover');
}).recoverWith(function (result) {
  assert(err);
  assert.equal(err.message, 'error in recover');

  return Future.successful(100);
}).recoverWith(function (result) {
  assert(false, 'recover is not executed on failed future');
  return Future.successful(101);
}).onSuccess((result) {
  assert.equal(result, 100);
}).onFailure((err: Error) {
  assert(false, 'recover returns successful future');
});
```


## zip
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| Future |  | required |

### Results
The future that holds an array.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');

let f1 = Future.successful(1);
let f2 = Future.successful(2);

let f = f1.zip(f2); // Future.successful([ 1, 2 ])
```

#### JavaScript
```JavaScript
var Future = require('sfuture');

var f1 = Future.successful(1);
var f2 = Future.successful(2);

var f = f1.zip(f2); // Future.successful([ 1, 2 ])
```


## fallbackTo
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| Future |  | required |

### Results
A future that holds the same value with the current future, if the current future is successful.
A future that holds the same value with the argument, if the current future is failed.



### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');

let f1 = Future.successful(1);
let f2 = Future.successful(2);
let f3 = Future.failed(new Error('err'));

let f4 = f1.fallbackTo(f2); // Future.successful(1)
let f5 = f3.fallbackTo(f2); // Future.successful(2)
```

#### JavaScript
```JavaScript
var Future = require('sfuture');

var f1 = Future.successful(1);
var f2 = Future.successful(2);
var f3 = Future.failed(new Error('err'));

var f4 = f1.fallbackTo(f2); // Future.successful(1)
var f5 = f3.fallbackTo(f2); // Future.successful(2)
```


## andThen
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| [[Function|API-callback#futurecallback]] | This callback is executed when the future completed | required |

### Result
It returns new Future that has the same value with the current future.
It's mostly same as onComplete, but ensures the callback executing order.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
import assert = require('assert');

let f = Future.failed<number>('failed future');

f.recover((result: number) => {
  assert(err);
  assert.equal(err.message, 'failed future');

  throw new Error('error in recover');
}).recover((result: number) => {
  assert(err);
  assert.equal(err.message, 'error in recover');

  return 100;
}).recover((result: number) => {
  assert(false, 'recover is not executed on failed future');
  return 101;
}).onSuccess((result: number) => {
  assert.equal(result, 100);
}).onFailure((err: Error) => {
  assert(false, 'recover returns successful future');
});
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var assert = require('assert');

let f = Future.failed('failed future');

f.recover(function (result) {
  assert(err);
  assert.equal(err.message, 'failed future');

  throw new Error('error in recover');
}).recover(function (result) {
  assert(err);
  assert.equal(err.message, 'error in recover');

  return 100;
}).recover(function (result) {
  assert(false, 'recover is not executed on failed future');
  return 101;
}).onSuccess((result) {
  assert.equal(result, 100);
}).onFailure((err: Error) {
  assert(false, 'recover returns successful future');
});
```

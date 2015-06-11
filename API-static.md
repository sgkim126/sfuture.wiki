## successful
### Arguments
| type | description                        | optional |
|------|------------------------------------|----------|
| T    | Successful Future with given value | required |

### Result
Future

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
let f = Future.successful<number>(100);
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var f = Future.successful(100);
```

## failed
### Arguments
| type   | description                    | optional |
|--------|--------------------------------|----------|
| Error  | Failed Future with given error | required |

### Result
Future

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
let f = Future.failed<number>(new Error('some error'));
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var f = Future.failed(new Error('some error'));
```

## create
### Arguments
| type     | description                    | optional |
|----------|--------------------------------|----------|
| [[Function|API-callback#futurefunction]] | The result of this function will be value of the Future<br> If it throws error, the result will be failed future | required |

### Result
Future

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
let successfulFuture = Future.create((): number => {
  return 100;
});

let failedFuture = Future.create((): number => {
  throw new Error('failed')
});
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var successfulFuture = Future.create(function () {
  return 100;
});

var failedFuture = Future.create(function () {
  throw new Error('failed')
});
```

## sequence
### Arguments
| type             | description                    | optional |
|------------------|--------------------------------|----------|
| Array of Futures |                                | required |

### Result
Return the future that has an array if all the given future succeed.
If one of the future in the array failed, it returned the failed future. If
there are one more failed future, the in the front of the future in the array
will returned, instead of the first failed future.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
let f1 = Future.successful(1);
let f2 = Future.successful(2);
let f3 = Future.successful(3);
let f4 = Future.failed(new Error('f4'));

let fs1 = Future.sequence([ f1, f2, f3 ]); // [ 1, 2, 3 ]

let fs2 = Future.sequence([ f1, f2, f3, f4 ]); // Error('f4')
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var f1 = Future.successful(1);
var f2 = Future.successful(2);
var f3 = Future.successful(3);

var fs1 = Future.sequence([ f1, f2, f3 ]); // [ 1, 2, 3 ]

var fs2 = Future.sequence([ f1, f2, f3, f4 ]); // Error('f4')
```

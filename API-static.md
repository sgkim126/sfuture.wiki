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

## fromTry
### Arguments
| type  | description                     | optional |
|-------|---------------------------------|----------|
| Error | The reason of failed future     | optional |
| T     | The result of successful future | optional |

### Result
* Failed future if the first argument is specified
* Successful future if the first argument is undefined or null

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
let f1 = Future.fromTry<number>(null, 100);
let f2 = Future.fromTry<number>(new Error('failed because error is specified'));
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var f1 = Future.fromTry(null, 100);
var f2 = Future.fromTry(new Error('failed because error is specified'));
```

## apply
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
let successfulFuture = Future.apply((): number => {
  return 100;
});

let failedFuture = Future.apply((): number => {
  throw new Error('failed')
});
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
var successfulFuture = Future.apply(function () {
  return 100;
});

var failedFuture = Future.apply(function () {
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

## firstCompletedOf
### Arguments
| type             | description                    | optional |
|------------------|--------------------------------|----------|
| Array of Futures |                                | required |

### Result
Return the first completed future.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');

let f1 = Future.successful(1);
let f2 = Future.successful(2);
let f3 = Future.successful(3);

let fs1 = Future.firstCompletedOf([ f1, f2, f3 ]);
```
#### JavaScript
```JavaScript
var Future = require('sfuture');

var f1 = Future.successful(1);
var f2 = Future.successful(2);
var f3 = Future.successful(3);

var fs1 = Future.firstCompletedOf([ f1, f2, f3 ]);
```

## find
### Arguments
| type             | description                                                                  | optional |
|------------------|------------------------------------------------------------------------------|----------|
| Array of Futures |                                                                              | required |
| Function         | Take one argument that has the same type with future,<br> and return boolean | required |

### Result
Return the future that holds null if the array is empty.
Return the future that holds null if all futures returns false with the function.
Return the future that holds the value that function returns true.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');

let f1 = Future.successful(1);
let f2 = Future.successful(2);
let f3 = Future.successful(3);

let f4 = Future.find([ f1, f2, f3 ], (n) => {
  return n === 2;
}); // f2
let f5 = Future.find([ f1, f2, f3 ], (n) => {
  return n === 4;
}); // null
```
#### JavaScript
```JavaScript
var Future = require('sfuture');

var f1 = Future.successful(1);
var f2 = Future.successful(2);
var f3 = Future.successful(3);

var f4 = Future.find([ f1, f2, f3 ], function (n) {
  return n === 2;
}); // f2
var f5 = Future.find([ f1, f2, f3 ], function (n) {
  return n === 4;
}); // null
```

## fold
### Arguments
| type             | description | optional |
|------------------|-------------|----------|
| Array of Futures |             | required |
| T                | base value  | required |
| Function         |             | required |

### Result
Future that holds the folded value.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');

let f1 = Future.successful(1);
let f2 = Future.successful(2);
let f3 = Future.successful(3);

let f4 = Future.fold([ f1, f2, f3 ], 0, (a, b) => {
  return a + b;
}); // 6
```
#### JavaScript
```JavaScript
var Future = require('sfuture');

var f1 = Future.successful(1);
var f2 = Future.successful(2);
var f3 = Future.successful(3);

let f4 = Future.fold([ f1, f2, f3 ], 0, function (a, b) {
  return a + b;
}); // 6
```

## reduce
### Arguments
| type             | description | optional |
|------------------|-------------|----------|
| Array of Futures |             | required |
| Function         |             | required |

### Result
Future that holds the reduced value.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');

let f1 = Future.successful(1);
let f2 = Future.successful(2);
let f3 = Future.successful(3);

let f4 = Future.reduce([ f1, f2, f3 ], (a, b) => {
  return a + b;
}); // 6
```
#### JavaScript
```JavaScript
var Future = require('sfuture');

var f1 = Future.successful(1);
var f2 = Future.successful(2);
var f3 = Future.successful(3);

let f4 = Future.reduce([ f1, f2, f3 ], function (a, b) {
  return a + b;
}); // 6
```

## traverse
### Arguments
| type             | description | optional |
|------------------|-------------|----------|
| Array of Futures |             | required |
| Function         |             | required |

### Result
Future that holds array of return value.

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');

let f1 = Future.successful(1);
let f2 = Future.successful(2);
let f3 = Future.successful(3);

let f4 = Future.traverse([ f1, f2, f3 ], (a) => {
  return Future.successful(a * 2);
}); // Future.successful([ 2, 4, 6 ])
```
#### JavaScript
```JavaScript
var Future = require('sfuture');

var f1 = Future.successful(1);
var f2 = Future.successful(2);
var f3 = Future.successful(3);

let f4 = Future.traverse([ f1, f2, f3 ], function (a) {
  return Future.successful(a * 2);
}); // Future.successful([ 2, 4, 6 ])
```

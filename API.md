# constructor
## With mpromise
### Arguments
| type     | description                        | optional |
|----------|------------------------------------|----------|
| mpromise | Promise that the future depends on | required |

### Result
Future

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
/* p: Promise<number, Error> */
let f = new Future<number>(p);
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
/* p: Promise */
var f = new Future(p);
```

# Static methods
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
| Function | The result of this function will be value of the Future<br> If it throws error, the result will be failed future | required |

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
### Arguments
| type        | description                        | optional |
|-------------|------------------------------------|----------|
| es6 promise | Promise that the future depends on | required |

### Result
Future

### Example
#### TypeScript
```TypeScript
import Future = require('sfuture');
/* p: Promise<number> */
let f = new Future<number>(p);
```
#### JavaScript
```JavaScript
var Future = require('sfuture');
/* p: Promise */
var f = new Future(p);
```


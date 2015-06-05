# Create
## constructor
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
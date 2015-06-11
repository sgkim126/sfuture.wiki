## FutureFunction
```TypeScript
interface FutureFunction<F, R> {
  (): F;
}
```
### Arguments
* None

### Result
* Successful result


## FutureCallback
```TypeScript
interface FutureCallback<F, R> {
  (err?: R, result?: F): void;
}
```
### Arguments
* Failed reason
* Successful result

### Result
* Void


## FutureSuccessCallback
```TypeScript
interface FutureSuccessCallback<F, R> {
  (result: F): void;
}
```
### Arguments
* Successful result

### Result
* Void


## FutureFailureCallback
```TypeScript
interface FutureFailureCallback<R> {
  (err: R): void;
}
```
### Arguments
* Failed reason

### Result
* Void


## FutureMapCallback
```TypeScript
interface FutureMapCallback<T, U> {
  (result: T): U;
}
```
### Arguments
* Successful result

### Result
* Another successful result


## FutureFlatMapCallback
```TypeScript
interface FutureFlatMapCallback<T, U, R> {
  (result: T): Future<U, R>;
}
```
### Arguments
* Successful result

### Result
* Future


## FutureFilterCallback
```TypeScript
interface FutureFilterCallback<T> {
  (result: T): boolean;
}
```
### Arguments
* Successful result

### Result
* Boolean


## FutureRecoverCallback
```TypeScript
interface FutureRecoverCallback<T> {
  (result: T): boolean;
}
```
### Arguments
* Successful result

### Result
* Boolean

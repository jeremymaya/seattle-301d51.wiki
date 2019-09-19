https://javascript.info/promise-api

# Promise API
There are 5 static methods of Promise class:
1. ```Promise.all(promises)``` – waits for all promises to resolve and returns an array of their results. If any of the given promises rejects, then it becomes the error of Promise.all, and all other results are ignored.
2. ```Promise.allSettled(promises)``` – waits for all promises to settle and returns their results as array of objects with:
    * ```state: "fulfilled"``` or ```"rejected"```
    * ```value (if fulfilled)``` or ```reason``` (if rejected).
3. ```Promise.race(promises)``` – waits for the first promise to settle, and its result/error becomes the outcome.
4. ```Promise.resolve(value)``` – makes a resolved promise with the given value.
5. ```Promise.reject(error)``` – makes a rejected promise with the given error.

Of these five, Promise.all is probably the most common in practice.

## Promise.all
### Syntax
```javascript
let promise = Promise.all([...promises...]);
```

### Properties
* ```Promise.all``` takes an array of promises (technically can be any iterable, but usually an array) and returns a new promise. The new promise resolves when all listed promises are settled and the array of their results becomes its result.
* Regardless of which promise resolves first, the order of resulting array members is the same as source promises.
* A common trick is to map an array of job data into an array of promises, and then wrap that into Promise.all.
* If any of the promises is rejected, the promise returned by Promise.all immediately rejects with that error.
* In case of an error, other promises are ignored
* If one promise rejects, Promise.all immediately rejects, completely forgetting about the other ones in the list. Their results are ignored.
* ```Promise.all``` does nothing to cancel them, as there’s no concept of “cancellation” in promises. 
* ```Promise.all(iterable)``` allows non-promise “regular” values in iterable

## Promise.allSettled
```Promise.allSettled``` waits for all promises to settle. The resulting array has:
* ```{status:"fulfilled", value:result}``` for successful responses,
* ```{status:"rejected", reason:error}``` for errors.

### Example
```javascript
 let urls = [
  'https://api.github.com/users/iliakan',
  'https://api.github.com/users/remy',
  'https://no-such-url'
];

Promise.allSettled(urls.map(url => fetch(url)))
  .then(results => { // (*)
    results.forEach((result, num) => {
      if (result.status == "fulfilled") {
        alert(`${urls[num]}: ${result.value.status}`);
      }
      if (result.status == "rejected") {
        alert(`${urls[num]}: ${result.reason}`);
      }
    });
  });
```
The results in the line (*) above will be:
```javascript
[
  {status: 'fulfilled', value: ...response...},
  {status: 'fulfilled', value: ...response...},
  {status: 'rejected', reason: ...error object...}
]
```
For each promise we get its status and ```value/error```.

## Promise.race
Similar to ```Promise.all```, but waits only for the first settled promise, and gets its result (or error).

### Syntax
```javascript
let promise = Promise.race(iterable);
```
For instance, here the result will be 1:
```javascript
 Promise.race([
  new Promise((resolve, reject) => setTimeout(() => resolve(1), 1000)),
  new Promise((resolve, reject) => setTimeout(() => reject(new Error("Whoops!")), 2000)),
  new Promise((resolve, reject) => setTimeout(() => resolve(3), 3000))
]).then(alert); // 1
```

The first promise here was fastest, so it became the result. After the first settled promise “wins the race”, all further results/errors are ignored.

### Promise.resolve/reject
Methods ```Promise.resolve``` and ```Promise.reject``` are rarely needed in modern code, because of the async/await syntax.

```Promise.resolve(value)``` creates a resolved promise with the result value.

Same as:
```javascript
let promise = new Promise(resolve => resolve(value));
```

The method is used for compatibility, when a function is expected to return a promise.

### Promise.reject
* ```Promise.reject(error)``` creates a rejected promise with error.

Same as:
```javascript
let promise = new Promise((resolve, reject) => reject(error));
```

In practice, this method is almost never used.
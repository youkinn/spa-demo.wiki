## 接下来动手实现一个Promise

首先回想下promise的一些信息。

### 状态
1. 有三种状态：pending（进行中）、fulfilled（已成功）和rejected（已失败）
2. 状态改变，只存在2种情况：pending -> fulfilled 、pending -> rejected，而且一旦状态改变，就不会再变。
3. 如果改变已经发生了，你再对Promise对象添加回调函数，也会立即得到这个结果。

```
// promise的3种状态
var PENDING = 'PENDING';
var FULFILLED = 'FULFILLED';
var REJECTED = 'REJECTED';
```

### 常用api
- resolve(value) 将promise对象的状态从pending变成fulfilled
- reject(value) 将promise对象的状态从pending变成rejected
- then(onFulfilled: Function, onRejected: Function)

### 基本框架

```
var PENDING = 'PENDING';
var FULFILLED = 'FULFILLED';
var REJECTED = 'REJECTED';

var P = function (fn) {
    this.status = PENDING;
    fn(this.resolve.bind(this), this.reject.bind(this));
}
P.prototype = {
    resolve: functiion (value) {},
    resolve: functiion (value) {},
    then: functiion (onFulfilled, onRejected) {},
}
```
### resolve
- 

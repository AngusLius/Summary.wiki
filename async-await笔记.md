
### 1、async函数
async 函数返回的是一个 Promise 对象。。async 函数会返回一个 Promise 对象，如果在函数中 return 一个直接量，async 会把这个直接量通过 Promise.resolve() 封装成 Promise 对象。
### 2、await
await 是个运算符，用于组成表达式，await 表达式的运算结果取决于它等的东西。
如果它等到的不是一个 Promise 对象，那 await 表达式的运算结果就是它等到的东西。
如果它等到的是一个 Promise 对象，await 就忙起来了，它会阻塞后面的代码，等着 Promise 对象 resolve，然后得到 resolve 的值，作为 await 表达式的运算结果。
看到上面的阻塞一词，心慌了吧……放心，这就是 await 必须用在 async 函数中的原因。async 函数调用不会造成阻塞，**它内部所有的阻塞都被封装在一个 Promise 对象中异步执行**。
### 3、async,await做了什么
 async 会将其后的函数的返回值封装成一个 Promise 对象，而 await 会等待这个 Promise 完成，**并将其 resolve 的结果返回出来**。

参考：https://segmentfault.com/a/1190000007535316
# 模块：CommonJS 规范

在 HTML 中使用 script 标签来加载 js 文件并执行，但是在 Node.js 中使用什么来加载 js 文件呢？
<img width="812" height="354" alt="image" src="https://github.com/user-attachments/assets/2d930ee3-1266-4dba-8807-7dcd12cef2c2" />

因此 Node.js 采用了 CommonJS 规范并进行推广，CommonJS 规范很经典，后面也影响到了浏览器中 javascript 的编写方式，比如前端构建工具 webpack 也兼容 CommonJS 规范，可以让你用 CommonJS 规范写前端代码

<img width="766" height="272" alt="image" src="https://github.com/user-attachments/assets/cc349b3b-07fc-45b1-a74e-4b4aa6c8f526" />


CommonJS 关键变量：
* require ：用于加载其他模块，当一个模块被引用时初始状态是一个空对象；
* exports ：模块中导出变量、函数给其他模块用的关键字；
    * 注意：exports 导出的对象是引用对象，也就是在其他模块引用并修改其对象值时，exports 导出的对象也会变；
    * 如果想 exports 导出的不是对象，可以用 module.exports = function() {} 来导出一个函数，它会覆盖默认的对象；


# 模块：npm

<img width="586" height="346" alt="image" src="https://github.com/user-attachments/assets/277fe314-2bc1-49e0-8778-45bc401498d8" />

使用 npm init 来把项目初始化为一个 npm 包，这样才能使用 npm install 来安装别人的包

npmjs 相关网址：
* https://www.npmjs.com/
* https://docs.npmjs.com/


npm 上的著名大神：
* TJ ：所做最著名的模块时 express 模块，express 上 nodejs 上做服务最经典的模块，它使用一个中间件的模式来实现一个 http 服务器
<img width="554" height="422" alt="image" src="https://github.com/user-attachments/assets/09af6846-9b25-4093-ba44-4bd40e8daf13" />

# 模块：Node.js 内置模块

Node.js 内置模块做的事情基本上是 Node.js 应用层面到操作系统层面的一个通讯，包括 Node.js 调用 OS 的能力或者 OS 通知 Node.js 的能力，有了内置模块之后 Node.js 就有了强大的交互能力

<img width="832" height="428" alt="image" src="https://github.com/user-attachments/assets/2a065231-baad-4241-97d5-ad5772508845" />

<img width="708" height="370" alt="image" src="https://github.com/user-attachments/assets/254c45c5-3baa-40fa-9721-6faeb23ddbe9" />

<img width="726" height="350" alt="image" src="https://github.com/user-attachments/assets/0e30c49c-80a1-4d1c-a8d1-2829b542a9e3" />


EventEmitter 适合用在不知道被通知者是否存在，且不需要等待回复等场景，反之只适合调用的场景。


# 异步：非阻塞 I/O

**传统 I/O**：（如读文件、网络请求）是“阻塞”的，意思是当代码执行到一个 I/O 操作时，整个进程会停下来等待数据返回，什么事情都做不了。

**非阻塞 I/O**：当发起一个 I/O 操作后，代码**不会等待**它完成，而是立即返回，继续执行后面的代码。

**非阻塞 I/O 怎么实现的（核心是 libuv）：**  
Node.js 本身（V8 引擎）只负责执行 JavaScript，并没有能力直接做非阻塞 I/O。这个能力是由底层的 **libuv** 库提供的。
- 对于文件 I/O、DNS 等：由于操作系统原生提供的文件操作是阻塞的，libuv 会维护一个**线程池**（默认 4 个线程）。当发起文件读取时，这个任务会被扔给线程池里的一个线程去阻塞地执行。主线程则不受影响，继续执行后续 JS 代码。线程完成后，会通知主线程。
- 对于网络 I/O、socket 等：操作系统本身提供了非阻塞模式（如 Linux 的 `epoll`，macOS 的 `kqueue`）。libuv 会直接利用这些系统调用，让操作变成真正的非阻塞，无需线程池。

**关键结果：**  发起 I/O 调用的 JS 代码几乎瞬间就返回了，不会卡住。你拿不到结果，但可以提供一个回调函数，等结果准备好了再处理。

例子：
```js
const fs = require('fs');

console.log('1. 开始');
fs.readFile('bigfile.txt', () => {
    console.log('3. 文件读取完成，回调执行');
});
console.log('2. 发起读取后，继续执行');
```

关于 Node.js 的异步就是非阻塞 I/O 、事件循环，也正是这两点，Node.js 才能实现高性能、高并发，才敢把 Node.js 应用到生产环境。

Node.js 的所有 I/O 操作都是非阻塞的。

Node.js 的异步机制及使用方法：

<img width="828" height="414" alt="image" src="https://github.com/user-attachments/assets/64659f33-b812-4fc1-bc97-806eff25b30a" />

libuv 就是 Node.js 实现异步非阻塞 I/O 的核心模块。

要理解上面这幅图，需要先从非阻塞 I/O 说起：I/O 就是系统对外信息的一个交换。

<img width="784" height="406" alt="image" src="https://github.com/user-attachments/assets/2cd528bc-18ce-451e-977b-3e21d58ec515" />

非阻塞 I/O 能节约时间就是它能把一些非必要的等待拿出做其他事情

<img width="756" height="146" alt="image" src="https://github.com/user-attachments/assets/413c4a5b-f875-4016-a8b2-7da2130e7fe4" />

同步 I/O 的例子：在 glob.sync 执行的过程中，代码执行的 12.177ms 期间 Node.js 是做不了其他事情的。

<img width="894" height="562" alt="image" src="https://github.com/user-attachments/assets/97e42ce9-e7c0-4252-8d01-24baec671575" />

异步 I/O 的例子：可以看到，下面 glob 调整为异步执行方式之后，glob 执行耗时只有 2.684ms ，在执行 glob 回调函数之前，还执行了 console.log(1+1) ，也就是在 glob 执行的过程中也进行了其他的操作。

<img width="804" height="502" alt="image" src="https://github.com/user-attachments/assets/accf3bcf-e2e1-4c1d-ba68-b86615061e6e" />

按照线程来划分：

Node.js 会把大量计算的能力分到其他的 C++ 线程去计算，计算完成之后再回调到 Node.js 线程，Node.js 线程再把结果返回给应用程序。

<img width="872" height="452" alt="image" src="https://github.com/user-attachments/assets/8f24bcf3-c67e-4ae6-90bb-6dd07604aad1" />

# 异步：异步编程之 callback

非阻塞 I/O 的程序运行结果是需要通过**回调函数**来获取的，这种通过回调函数编程的方式就是异步编程。

<img width="782" height="302" alt="image" src="https://github.com/user-attachments/assets/09b16b85-52f1-476d-87da-9013c66b64a5" />

每个事件循环都是一个全新的调用栈，setTimeout 函数是在另外一个事件循环中回调的，是一个全新的函数调用栈，所以下面 setTimeout 函数中的 throw new Error 会抛到 Node.js 全局。

<img width="854" height="516" alt="image" src="https://github.com/user-attachments/assets/735d8b66-4fc4-47f4-9b56-42bc663695fe" />

在一个异步任务中 throw error ，是不能被外面的 try catch 所捕获到的，所以异步任务的 error 也需要通过 callback 传递出去的：

<img width="880" height="506" alt="image" src="https://github.com/user-attachments/assets/341e1e08-74ea-46dd-af6a-c14e2f657542" />

因此 Node.js 官方提出了一种写回调函数的规范：**所有 error 都放在 callback 的第一个参数，后面的参数才是结果。**

写 callback 的严重问题：

<img width="718" height="272" alt="image" src="https://github.com/user-attachments/assets/2bb860a4-a531-4326-99a6-af46cee086bc" />

异步流程控制的问题一：即回调地狱，如下截图中，异步的回调函数已经嵌套得很深了。

<img width="878" height="472" alt="image" src="https://github.com/user-attachments/assets/cbaddbf0-fbb1-4abc-a4c3-2b62603e8dd0" />


异步流程控制的问题二：即异步并发，如下截图中，我需要在两个异步的回调函数都执行后再执行其他代码。

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/683c0480-d8e2-475d-a0b2-442ed9f5a577" />

社区针对异步流程控制问题的解决方案：npm 中的 async.js 包：

<img width="892" height="476" alt="image" src="https://github.com/user-attachments/assets/4df422e8-f569-4499-aed2-e6f922801a2a" />

社区还流行过针对异步流程控制问题的解决方案：thunk ，它不是一个库也不是一个框架，他是一个编程范式。

# 异步：事件循环

贯穿整个 Node.js 异步系统的架构图：

<img width="1016" height="538" alt="image" src="https://github.com/user-attachments/assets/98b27b07-cd64-417a-863b-c396b38a726c" />

事件循环是让 Node.js 能够实现非阻塞 I/O 的关键部分，是非阻塞 I/O 的基础。

事件循环是一个**无限循环**，它不断地检查“事件队列”或“任务队列”里有没有待处理的事情（比如：定时器到点了、I/O 操作完成了、新连接来了）。如果队列里有，它就取出对应的事件和回调函数，交给 V8 引擎去执行。

**怎么实现的（也是 libuv 的核心）：**  
这是 libuv 的心脏。它的伪代码逻辑可以简化为下面这样，
这个循环在 Node.js 启动后就在后台不停地运转，被称作“**主线程**”，但它从不被 I/O 阻塞。
```js
// 超级简化版事件循环思想
while (true) {
    // 1. 执行到期的定时器回调 (setTimeout, setInterval)
    processTimers();

    // 2. 执行 I/O 回调（上一个循环中完成的 I/O 操作的回调）
    processPendingCallbacks();

    // 3. 执行 idle, prepare （内部使用，可忽略）
    
    // 4. 轮询 I/O（关键！在这里可能阻塞等待新的 I/O 事件）
    // 如果有已经完成的 I/O，拿到其回调；如果没有，就等一会（poll）
    processPoll();
    
    // 5. 执行 setImmediate 回调
    processCheck();
    
    // 6. 关闭事件的回调 (如 socket.on('close'))
    processCloseCallbacks();
}
```

非阻塞 I/O 和 Event Loop 都属于 LibUV 这个 C++ 库所提供的能力，也就是理解了非阻塞 I/O 和 Event Loop ，就差不多理解了 LibUV ，也就差不多能理解完整个 Node.js 的异步是怎么运行的。

实现一个简单的 Event Loop ：下面的 loop 函数中会间隔 50ms 检查 queue 中是否有回调函数需要执行，Node.js 中的 Event Loo 实际应该没有 50ms 这么长。

<img width="952" height="472" alt="image" src="https://github.com/user-attachments/assets/356b6742-6f2b-4fe7-a9da-7f015024b448" />

<img width="990" height="362" alt="image" src="https://github.com/user-attachments/assets/eff87c6a-f689-44b4-9f76-e07cedd77812" />

通过上面例子更好理解“每一个循环都是一个全新的调用栈”：如 setTimeout 的回调函数是在 LibUV 的 Event Loop 中调用的，开始执行 回调函数 时，会创建一个新的 Node.js 调用栈。


# 事件循环和非阻塞 I/O 的关系
它们是一对紧密协作的伙伴，共同实现了 Node.js 高并发、高性能的特性。关系可以用一句话概括：
> **非阻塞 I/O 提供了异步操作的能力，而事件循环则负责管理这些异步操作的完成和回调的执行。**

具体工作流程如下：
1.  **你发起一个非阻塞 I/O 请求**（比如 `fs.readFile('a.txt', callback)`）。
2.  **Node.js/libuv 将请求交给底层**（线程池或操作系统异步接口），并立即返回，JS 主线程继续执行后面的代码。
3.  **I/O 操作在后台进行**（可能在线程池里，也可能在操作系统内核中），完全不干扰主线程。
4.  **当 I/O 操作完成后**，libuv 会收到通知，并将这个“完成事件”以及你的回调函数放入事件循环的某个合适队列中。
5.  **事件循环在恰当的时机**（比如下一次循环的 Poll 阶段结束），从这个队列中取出事件，并执行对应的回调函数。
6.  **回调函数被调用**，处理 I/O 的结果。

一个形象的时间线例子：
```js
const fs = require('fs');

console.log('1. 开始');
fs.readFile('bigfile.txt', () => {
    console.log('3. 文件读取完成，回调执行');
});
console.log('2. 发起读取后，继续执行');
```
-   `1. 开始` 打印。
-   发起 `fs.readFile`。这是一个非阻塞 I/O。Node.js 将读文件任务交给 libuv 的线程池。
-   **主线程不等待**，立刻执行下一行，打印 `2. 发起读取后，继续执行`。
-   所有同步代码执行完毕，主线程空闲。此时，事件循环开始运作。
-   事件循环的 Poll 阶段发现当前没有其他任务，但有一个文件 I/O 操作正在进行中（线程池在工作）。
-   线程池花费一段时间读取 `bigfile.txt`。完成后，它通知主线程。
-   事件循环将对应的回调函数放入队列，并在下一个合适的时机（当前循环的后续阶段或下一轮循环）执行它。
-   打印 `3. 文件读取完成，回调执行`。

总结表

| 概念          | 是什么                       | 如何实现（核心）                         | 核心价值                              |
| ----------- | ------------------------- | -------------------------------- | --------------------------------- |
| **非阻塞 I/O** | 发起 I/O 请求后不等待，立即返回。       | libuv（线程池 + 操作系统异步接口）。           | 让单线程的 JS 也能处理海量并发 I/O，主线程永不阻塞。    |
| **事件循环**    | 一个无限循环，不断检查并执行完成的事件和回调。   | libuv 的核心引擎（`uv_run` 函数）。        | 调度所有异步任务，在正确的时机执行回调代码。            |
| **二者关系**    | 非阻塞 I/O 是“源”，事件循环是“驱动引擎”。 | 非阻塞 I/O 完成后产生“事件”，事件循环消费和处理这些事件。 | 共同构成 Node.js 的异步 I/O 框架，实现高性能高并发。 |

**一个常见的误解澄清：**  JavaScript 代码本身是在**单线程**中执行的（事件循环所驱动的线程）。但非阻塞 I/O 的实现，尤其是文件 I/O，依赖了底层的**多线程（libuv 线程池）** 。网络 I/O 则利用了操作系统内核级别的非阻塞机制。所以，“Node.js 是单线程”并不完全准确，更准确的说是“**JS 的执行环境是单线程的**”，但 I/O 任务是多线程或系统异步处理的。


# 异步：异步编程之 Promise

<img width="716" height="360" alt="image" src="https://github.com/user-attachments/assets/a2fb3972-9bd9-475f-aeca-00a1874c89de" />

<img width="862" height="544" alt="image" src="https://github.com/user-attachments/assets/d68ef177-9add-4e5f-8bff-d7c05bade166" />

<img width="872" height="426" alt="image" src="https://github.com/user-attachments/assets/6a421205-3546-4079-9dfc-da910ba671f3" />

.then 会返回一个全新的 Promise ，这个 Promise 的状态由 .then 的回调函数执行结果（return 值或者 throw error）决定，.catch 也如此。

<img width="894" height="476" alt="image" src="https://github.com/user-attachments/assets/75f2da2c-a0b3-4d25-9ae9-b705fbb90ef6" />



如果在 .then 或 .catch 中 return 一个新的 Promise ，那么 promise2 的状态就和新的 Promise 状态一致，这个机制就让我们可以在 Promise 的链式调用里面串行的执行多个异步任务。

<img width="858" height="504" alt="image" src="https://github.com/user-attachments/assets/17ab3237-1bae-47ab-9b02-9b3975b81029" />


Promise 的链式调用解决了 callback 回调地狱的问题：

<img width="854" height="492" alt="image" src="https://github.com/user-attachments/assets/1714df5f-99e2-4d04-b295-582dee36b9d3" />

<img width="840" height="486" alt="image" src="https://github.com/user-attachments/assets/df871047-3e71-4845-94cf-e3025a28d3fc" />

Promise.all 解决了 callback 难处理异步并发的问题：Promise.all 后面的 catch 接收的是第一个失败的 Promise 。

<img width="830" height="416" alt="image" src="https://github.com/user-attachments/assets/96ac983c-583a-43f0-a038-50d4b74f37a9" />

# 异步：异步编程之 async/await
异步编程的终极解决方案：async / await

通过下面例子，可以看出，async function 实际上就是一个返回 Promise 的普通函数。

<img width="880" height="848" alt="image" src="https://github.com/user-attachments/assets/5363588a-126e-4dcc-b702-4dfff9b2c318" />

<img width="820" height="742" alt="image" src="https://github.com/user-attachments/assets/c14d8188-0aa6-4f18-bdb5-ab88cb6623b9" />

<img width="884" height="446" alt="image" src="https://github.com/user-attachments/assets/0e2fd17e-354d-4406-a059-a0aa746e1837" />


await 的作用：
* 等待后面 Promise resolve 之后，把 resolve 的值传递给前面的 content ，然后才执行 await 后面的代码
* 错误处理：await 会把后面 Promise 的 reject 错误信息抛到 try catch 中
    * 之前有说到 try catch 是依赖调用栈的，也就是 try catch 只能捕获到调用栈以上的函数抛出的错误，但是由于异步任务是创建一个新的事件循环来执行代码，在新的事件循环中抛出的错误 try catch 是捕获不到的，但是在使用 await 之后，这个界线就被打破了（打破了世界最遥远的距离就是你在我面我却不知道你在哪里）

<img width="862" height="464" alt="image" src="https://github.com/user-attachments/assets/13a6e8c2-18f0-4bc7-a63b-1ad36c73e25d" />

<img width="892" height="512" alt="image" src="https://github.com/user-attachments/assets/27dd5c09-d0ff-45f6-90bb-47d2cdaa96d4" />

<img width="816" height="466" alt="image" src="https://github.com/user-attachments/assets/aa3780c3-e0ea-46aa-a7b3-777952209d4c" />

<img width="874" height="544" alt="image" src="https://github.com/user-attachments/assets/9c2407d7-5489-4c75-81d3-ec363ad4e631" />

# HTTP: 什么是 HTTP 服务器

<img width="600" height="318" alt="image" src="https://github.com/user-attachments/assets/54d0c4f8-6c39-4113-a320-5f6e7f5549c4" />


HTTP 服务流程是：把一个网页打包成一个网络数据包进行传输，以及在目的地把这个网络数据包拆成了一个网页。（粗略表达）

<img width="684" height="354" alt="image" src="https://github.com/user-attachments/assets/7e547101-b20a-4baa-b1b6-e5de40fb5bac" />
<br />

<img width="608" height="310" alt="image" src="https://github.com/user-attachments/assets/cf1252c0-d5f8-4fe8-b26f-dde5087d3103" />
<br />

<img width="666" height="304" alt="image" src="https://github.com/user-attachments/assets/fe9932dd-695c-4b7f-a6ef-eeb2f343c1f7" />
<br />

<img width="632" height="286" alt="image" src="https://github.com/user-attachments/assets/a56214f5-0910-440c-b9d4-d75ce18ac482" />
<br />

# HTTP：简单实现一个HTTP服务器

<img width="822" height="462" alt="image" src="https://github.com/user-attachments/assets/2fdedf4c-f305-49e5-b486-7871d001274d" />

# HTTP：实现网页版石头剪刀布
```js
const querystring = require('querystring');

const http = require('http');

const url = require('url');

const fs = require('fs');



const game = require('./game');



let playerWon = 0;



let playerLastAction = null;

let sameCount = 0;





http

    .createServer(function (request, response) {

        // 通过内置模块url，转换发送到该http服务上的http请求包的url，(已过时)

        // 将其分割成 协议(protocol)://域名(host):端口(port)/路径名(pathname)?请求参数(query)



        // 2021年更新：此处nodejs最新版已经建议改用URL对象解析。

        const parsedUrl = new URL(request.url, "http://whatever.com");



        // 浏览器所有对这个服务器的请求，都会走到这个http.createServer的回调函数里

        // 所以这里对不同的请求url做判断，就可以处理不同url的请求的返回



        if (parsedUrl.pathname == '/favicon.ico') {

            // 如果请求url是浏览器icon，比如 http://localhost:3000/favicon.ico的情况

            // 就返回一个200就好了

            response.writeHead(200);

            response.end();

            return;

        }



        

        if (parsedUrl.pathname == '/game') {

            // 如果请求url是游戏请求，比如 http://localhost:3000/game?action=rock的情况

            // 就要把action解析出来，然后执行游戏逻辑



            // 2021年更新：此处nodejs最新版已经建议改用URL对象解析。

            const query = parsedUrl.searchParams;

            const playerAction = query.get('action');



            // 如果统计的玩家胜利次数超过3

            // 或者玩家出现过作弊的情况（sameCount=9代表玩家有过作弊行为）

            if (playerWon >= 3 || sameCount == 9) {

                response.writeHead(500);

                response.end('我再也不和你玩了！');

                return

            }



            // 当玩家操作与上次相同，则连续相同操作统计次数+1，否则统计清零

            // 当玩家操作连续三次相同，则视为玩家作弊，把sameCount置为9代表有过作弊行为

            if (playerLastAction && playerAction == playerLastAction) {

                sameCount++;



            } else {

                sameCount = 0;

            }

            playerLastAction = playerAction



            if (sameCount >= 3) {

                response.writeHead(400);

                response.end('你一直出同一种拳，你作弊！');

                sameCount = 9;

                return 

            }



            // 执行游戏逻辑

            const gameResult = game(playerAction);



            // 先返回头部

            response.writeHead(200);



            // 根据不同的游戏结果返回不同的说明

            if (gameResult == 0) {

                response.end('平局！');



            } else if (gameResult == 1) {

                response.end('你赢了！');

                // 玩家胜利次数统计+1

                playerWon++;



            } else {

                response.end('你输了！');



            }

        }



        // 如果访问的是根路径，则把游戏页面读出来返回出去

        if (parsedUrl.pathname == '/') {

            fs.createReadStream(__dirname + '/index.html').pipe(response);

        }

    })

    .listen(3000)
```

# HTTP：用 express 优化石头剪刀布游戏
在 Node.js 的开发领域中，比较老牌、权威的 HTTP 开源库就是 express ，主要是让我们能更简洁、方便的写出一个 HTTP 服务，大大减轻开发的负担。

https://github.com/expressjs/express

<img width="698" height="200" alt="image" src="https://github.com/user-attachments/assets/81abba92-d4b1-4375-9886-a9bc0edfa099" />
<br />

<img width="750" height="226" alt="image" src="https://github.com/user-attachments/assets/9e741e31-c7d5-4cd6-84cc-d09c5615cc28" />
<br />
<img width="620" height="262" alt="image" src="https://github.com/user-attachments/assets/fd2b8ef8-435c-4501-80f1-388616628df8" />


* Robust routing: express 支持快速的把 Node.js 服务器的路由功能写出来，并且很健壮，不容易出问题。
* HTTP helpers (redirection, caching, etc)：简化了我们开发 HTTP 服务的操作，比如简化了重定向、缓存（协商缓存）等
* Content negotiation：也是简化我们开发 HTTP 服务的操作，对应 Accept 请求头，即请求测声明只接收某种格式的返回包，希望服务器也能返回对应格式的包，服务器识别到对应的 Accept 请求头后，就返回对应格式的包。
* View system supporting 14+ template engines：因为用 Node.js 输出页面的时候，需要把返回的数据嵌入到 HTML 中，这个嵌入的过程业界就使用模版引擎来实现，而 express 支持 14+ 的模版引擎。
* Executable for generating applications quickly：express 提供了一系列强大的脚手架，可以利用这些脚手架快速的创建 express 应用。

<img width="716" height="268" alt="image" src="https://github.com/user-attachments/assets/f4ba2f69-f7e4-4f7d-8adc-7be174198df3" />


```js
const fs = require('fs');
const game = require('./game')
const express = require('express');

// 玩家胜利次数，如果超过3，则后续往该服务器的请求都返回500
var playerWinCount = 0
// 玩家的上一次游戏动作
var lastPlayerAction = null;
// 玩家连续出同一个动作的次数
var sameCount = 0;

const app = express();

// 通过app.get设定 /favicon.ico 路径的路由
// .get 代表请求 method 是 get，所以这里可以用 post、delete 等。这个能力很适合用于创建 rest 服务
app.get('/favicon.ico', function (request, response) {
    // 一句 status(200) 代替 writeHead(200); end();
    response.status(200)
    return;
})

// 设定 /game 路径的路由
app.get('/game',

    function (request, response, next) {
        if (playerWinCount >= 3 || sameCount == 9) {
            response.status(500);
            response.send('我不会再玩了！');
            return;
        }
        
        // 通过next执行后续中间件
        next();

        // 当后续中间件执行完之后，会执行到这个位置
        if (response.playerWon) {
            playerWinCount++;
        }
    },

    function (request, response, next) {
        // express自动帮我们把query处理好挂在request上
        const query = request.query;
        const playerAction = query.action;

        if (!playerAction) {
            response.status(400);
            response.send();
            return;
        }

        if (lastPlayerAction == playerAction) {
            sameCount++
            if (sameCount >= 3) {
                response.status(400);
                response.send('你作弊！我再也不玩了');
                sameCount = 9
                return;
            }

        } else {
            sameCount = 0;
        }
        lastPlayerAction = playerAction;

        // 把用户操作挂在response上传递给下一个中间件
        response.playerAction = playerAction
        next();
    },

    function (req, response) {
        const playerAction = response.playerAction;
        const result = game(playerAction);
        
        // 如果这里执行setTimeout，会导致前面的洋葱模型失效
        // 因为playerWon不是在中间件执行流程所属的那个事件循环里赋值的
        // setTimeout(()=> {
            response.status(200);
            if (result == 0) {
                response.send('平局')

            } else if (result == -1) {
                response.send('你输了')

            } else {
                response.send('你赢了')
                response.playerWon = true;

            }
        // }, 500)
    }
)

app.get('/', function (request, response) {
    // send接口会判断你传入的值的类型，文本的话则会处理为text/html
    // Buffer的话则会处理为下载
    response.send(
        fs.readFileSync(__dirname + '/index.html', 'utf-8')
    )
})

app.listen(3000);
```

**express 洋葱模型**：express 支持多个中间件，通过调用 next 来实现开始执行后续中间件，后续中间件执行完成后，会继续执行 next 后面的代码。
```js
// 通过next执行后续中间件
next();

// 当后续中间件执行完之后，会执行到这个位置
if (response.playerWon) {
    playerWinCount++;
}
```

但是如果后续中间件的代码是在 setTimeout 等异步中执行的，则会导致前面的洋葱模型失效，如上面代码中的 playerWon 判断逻辑，因为 playerWon 不是在中间件执行流程所属的那个事件循环里赋值的，所以导致判断失败。

由于 express 洋葱模型的不完善以及种种其他缺陷，社区就催生出了下一代 HTTP 框架：Koa

# HTTP：用 koa 优化石头剪刀布游戏
koa 和 express 都是社区比较权威的 HTTP 库，他们都出于一个作者之手，koa 本意就是为了弥补 express 的一些设计缺陷而诞生的。

https://github.com/koajs/koa


Koa 核心功能之一就是**中间件**，上面有说到 express 有一个比较大的缺陷就是中间件（洋葱模型不支持异步），express 中间件在同步（没有非阻塞 I/O 或者异步调用的情况下），它是符合洋葱模型的，但是一旦有异步洋葱模型就被打破了，Koa 就解决了这个问题，Koa 中间件可以通过 async function 来编写，也就是 next 函数可以中断中间件的执行，等后面所有的中间件执行完成之后再执行 next 后面的代码。

<img width="778" height="652" alt="image" src="https://github.com/user-attachments/assets/0b3fc252-0036-41d4-b69c-63f8979540e1" />

Koa 还有一个调整是把 request、response 放到 content 中了，这样更符合语义了，后面还可以挂载其他变量到 content 上，还有就是如果想给 response.body 赋值，直接用等号赋值即可。

<img width="780" height="664" alt="image" src="https://github.com/user-attachments/assets/dafc2075-12bf-41fc-87e0-82fb1cae0f9c" />

但是 Koa 把路由去掉了（不过可以通过第三方库来实现，如 koa-mount），让使用者通过中间件自己去实现路由，Koa 不会带路由中间件的，这就是 Koa 和 express 不一样的地方，它追求一个极简的思路，它希望它的内核是非常精简的。

```js
const fs = require('fs');
const game = require('./game')
const koa = require('koa');
const mount = require('koa-mount')

// 玩家胜利次数，如果超过3，则后续往该服务器的请求都返回500
var playerWinCount = 0
// 玩家的上一次游戏动作
var lastPlayerAction = null;
// 玩家连续出同一个动作的次数
var sameCount = 0;

const app = new koa();

app.use(
    mount('/favicon.ico', function (ctx) {
        // koa比express做了更极致的response处理函数
        // 因为koa使用异步函数作为中间件的实现方式
        // 所以koa可以在等待所有中间件执行完毕之后再统一处理返回值，因此可以用赋值运算符
        ctx.status = 200;
    })
)

const gameKoa = new koa();
app.use(
    mount('/game', gameKoa)
)
gameKoa.use(
    async function (ctx, next) {
        if (playerWinCount >= 3) {
            ctx.status = 500;
            ctx.body = '我不会再玩了！'
            return;
        }

        // 使用await 关键字等待后续中间件执行完成
        await next();

        // 就能获得一个准确的洋葱模型效果
        if (ctx.playerWon) {
            playerWinCount++;
        }
    }
)
gameKoa.use(
    async function (ctx, next) {
        const query = ctx.query;
        const playerAction = query.action;
        if (!playerAction) {
            ctx.status = 400;
            return;
        }
        if (sameCount == 9) {
            ctx.status = 500;
            ctx.body = '我不会再玩了！'
        }

        if (lastPlayerAction == playerAction) {
            sameCount++
            if (sameCount >= 3) {
                ctx.status = 400;
                ctx.body = '你作弊！我再也不玩了'
                sameCount = 9
                return;
            }

        } else {
            sameCount = 0;
        }
        lastPlayerAction = playerAction;
        ctx.playerAction = playerAction
        await next();
    }
)
gameKoa.use(
    async function (ctx, next) {
        const playerAction = ctx.playerAction;
        const result = game(playerAction);

        // 对于一定需要在请求主流程里完成的操作，一定要使用await进行等待
        // 否则koa就会在当前事件循环就把http response返回出去了
        await new Promise(resolve => {
            // 模拟500毫秒后才返回的现象。
            setTimeout(() => {
                ctx.status = 200;
                if (result == 0) {
                    ctx.body = '平局'

                } else if (result == -1) {
                    ctx.body = '你输了'

                } else {
                    ctx.body = '你赢了'
                    ctx.playerWon = true;

                }
                resolve();
            }, 500)
        })
    }
)

app.use(
    mount('/', function (ctx) {
        ctx.body = fs.readFileSync(__dirname + '/index.html', 'utf-8')
    })
)
app.listen(3000);
```

<img width="610" height="222" alt="image" src="https://github.com/user-attachments/assets/7ac20c51-10e4-4230-b00e-c7519f85be40" />
<br />

<img width="606" height="244" alt="image" src="https://github.com/user-attachments/assets/917f20d6-1361-42a6-9cdf-4ddc13fe53fe" />
<br />

<img width="604" height="180" alt="image" src="https://github.com/user-attachments/assets/557ddf43-97f0-4075-bd56-76cfdd461982" />
<br />

<img width="606" height="206" alt="image" src="https://github.com/user-attachments/assets/8142f81d-0bd6-47a5-89c1-b8fff599927a" />
<br />

express 适合应用于一些小型应用，koa 适合应用于一些大型、可维护性高的程序。

# RPC 调用：什么是 RPC 调用？
<img width="620" height="262" alt="image" src="https://github.com/user-attachments/assets/07e3f0f1-0f3d-4290-b6f7-f03e7e76ba3f" /><br />

<img width="614" height="220" alt="image" src="https://github.com/user-attachments/assets/75dbe2db-c92a-4ada-a492-e214ce292410" /><br />

<img width="694" height="358" alt="image" src="https://github.com/user-attachments/assets/6736e400-e644-4973-b42c-59c7aa644bdd" /><br />

<img width="690" height="362" alt="image" src="https://github.com/user-attachments/assets/8c806e8a-c45b-4aa8-9ffe-023262df04b1" /><br />

单工通讯：只有一方能给另一方放送消息。

<img width="740" height="298" alt="image" src="https://github.com/user-attachments/assets/e70545c9-76b6-47c1-9073-63257dd8a6da" /><br />

半双工通信：同一时间内，只有一方能给另一方放送消息，或者理解为轮番单工通讯。

<img width="606" height="422" alt="image" src="https://github.com/user-attachments/assets/fb40cad9-9fb6-4dde-a4a2-93ab88bb3251" /><br />

全双工通信：客户端和服务端能自由的通信，客户端往服务端发送消息的同时，服务端也可以往客户端发送消息。

<img width="608" height="356" alt="image" src="https://github.com/user-attachments/assets/43c8c788-071d-4f2a-b0e4-7143027d2e8e" /><br />


为什么有全双工通信，还需要半双工通信呢？主要是因为实现成本原因。

<img width="670" height="266" alt="image" src="https://github.com/user-attachments/assets/73064bd5-4b40-4b20-909c-6be83532144b" /><br />


# RPC 调用：Node.js Buffer 编解码二进制数据包

Node.js Buffer 文档：https://nodejs.org/docs/latest/api/buffer.html

## Buffer 的创建
Node.js 建议用来创建 Buffer 的方式：Buffer.from(), Buffer.alloc(), and Buffer.allocUnsafe()

<img width="812" height="484" alt="image" src="https://github.com/user-attachments/assets/4b6dae22-08a1-4a5f-9003-0f735e48bcb5" /><br />

## Buffer 的读写

<img width="880" height="500" alt="image" src="https://github.com/user-attachments/assets/87eef599-5c69-4ea6-8d86-ee4044687d09" /><br />

从上面的例子可以看到，Buffer 是两位数一组的，每一位数是一个 16 进制。

比如执行 writeInt8(2, 1) 时，结果是在第二组写入了 10 （即 Int8 只占用 1 位）；执行 writeInt16(512, 2) 时，结果是在第三组、第四组写入 01 00 （即 Int16 占用 2 位）；

BE 、LE 就是大端小端的区别，也就是低位和高位的排布，BE 表示高位放在前面，LE 表示高位放在后面；

具体使用什么函数，需要和后台协商的。
<img width="632" height="568" alt="image" src="https://github.com/user-attachments/assets/3598a9a5-b97a-47fa-9a30-bfe5e8c82926" /><br />
<img width="768" height="558" alt="image" src="https://github.com/user-attachments/assets/44123444-b30c-4ec3-88c5-ce8d3fc04a13" /><br />
<img width="786" height="776" alt="image" src="https://github.com/user-attachments/assets/b1b1833d-c11d-4bc6-9659-1f7c169687b7" /><br />

二进制协议就是不同字段放到二进制流的不同位置，比如下面截图中，我们定义前三位表示一个值，后两位表示一个值，再后面两位表示一个值，但是使用二进制协议我们就需要理解每一个字段的值怎么写、读以及它的类型是什么，有点麻烦，不像 JSON stringify / parse 一下就行.

<img width="788" height="356" alt="image" src="https://github.com/user-attachments/assets/a8ec26e4-18e5-49b4-8100-d2254abba69b" /><br />

不过创建二进制协议业界也有一些解决方案，比如 google 研发的 protocol buffer 二进制协议编码库，可以达到 JSON stringify 差不多级别的简单操作发生来编码二进制协议.

https://protobuf.dev/

protocol buffers 是为 node.js 实现的库：

<img width="650" height="132" alt="image" src="https://github.com/user-attachments/assets/a5d659d3-ef2f-4e99-a6f4-0de9e3bde986" /><br />
<img width="672" height="538" alt="image" src="https://github.com/user-attachments/assets/140a50f5-13d5-4135-873a-0b68362357fb" /><br />
<img width="696" height="318" alt="image" src="https://github.com/user-attachments/assets/bb5930f9-c5b7-4f38-9056-d9996c500ea6" /><br />

# RPC 调用：Node.js net 建立多路复用的 RPC 通道
怎么使用 Node.js 的内置模块 net 来搭建一个多路复用的 RPC 通道？

## 使用 net 实现单工通讯
只能 client 往 server 发送数据。
```js
// client.js

const net = require('net');

const socket = new net.Socket({});

socket.connect({
    host: '127.0.0.1',
    port: 4000
})

socket.write('good morning geekbang');
```

```js
// server.js

const net = require('net');

const server = net.createServer((socket)=> {
    socket.on('data', function(buffer) {
        console.log(buffer, buffer.toString())
    })
});

server.listen(4000);
```

<img width="662" height="102" alt="image" src="https://github.com/user-attachments/assets/90a58fad-94fd-4f86-b3f0-9162eaf0aa22" />


## 使用 net 实现半双工通讯
只能 client 、server 交替进行发送数据，如下代码：client 给 server 发送请求后，server 处理完数据并返回给 client ，client 收到返回数据后再发送下一个请求到 server 
```js
// client.js
const net = require('net');

// 创建socket
const socket = new net.Socket({});

// 连接服务器
socket.connect({
    host: '127.0.0.1',
    port: 4000
});


const lessonids = [
    "136797",
    "136798",
    "136799",
    "136800",
    "136801",
    "136803",
    "136804",
    "136806",
    "136807",
    "136808",
    "136809",
    "141994",
    "143517",
    "143557",
    "143564",
    "143644",
    "146470",
    "146569",
    "146582"
]

let id = Math.floor(Math.random() * lessonids.length);

// 往服务器传数据
socket.write(encode(id));

socket.on('data', (buffer) => {
    console.log(buffer.toString())

    // 接收到数据之后，按照半双工通信的逻辑，马上开始下一次请求
    id = Math.floor(Math.random() * lessonids.length);
    socket.write(encode(id));
})

// 把编码请求包的逻辑封装为一个函数
function encode(index) {
    buffer = Buffer.alloc(4);
    buffer.writeInt32BE(
        lessonids[index]
    );
    return buffer;
}
```

```js
// server.js

const net = require('net');

// 创建tcp服务器
const server = net.createServer((socket) => {

    socket.on('data', function(buffer) {
        // 从传来的buffer里读出一个int32
        const lessonid = buffer.readInt32BE();

        // 50毫秒后回写数据
        setTimeout(()=> {
            socket.write(
                Buffer.from(data[lessonid])
            );
        }, 50)
    })

});

// 监听端口启动服务
server.listen(4000);

const data = {
    136797: "01 | 课程介绍",
    136798: "02 | 内容综述",
    136799: "03 | Node.js是什么？",
    136800: "04 | Node.js可以用来做什么？",
    136801: "05 | 课程实战项目介绍",
    136803: "06 | 什么是技术预研？",
    136804: "07 | Node.js开发环境安装",
    136806: "08 | 第一个Node.js程序：石头剪刀布游戏",
    136807: "09 | 模块：CommonJS规范",
    136808: "10 | 模块：使用模块规范改造石头剪刀布游戏",
    136809: "11 | 模块：npm",
    141994: "12 | 模块：Node.js内置模块",
    143517: "13 | 异步：非阻塞I/O",
    143557: "14 | 异步：异步编程之callback",
    143564: "15 | 异步：事件循环",
    143644: "16 | 异步：异步编程之Promise",
    146470: "17 | 异步：异步编程之async/await",
    146569: "18 | HTTP：什么是HTTP服务器？",
    146582: "19 | HTTP：简单实现一个HTTP服务器"
}
```

## 全双工通信
半双工通信要想实现全双工通信，需要处理**时序问题**，也就是 client 发送一堆请求给 client 后 client 返回时需要知道那个返回数据对应那个请求。一个处理方案是给请求加上包序号：

<img width="818" height="664" alt="image" src="https://github.com/user-attachments/assets/296c4e15-0cd7-4ab1-829b-e841832bf9bd" />


但是如果 client 同时发送 100 个请求，可以看到 server 收到了 550 长度的请求包，这是 TCP 链接的底层机制导致的：TCP 链接会把同时发送的包拼起来，拼成一个大包，一次性发送给网络的另一端，来达到优化的效果，这是 TCP 的优化机制，俗称为粘包，出现粘包时就需要对完整的包进行切分，这就是全双工的第二个问题：**粘包问题** 

<img width="736" height="566" alt="image" src="https://github.com/user-attachments/assets/de3ed8a8-c604-4c0a-970c-d65888239636" />


下面代码在 buffer 的开头加了 seq 包序号来处理时序问题，引入了标记包长的字段来处理粘包、不完整包的问题：
```js
// client.js

const net = require('net');

const socket = new net.Socket({});

socket.connect({
    host: '127.0.0.1',
    port: 4000
});

let id = Math.floor(Math.random() * LESSON_IDS.length);

let oldBuffer = null;
socket.on('data', (buffer) => {
    // 把上一次data事件使用残余的buffer接上来
    if (oldBuffer) {
        buffer = Buffer.concat([oldBuffer, buffer]);
    }
    let completeLength = 0;

    // 只要还存在可以解成完整包的包长
    while (completeLength = checkComplete(buffer)) {
        const package = buffer.slice(0, completeLength);
        buffer = buffer.slice(completeLength);

        // 把这个包解成数据和seq
        const result = decode(package);
        console.log(`包${result.seq}，返回值是${result.data}`);
    }

    // 把残余的buffer记下来
    oldBuffer = buffer;
})


let seq = 0;
/**
 * 二进制包编码函数
 * 在一段rpc调用里，客户端需要经常编码rpc调用时，业务数据的请求包
 */
function encode(data) {
    // 正常情况下，这里应该是使用 protobuf 来encode一段代表业务数据的数据包
    // 为了不要混淆重点，这个例子比较简单，就直接把课程id转buffer发送
    const body = Buffer.alloc(4);
    body.writeInt32BE(LESSON_IDS[data.id]);

    // 一般来说，一个rpc调用的数据包会分为定长的包头和不定长的包体两部分
    // 包头的作用就是用来记载包的序号和包的长度，以实现全双工通信
    const header = Buffer.alloc(6);
    header.writeInt16BE(seq)
    header.writeInt32BE(body.length, 2);

    // 包头和包体拼起来发送
    const buffer = Buffer.concat([header, body])

    console.log(`包${seq}传输的课程id为${LESSON_IDS[data.id]}`);
    seq++;
    return buffer;
}

/**
 * 二进制包解码函数
 * 在一段rpc调用里，客户端需要经常解码rpc调用时，业务数据的返回包
 */
function decode(buffer) {
    const header = buffer.slice(0, 6);
    const seq = header.readInt16BE();

    const body = buffer.slice(6)

    return {
        seq,
        data: body.toString()
    }
}

/**
 * 检查一段buffer是不是一个完整的数据包。
 * 具体逻辑是：判断header的bodyLength字段，看看这段buffer是不是长于header和body的总长
 * 如果是，则返回这个包长，意味着这个请求包是完整的。
 * 如果不是，则返回0，意味着包还没接收完
 * @param {} buffer 
 */
function checkComplete(buffer) {
    if (buffer.length < 6) {
        return 0;
    }
    const bodyLength = buffer.readInt32BE(2);
    return 6 + bodyLength
}


for (let k = 0; k < 100; k++) {
    id = Math.floor(Math.random() * LESSON_IDS.length);
    socket.write(encode({ id }));
}


const LESSON_IDS = [
    "136797",
    "136798",
    "136799",
    "136800",
    "136801",
    "136803",
    "136804",
    "136806",
    "136807",
    "136808",
    "136809",
    "141994",
    "143517",
    "143557",
    "143564",
    "143644",
    "146470",
    "146569",
    "146582"
]
```

```js
// server.js

const net = require('net');

const server = net.createServer((socket) => {

    let oldBuffer = null;
    socket.on('data', function (buffer) {
        // 把上一次data事件使用残余的buffer接上来
        if (oldBuffer) {
            buffer = Buffer.concat([oldBuffer, buffer]);
        }

        let packageLength = 0;
        // 只要还存在可以解成完整包的包长
        while (packageLength = checkComplete(buffer)) {
            const package = buffer.slice(0, packageLength);
            buffer = buffer.slice(packageLength);

            // 把这个包解成数据和seq
            const result = decode(package);

            // 计算得到要返回的结果，并write返回
            socket.write(
                encode(LESSON_DATA[result.data], result.seq)
            );
        }

        // 把残余的buffer记下来
        oldBuffer = buffer;
    })

});

server.listen(4000);

/**
 * 二进制包编码函数
 * 在一段rpc调用里，服务端需要经常编码rpc调用时，业务数据的返回包
 */
function encode(data, seq) {
    // 正常情况下，这里应该是使用 protobuf 来encode一段代表业务数据的数据包
    // 为了不要混淆重点，这个例子比较简单，就直接把课程标题转buffer返回
    const body = Buffer.from(data)

    // 一般来说，一个rpc调用的数据包会分为定长的包头和不定长的包体两部分
    // 包头的作用就是用来记载包的序号和包的长度，以实现全双工通信
    const header = Buffer.alloc(6);
    header.writeInt16BE(seq)
    header.writeInt32BE(body.length, 2);

    const buffer = Buffer.concat([header, body])

    return buffer;
}

/**
 * 二进制包解码函数
 * 在一段rpc调用里，服务端需要经常解码rpc调用时，业务数据的请求包
 */
function decode(buffer) {
    const header = buffer.slice(0, 6);
    const seq = header.readInt16BE();

    // 正常情况下，这里应该是使用 protobuf 来decode一段代表业务数据的数据包
    // 为了不要混淆重点，这个例子比较简单，就直接读一个Int32即可
    const body = buffer.slice(6).readInt32BE()

    // 这里把seq和数据返回出去
    return {
        seq,
        data: body
    }
}

/**
 * 检查一段buffer是不是一个完整的数据包。
 * 具体逻辑是：判断header的bodyLength字段，看看这段buffer是不是长于header和body的总长
 * 如果是，则返回这个包长，意味着这个请求包是完整的。
 * 如果不是，则返回0，意味着包还没接收完
 * @param {} buffer 
 */
function checkComplete(buffer) {
    if (buffer.length < 6) {
        return 0;
    }
    const bodyLength = buffer.readInt32BE(2);
    return 6 + bodyLength
}

// 假数据
const LESSON_DATA = {
    136797: "01 | 课程介绍",
    136798: "02 | 内容综述",
    136799: "03 | Node.js是什么？",
    136800: "04 | Node.js可以用来做什么？",
    136801: "05 | 课程实战项目介绍",
    136803: "06 | 什么是技术预研？",
    136804: "07 | Node.js开发环境安装",
    136806: "08 | 第一个Node.js程序：石头剪刀布游戏",
    136807: "09 | 模块：CommonJS规范",
    136808: "10 | 模块：使用模块规范改造石头剪刀布游戏",
    136809: "11 | 模块：npm",
    141994: "12 | 模块：Node.js内置模块",
    143517: "13 | 异步：非阻塞I/O",
    143557: "14 | 异步：异步编程之callback",
    143564: "15 | 异步：事件循环",
    143644: "16 | 异步：异步编程之Promise",
    146470: "17 | 异步：异步编程之async/await",
    146569: "18 | HTTP：什么是HTTP服务器？",
    146582: "19 | HTTP：简单实现一个HTTP服务器"
}
```

<img width="664" height="188" alt="image" src="https://github.com/user-attachments/assets/88d5e62b-8ff1-4b77-b108-60f2054114fc" />

<img width="618" height="254" alt="image" src="https://github.com/user-attachments/assets/62ae4464-9ee4-496d-be04-3d5d1780cffd" />

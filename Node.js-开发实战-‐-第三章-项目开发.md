# 26. 项目启动：整体需求分析
以实现极客时间网站为例，实现一个用 Node.js 实现 BFF 层的网站，即使用 Node.js 向前端提供 HTTP 服务，同时使用后端的 RPC 通信从后端拉取数据。

回顾：

<img width="602" height="200" alt="image" src="https://github.com/user-attachments/assets/5a04d6b9-bfd5-43f9-b02a-fabf72016c94" /><br />

<img width="612" height="222" alt="image" src="https://github.com/user-attachments/assets/1a20eb22-8c97-453a-acd1-5e0b84b1d286" /><br />

# 27. 项目启动：极客时间 App 下载页开发
实现一个静态文件服务器：
```js
const koa = require('koa');
const fs = require('fs');
const mount = require('koa-mount');
const static = require('koa-static');

const app = new koa();

app.use(
    static(__dirname + '/source/')
);

app.use(
    mount('/', async (ctx) => {
        ctx.body = fs.readFileSync(__dirname + '/source/index.htm', 'utf-8')
    })
);


// app.listen(4000);
module.exports = app;
```

# 28. 课程详情页：极客时间详情页需求解构

<img width="642" height="184" alt="image" src="https://github.com/user-attachments/assets/6ff497b6-6202-425a-a1bf-223519ce5cf7" /><br />
<img width="618" height="208" alt="image" src="https://github.com/user-attachments/assets/3d9c0a47-efa4-46b5-a6fe-810dd563b6bc" /><br />

# 29. 课程详情页：将 ES6 模版字符串改造成模板引擎
```js
const user = {
    name: '<script />'
}

const result = `<h2>${user.name}</h2>`
const vm = require('vm');

const templateMap = {
    templateA: '`<h2>${include("templateB")}</h2>`',
    templateB: '`<p>hahahaha</p>`'
}

const context = {
    include(name) {
        return templateMap[name]()
    },

    _: function(markup) {
        if (!markup) return '';
        return String(markup)
            .replace(/&/g, '&amp;')
            .replace(/</g, '&lt;')
            .replace(/>/g, '&gt;')
            .replace(/'/g, '&#39;')
            .replace(/"/g, '&quot;')
    } 
}

Object.keys(templateMap).forEach(key=> {
    const temp = templateMap[key];

    templateMap[key] = vm.runInNewContext(`
        (function() {return ${temp}})
    `, context);
})

console.log(templateMap['templateA']());
```

# 30. 课程详情页：极客时间详情页需求实现
使用静态文件中间件 koa-static 、路由中间件 koa-mount

BFF 服务要和后端服务进行 RPC 通信，需要和后端同学确认协议，也就是请求、响应包的格式，如下内容：
```proto
# detail.proto
message Column {
    required int32 id = 1;
    required string column_cover = 2;
    required string column_title = 3;
    required string column_subtitle = 4;
    required string author_name = 5;
    required string author_intro = 6;
    required string column_intro = 7;
    required string column_unit = 8;
    required uint32 sub_count = 9;
    required string update_frequency = 10;
    required uint32 column_price = 11;
    optional uint32 column_price_market = 12;
    repeated Article articles = 13;
}
message Article {
    required uint32 id = 1;
    required bool is_video_preview = 2;
    required string article_title = 3;
}

# 响应包的格式：后台需要把这种格式的响应包返回给请求端
message ColumnResponse {
    required Column column = 1;
    repeated Column recommendColumns = 2;
}

# 请求包的格式：请求端需要编码出遵循这个格式的请求包，发送到后台
message ColumnRequest {
    required int32 columnid = 1;
}
```

由于全双工通信有时序、粘包/缺包/包错乱等问题，因此需要在请求、响应包中包含 seq 、包总长字段，可以和后台协定：每一个包都会有一个 8 位长度的 header ，前 4 位是 seq ，后四位就是包长度，来达到一个全双工通讯的效果：
```js
const head = Buffer.alloc(8);
head.writeInt32BE(seq);
head.writeInt32BE(body.length, 4);
```

我们使用 easy_sock 来实现 Node.js 和后端 RPC 通讯的模块：

```js
// client.js

const EasySock = require('easy_sock');

const protobuf = require('protocol-buffers')
const fs = require('fs');
const schemas = protobuf(fs.readFileSync(`${__dirname}/detail.proto`)); // 读取协议文件

// 创建一个 EasySock 实例
const easySock = new EasySock({ 
    ip: '127.0.0.1', // 后端服务 ip 地址
    port: 4000, // 后端服务 ip 端口
    timeout: 500,
    keepAlive: true // TCP 链接是否是全双工通讯
})

// 编码请求包
easySock.encode = function(data, seq) {
    // 把 data 数据按照 ColumnRequest 格式打包成 buffer
    const body = schemas.ColumnRequest.encode(data);

    // 与后端协商好用来实现全双工通讯的两个字段
    const head = Buffer.alloc(8); // 创建一个 8 位长度的 buffer
    head.writeInt32BE(seq); // 包的序号
    head.writeInt32BE(body.length, 4); // 包总长度

    return Buffer.concat([head, body]); // 把头和 body 连起来
}

// 解码服务端响应的响应包
easySock.decode = function(buffer) {
    const seq = buffer.readInt32BE(); // 读出前两位 seq
    const body = schemas.ColumnResponse.decode(buffer.slice(8)); // 按照 ColumnResponse 格式解析 buffer 第 8 位之后的数据
    
    return {
        result: body,
        seq
    }
}

// 用来判断包是否已接收完成，用来处理粘包、缺包的情况
easySock.isReceiveComplete = function(buffer) {
    if (buffer.length < 8) { // 判断是否小于 buffer 的最小长度（即 header 中 seq 、包总长度）
        return 0
    }
    const bodyLength = buffer.readInt32BE(4); // 读取出 header 中 body 长度

    if (buffer.length >= bodyLength + 8) { // 如果 buffer 的总长度大于等于 body 长度加 header 长度，则返回包应该有的长度
        return bodyLength + 8
        
    } else {
        return 0
    }
}

module.exports = easySock;
``` 

如下代码，在 Node.js BFF HTTP 服务中，当用户请求 columnid 时，则调用上面写好的 rpcClient 请求后台服务获取数据：
```js
// index.js 

const mount = require('koa-mount');
const static = require('koa-static')
const app = new (require('koa'));
const rpcClient = require('./client');
const template = require('./template');

const detailTemplate = template(__dirname + '/template/index.html');

app.use(mount('/static', static(`${__dirname}/source/static/`)))

app.use(async (ctx) => {
    if (!ctx.query.columnid) {
        ctx.status = 400;
        ctx.body = 'invalid columnid';
        return 
    }

    const result = await new Promise((resolve, reject) => {

        // 发起 rpc 请求数据
        rpcClient.write({
            columnid: ctx.query.columnid
        }, function (err, data) {
            err ? reject(err) : resolve(data)
        })
    })

    ctx.status = 200;
    
    // 把请求到的数据放到模版引擎，有模版引擎把数据转换成 HTML 之后再返回出去
    ctx.body = detailTemplate(result);
})

app.listen(3000)

// module.exports = app;
```

上面用到的模版引擎代码如下：
```js
// template.js
const fs = require('fs');
const vm = require('vm');

const templateCache = {};

const templateContext = vm.createContext({
    include: function (name, data) {
        const template = templateCache[name] || createTemplate(name)
        return template(data);
    }
});

function createTemplate(templatePath) {

    templateCache[templatePath] = vm.runInContext(
        `(function (data) {
            with (data) {
                return \`${fs.readFileSync(templatePath, 'utf-8')}\`
            }
        })`,
        templateContext
    );

    return templateCache[templatePath]
}

module.exports = createTemplate
```

# 31. 课程播放页：极客时间播放页需求解构

<img width="894" height="504" alt="image" src="https://github.com/user-attachments/assets/4e46174a-6264-440e-9eae-b8328124d0cb" />

RESTful API 介绍：https://docs.github.com/en/rest?apiVersion=2026-03-10

<img width="873" height="491" alt="image" src="https://github.com/user-attachments/assets/f4e21e21-46da-4fa0-93ac-98e187fc7ef1" />

RESTful API 的问题：
* RESTful API 是针对资源的，针对多资源的请求就很麻烦，比如我们要从不同的 repo 获取 issues 列表，然后又需要把这些 repo 的 issues 列表聚合起来，那这里要发起的 HTTP 请求就很多了。
* 比如某些组件只需要 issue 的几个字段，如 date 字段，这时只能直接请求 issue 接口，拿到一堆数据之后再把 date 取出来，这里存在很大的带宽浪费，从而增加了服务器的成本

因此 Facebook 提出了一个新的请求规范：Graphql API ，github api 后面也渐渐的忘 Graphql 迁移了

<img width="573" height="218" alt="image" src="https://github.com/user-attachments/assets/d143dbc4-6cda-452b-86f3-42b6d0147baf" />


# 32. 课程播放页：GraphQL API 服务

<img width="538" height="154" alt="image" src="https://github.com/user-attachments/assets/1ca88d92-b293-48eb-8e39-55a5118bd45f" />

官网：https://graphql.cn/learn/

Node.js 中简单测试一下 graphql ：
```js
// query.js

var { graphql, buildSchema } = require('graphql');

// Construct a schema, using GraphQL schema language
var schema = buildSchema(`
  type Query {
    hello: String
  }
`);

// The root provides a resolver function for each API endpoint
var root = {
  hello: () => {
    return 'Hello world!';
  },
};

module.exports = function(query) {
    // Run the GraphQL query '{ hello }' and print out the response
    return graphql(schema, query, root).then((response) => {
      return response;
    });
}
```

```js
// index.js

const query = require('./query');

query('{ hello }').then(res=> {
    console.log(res);
})
```


koa http 服务中通过 koa-graphql 提供 graphql 接口：
```js
// schema.js

const { graphql, buildSchema } = require('graphql');

const schema = buildSchema(`
    type Comment {
        id: Int
        avatar: String
        name: String
        isTop: Boolean
        content: String
        publishDate: String
        commentNum: Int
        praiseNum: Int
    }
    type Query {
        comment: [Comment]
    }
`)

schema.getQueryType().getFields().comment.resolve = () => {
    return [{
        id: 1,
        avatar: "https://static001.geekbang.org/account/avatar/00/0f/52/62/1b3ebed5.jpg",
        name: "僵尸浩",
        isTop: true,
        content: "哈哈哈哈",
        publishDate: "今天",
        commentNum: 10,
        praiseNum: 5
    }]
}

module.exports = schema;
```

```js
// server.js

const app = new (require('koa'));
const graphqlHTTP = require('koa-graphql');


app.use(
    graphqlHTTP({
        schema: require('./schema')
    })
)

app.listen(3000);
```

# 33. 课程播放页：极客时间播放页需求实现

使用 graphql API 来实现点赞的功能：

```js
// schema.js

const { graphql, buildSchema } = require('graphql');
const mockDatabase = require('./mock-database')

const schema = buildSchema(`
    type Comment {
        id: Int
        avatar: String
        name: String
        isTop: Boolean
        content: String
        publishDate: String
        commentNum: Int
        praiseNum: Int
    }
    type Query {
        comment: [Comment]
    }
    type Mutation {
        praise(id: Int): Int
    }
`)

schema.getQueryType().getFields().comment.resolve = () => {
    return Object.keys(mockDatabase).map(key=> {
        return mockDatabase[key];
    })
}
schema.getMutationType().getFields().praise.resolve = (args0, { id }) => {
    mockDatabase[id].praiseNum++;

    return mockDatabase[id].praiseNum
}

module.exports = schema;
```

```js
// server.js

const fs = require('fs');
const app = new (require('koa'));
const mount = require('koa-mount');
const static = require('koa-static');
const graphqlHTTP = require('koa-graphql');


app.use(
    // 给koa-graphql传一个graphql的协议文件，就会自动帮你生成graphql-api
    mount('/api', graphqlHTTP({
        schema: require('./schema')
    }))
    
)

app.use(
    mount('/static', static(`${__dirname}/source/static`))
)

app.use(
    mount('/', async (ctx) => {
        ctx.status = 200;

        ctx.body = fs.readFileSync(`${__dirname}/source/index.htm`, 'utf-8')
    })
)

// module.exports = app;
app.listen(3000)
```

# 34. 课程列表页：极客时间列表页需求解构


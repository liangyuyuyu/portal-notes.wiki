# 什么是 Node.js ？
## 官网介绍
* Node.js 是一个基于 **Chrome V8 引擎**的 JavaScript 运行环境。
* Node.js 使用了一个**事件驱动**、**非阻塞式 I/O** 的模型，使其轻量又高效。

## 详细介绍
官网的介绍晦涩难懂，但其实在 Node.js 中写 JS 和在 Chrome 中写 JS 几乎是一样的，不一样的地方只有：
* Node.js 中没有浏览器 API ，即 document 、 window 等。
* Node.js 中加了许多 Node.js 相关的 API ，如文件系统、进程等。

对于开发者来说，Node.js ：
* 你在 Chrome 里写 JavaScript 控制浏览器。
* Node.js 让你用类似的方式控制整个计算机。

Node.js 的真谛（如官网的介绍），需要你在学习 Node.js 的过程中慢慢理解。

# Node.js 能用来做什么？
Node.js 现阶段被广泛的用在 Web 服务的开发上，比如腾讯视频，腾讯视频采用 Node.js 作为 Web 服务的中间层主要原因如下，这两个需求就决定了需要做服务端渲染。
1. 搜索引擎的优化。
2. 网页首屏的加速。

搜索引擎优化 + 首屏速度优化 = 服务端渲染  
服务端渲染 + 前后端同构 = Node.js

做服务端渲染需要考虑前后端代码复用的问题，同一个模版可能在前端渲染，也可能在后端渲染，也就是前后端可以用同一套代码的，为了达到前后端同构 + 服务端渲染，所以采用了 Node.js 。

<img width="1188" height="646" alt="image" src="https://github.com/user-attachments/assets/53879c40-c10b-4946-9136-121774d0eb4b" />
<img width="880" height="358" alt="image" src="https://github.com/user-attachments/assets/bf8a5a11-9308-40e5-8c9c-faeb7133be8b" />


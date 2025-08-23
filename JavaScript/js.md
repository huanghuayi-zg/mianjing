JS有哪几种数据类型  
**答案：** JavaScript 有 8 种数据类型，分为两大类：原始类型（primitive types）和引用类型（object types）。具体如下：

原始类型（共7种）：

undefined
null
boolean
number
string
symbol（ES6 引入）
bigint（ES2020 引入）
引用类型（1种）： 8. object（包括普通对象、数组、函数、Date、RegExp 等）
注意：function 虽然可以通过 typeof 检测为 'function'，但它本质上是 object 的一种子类型，只是 JavaScript 引擎对其做了特殊处理。

宏任务和微任务典型的API有哪些  
**答案：** 典型的宏任务（macrotask）API包括：setTimeout、setInterval、setImmediate（Node.js）、I/O操作、UI渲染；典型的微任务（microtask）API包括：Promise.then/catch/finally、MutationObserver（浏览器环境）、queueMicrotask、process.nextTick（Node.js）。

JS事件循环  
**答案：** JavaScript事件循环（Event Loop）是JavaScript实现异步非阻塞编程的核心机制，它负责协调调用栈、任务队列（宏任务队列）和微任务队列的执行顺序。
若栈有就做，没有就看微任务，有就做，没有就看宏任务，然后再会看栈

怎么实现懒加载  
**答案：** 懒加载（Lazy Loading）是一种延迟加载策略，指的是在真正需要某个资源或对象时才进行加载和初始化，而不是在程序启动或对象创建时就立即加载。
实现懒加载的方式根据应用场景不同而有所区别，常见于图片加载、模块导入、数据库查询、单例模式等场景。核心实现方式包括事件监听、条件判断、代理模式、动态导入

JS的原型和原型链
**答案：** JavaScript中的原型（Prototype）是实现对象继承的核心机制。每个函数都有一个prototype属性，指向一个对象（即原型对象），而每个对象（除null外）都有一个内部属性[[Prototype]]，指向其构造函数的prototype对象。
原型链是通过对象的[[Prototype]]逐级向上查找属性和方法的链条，直到找到对应属性或到达原型链的末端（null）为止。
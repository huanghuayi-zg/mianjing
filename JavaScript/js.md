###  JS有哪几种数据类型  
**答案：** JavaScript 有 8 种数据类型，分为两大类：原始类型（primitive types）和引用类型（object types）。具体如下：

原始类型（共7种）：

undefined
null
boolean
number
string
symbol（ES6 引入）
bigint（ES2020 引入）
引用类型（1种）：  object（包括普通对象、数组、函数、Date、RegExp 等）
注意：function 虽然可以通过 typeof 检测为 'function'，但它本质上是 object 的一种子类型，只是 JavaScript 引擎对其做了特殊处理。

###  宏任务和微任务典型的API有哪些  
**答案：** 典型的宏任务（macrotask）API包括：setTimeout、setInterval、setImmediate（Node.js）、I/O操作、UI渲染；典型的微任务（microtask）API包括：Promise.then/catch/finally、MutationObserver（浏览器环境）、queueMicrotask、process.nextTick（Node.js）。

###  JS事件循环  
**答案：** JavaScript事件循环（Event Loop）是JavaScript实现异步非阻塞编程的核心机制，它负责协调调用栈、任务队列（宏任务队列）和微任务队列的执行顺序。
若栈有就做，没有就看微任务，有就做，没有就看宏任务，然后再会看栈

###  怎么实现懒加载  
**答案：** 懒加载（Lazy Loading）是一种延迟加载策略，指的是在真正需要某个资源或对象时才进行加载和初始化，而不是在程序启动或对象创建时就立即加载。
实现懒加载的方式根据应用场景不同而有所区别，常见于图片加载、模块导入、数据库查询、单例模式等场景。核心实现方式包括事件监听、条件判断、代理模式、动态导入

###  JS的原型和原型链
**答案：** JavaScript中的原型（Prototype）是实现对象继承的核心机制。每个函数都有一个prototype属性，指向一个对象（即原型对象），而每个对象（除null外）都有一个内部属性[[Prototype]]，指向其构造函数的prototype对象。
原型链是通过对象的[[Prototype]]逐级向上查找属性和方法的链条，直到找到对应属性或到达原型链的末端（null）为止。

###  webpack和vite常用配置
**答案：** webpack 和 Vite 是现代前端开发中常用的构建工具，它们通过配置文件来定制项目构建行为。以下是两者常用配置项的总结：
webpack 常用配置：

entry：指定入口文件
output：配置输出路径和文件名
mode：设置开发或生产模式
module.rules：配置 loader，处理不同类型的资源（如 js、css、图片）
plugins：使用插件扩展功能（如 HtmlWebpackPlugin、MiniCssExtractPlugin）
resolve：配置模块解析规则（如别名 alias、扩展名自动补全）
devServer：配置本地开发服务器（如端口、代理、热更新）
optimization：优化输出（如代码分割、压缩）

Vite 常用配置（vite.config.js）：
plugins：使用 Vite 插件（如 @vitejs/plugin-react）
resolve.alias：配置路径别名
server.port / server.host / server.open：开发服务器配置
server.proxy：配置请求代理
build.outDir / build.assetsDir：构建输出目录
build.rollupOptions：自定义 Rollup 打包配置（如多页应用）
define：定义全局常量
envDir：环境变量文件存放目录

###  怎么实现响应式布局
**答案：** 实现响应式布局的核心方法包括使用CSS媒体查询（Media Queries）、弹性网格布局（Flexbox）、CSS Grid布局、相对单位（如百分比、em、rem、vw/vh）以及移动端优先的设计策略。此外，还可以借助现代前端框架（如Bootstrap、Tailwind CSS）提供的响应式工具类来快速构建适配多设备的页面。

###  localStorage 和 sessionStorage 有什么区别
**答案：** 
特性	             localStorage	         sessionStorage
生命周期	         持久化，手动清除	       会话级，关闭标签页清除
作用域	             同源所有标签页共享	       同源但每标签页独立
是否触发storage 事件	 是（跨标签页通知）	    否
典型用途	用户偏好、缓存数据	               表单临时数据、单次会话状态

###  事件委托
**答案：** 事件委托（Event Delegation）是一种利用事件冒泡机制，将子元素的事件监听器绑定到其父元素上的编程技巧。通过在父元素上监听事件，判断事件来源（即触发事件的具体子元素），从而统一处理多个子元素的同类事件，而不需要为每个子元素单独绑定事件监听器。

###  解释== 和 ===的区别，[0] == [0]和[0] === [0]的输出分别是？
**答案：** == 会在比较前尝试进行类型转换（称为“强制类型转换”或“隐式转换”），而 === 不会进行类型转换，直接比较值和类型。
数组是引用类型，即使两个数组内容相同，它们也是不同的对象，存储在不同的内存地址中。
当使用 == 或 === 比较两个数组时，比较的是它们的引用（即指向的内存地址），而不是它们的内容。
当使用 == 或 === 比较两个数组时，比较的是它们的引用（即指向的内存地址），而不是它们的内容。
因为 [0] == [0] 创建了两个独立的数组实例，它们的引用不同，所以无论是 == 还是 === 都返回 false。

== 运算符的类型转换规则复杂，例如：
null == undefined 返回 true
'0' == 0 返回 true（字符串转数字）
[] == false 返回 true（空数组转布尔为 false）
[0] == false 也返回 true（因为 [0] 转字符串是 "0"，再转数字是 0，0 == false）

###  关于原型链
**答案：** 原型链是JavaScript中实现对象继承的核心机制。每个对象都有一个内部属性[[Prototype]]，指向其原型对象，当访问一个对象的属性或方法时，如果该对象本身没有这个属性，就会沿着[[Prototype]]链向上查找，直到找到对应属性或查找到链的顶端（即Object.prototype）为止，最终未找到则返回undefined。这个逐级查找的结构就构成了原型链。

### 什么是闭包？闭包有什么作用？
**答案：** 闭包是指有权访问另一个函数作用域中变量的函数。简单说就是函数嵌套，内部函数可以访问外部函数的变量。闭包的作用包括：数据私有化、模块化开发、回调函数、函数柯里化等。比如计数器、防抖节流函数都利用了闭包的特性。

### 解释一下this的指向问题
**答案：** this的指向取决于函数的调用方式。普通函数中this指向调用者；箭头函数中this继承自外层作用域；对象方法中this指向该对象；构造函数中this指向新创建的实例；call/apply/bind可以改变this指向。在严格模式下，普通函数的this为undefined。

###  什么是防抖和节流？有什么区别？
**答案：** 防抖是在事件触发n秒后才执行，如果在这n秒内再次触发则重新计时。节流是每隔n秒执行一次，不管触发多少次。防抖适用于搜索框输入、按钮点击等场景；节流适用于滚动、鼠标移动等高频事件。防抖关注的是"最后一次"，节流关注的是"固定间隔"。

###  如何实现深拷贝？
**答案：** 深拷贝是创建一个完全独立的副本，包括所有嵌套对象。可以用JSON.parse(JSON.stringify())，但会丢失函数、undefined、Symbol等；也可以用递归遍历，处理各种数据类型；或者使用lodash的cloneDeep。手写的话需要考虑循环引用、各种数据类型、原型链等问题。

###  什么是事件冒泡和事件捕获？
**答案：** 事件冒泡是从目标元素向上传播到根元素，事件捕获是从根元素向下传播到目标元素。DOM事件流分为三个阶段：捕获阶段、目标阶段、冒泡阶段。可以用addEventListener的第三个参数控制，true为捕获，false为冒泡。事件委托就是利用冒泡机制。

###  解释一下Promise的原理
**答案：** Promise是异步编程的解决方案，有三种状态：pending、fulfilled、rejected。一旦状态改变就不会再变。Promise构造函数接收一个executor函数，该函数接收resolve和reject两个参数。Promise.then返回新的Promise，支持链式调用。Promise.all等待所有成功，Promise.race返回第一个结果。

###  什么是async/await？和Promise有什么区别？
**答案：** async/await是Promise的语法糖，让异步代码看起来像同步代码。async函数返回Promise，await等待Promise解决。相比Promise.then链式调用，async/await代码更清晰易读，错误处理更简单。但async/await本质上还是基于Promise实现的。

###  什么是模块化？CommonJS和ES6模块有什么区别？
**答案：** 模块化是将代码分割成独立模块，每个模块有自己的作用域。CommonJS是Node.js的模块系统，使用require/exports，同步加载；ES6模块使用import/export，异步加载，支持静态分析。CommonJS是运行时加载，ES6模块是编译时加载。ES6模块支持tree-shaking。

###  什么是垃圾回收机制？
**答案：** JavaScript的垃圾回收主要使用标记清除算法。定期从根对象开始标记所有可达对象，然后清除未标记的对象。还有引用计数法，但容易产生循环引用问题。现代浏览器还使用分代回收、增量回收等优化策略。闭包、全局变量、DOM引用等可能导致内存泄漏。

###  什么是JavaScript的严格模式？
**答案：** 严格模式是ES5引入的JavaScript运行模式，通过"use strict"指令启用。严格模式的特点包括：禁止使用未声明的变量、禁止删除变量或函数、禁止重复参数名、this在函数中为undefined、禁止八进制数字、禁止with语句等。严格模式提高了代码质量，减少了错误，为ES6+特性做准备。

###  什么是JavaScript的尾调用优化？
**答案：** 尾调用优化是函数式编程中的优化技术，当函数的最后一个操作是调用另一个函数时，可以重用当前函数的调用栈。尾调用优化可以避免栈溢出，提高递归性能。在JavaScript中，只有严格模式下才支持尾调用优化。实现尾调用优化需要满足：函数调用是最后一步、调用结果直接返回、没有额外的计算。

###  什么是JavaScript的WeakMap和WeakSet？
**答案：** WeakMap和WeakSet是ES6引入的弱引用集合。WeakMap是键值对集合，键必须是对象，值可以是任意类型；WeakSet是对象集合，只能存储对象。弱引用的特点：不影响垃圾回收、不可枚举、没有size属性、没有clear方法。WeakMap适用于：私有数据存储、缓存、DOM节点关联；WeakSet适用于：对象标记、去重。

###  什么是JavaScript的Symbol？
**答案：** Symbol是ES6引入的原始数据类型，表示唯一标识符。每个Symbol都是唯一的，即使描述相同也不相等。Symbol的特点：不可枚举、不可转换、可以作为对象属性键、可以定义私有属性。Symbol.for()创建全局Symbol，Symbol.keyFor()获取Symbol的key。Symbol适用于：私有属性、元编程、避免属性名冲突。

###  什么是JavaScript的迭代器？
**答案：** 迭代器是提供统一遍历接口的对象，实现了Iterator协议。迭代器必须有一个next()方法，返回{value, done}对象。可迭代对象实现了Symbol.iterator方法，返回迭代器。JavaScript内置的可迭代对象：数组、字符串、Map、Set、arguments、NodeList等。迭代器适用于：自定义遍历、惰性计算、无限序列。

###  什么是JavaScript的生成器？
**答案：** 生成器是特殊的函数，使用function*声明，通过yield暂停执行。生成器返回迭代器对象，可以控制函数执行流程。生成器的特点：惰性执行、状态保持、双向通信。生成器适用于：异步编程、状态机、数据流处理、协程。生成器可以解决回调地狱，实现更优雅的异步代码。

###  什么是JavaScript的Proxy？
**答案：** Proxy是ES6引入的元编程特性，用于创建对象的代理。Proxy可以拦截对象的操作，如属性访问、赋值、函数调用等。Proxy的handler对象定义了拦截器，如get、set、has、deleteProperty等。Proxy适用于：数据验证、日志记录、权限控制、响应式系统。Vue3的响应式系统就使用了Proxy。

###  什么是JavaScript的Reflect？
**答案：** Reflect是ES6引入的反射API，提供了操作对象的静态方法。Reflect的方法与Proxy的handler方法一一对应，如Reflect.get、Reflect.set、Reflect.has等。Reflect的特点：返回值更明确、操作更安全、与Proxy配合使用。Reflect适用于：元编程、代理实现、对象操作标准化。

###  JavaScript的模块循环依赖？
**答案：** 模块循环依赖是指模块A依赖模块B，模块B又依赖模块A的情况。循环依赖可能导致：未定义值、执行顺序问题、模块加载失败。解决方法包括：重构代码结构、使用动态导入、延迟加载、依赖注入。ES6模块支持循环依赖，但需要注意执行时机和变量提升。

###  什么是JavaScript的内存泄漏？
**答案：** 内存泄漏是指程序不再使用的内存没有被垃圾回收器回收。常见的内存泄漏原因：全局变量、闭包引用、DOM引用、事件监听器、定时器、缓存对象。解决方法包括：及时清理引用、使用WeakMap/WeakSet、移除事件监听器、清理定时器、避免循环引用。内存泄漏会导致性能下降、程序崩溃。

###  JavaScript的性能优化？
**答案：** JavaScript性能优化包括：减少DOM操作、使用事件委托、避免全局变量、合理使用闭包、优化循环、使用节流防抖、代码分割、懒加载、缓存计算结果、使用Web Workers。性能优化需要结合具体场景，使用性能分析工具定位瓶颈。现代浏览器提供了很多优化特性，如V8引擎的优化、硬件加速等。

###  如何实现一个防抖函数？
**答案：** 防抖函数是在事件触发n秒后才执行，如果在这n秒内再次触发则重新计时。实现方式：使用setTimeout延迟执行，每次触发时清除之前的定时器。防抖适用于搜索框输入、按钮点击等场景。防抖可以避免频繁触发，提高性能。

###  解释一下JavaScript中的事件循环机制
**答案：** JavaScript事件循环是处理异步操作的核心机制。执行顺序：同步代码 → 微任务队列 → 宏任务队列。微任务包括：Promise.then、queueMicrotask、process.nextTick。宏任务包括：setTimeout、setInterval、I/O操作。事件循环保证了JavaScript的单线程特性，通过任务队列实现异步操作。

###  如何判断一个变量是数组？
**答案：** 判断数组的方法：Array.isArray()、Object.prototype.toString.call()、instanceof Array。Array.isArray()是最推荐的方法，ES5引入，兼容性好。Object.prototype.toString.call()可以判断所有类型。instanceof可能被原型链影响。不同方法有不同的适用场景和兼容性。

###  请实现一个深拷贝函数
**答案：** 深拷贝需要递归遍历对象的所有属性，处理各种数据类型。需要考虑：基本类型、数组、对象、函数、Date、RegExp、循环引用等。可以使用JSON.parse(JSON.stringify())，但会丢失函数、undefined、Symbol等。手写需要考虑更多边界情况，如原型链、不可枚举属性等。

###  JavaScript中的this指向问题
**答案：** this的指向取决于函数的调用方式。普通函数中this指向调用者；箭头函数中this继承自外层作用域；对象方法中this指向该对象；构造函数中this指向新创建的实例；call/apply/bind可以改变this指向。在严格模式下，普通函数的this为undefined。箭头函数没有自己的this，会继承外层作用域的this。

###  如何实现一个Promise？
**答案：** Promise是异步编程的解决方案，有三种状态：pending、fulfilled、rejected。实现需要：状态管理、then方法、catch方法、finally方法、静态方法all、race等。Promise构造函数接收executor函数，该函数接收resolve和reject参数。then方法返回新的Promise，支持链式调用。Promise需要处理异步状态变化和回调函数执行。

###  解释一下JavaScript中的闭包
**答案：** 闭包是指有权访问另一个函数作用域中变量的函数。闭包的形成需要：函数嵌套、内部函数引用外部函数变量、内部函数被返回或传递。闭包的作用：数据私有化、模块化开发、回调函数、函数柯里化。闭包可能导致内存泄漏，需要注意及时清理引用。

###  如何实现一个节流函数？
**答案：** 节流函数是每隔n秒执行一次，不管触发多少次。实现方式：使用时间戳或定时器控制执行频率。时间戳方式：记录上次执行时间，当前时间与上次时间差大于间隔时执行。定时器方式：设置定时器，执行后清除定时器。节流适用于滚动、鼠标移动等高频事件。

###  请解释一下JavaScript中的原型链
**答案：** 原型链是JavaScript实现继承的机制。每个对象都有一个内部属性[[Prototype]]，指向其原型对象。当访问对象属性时，会先在自身查找，找不到就沿着原型链向上查找，直到找到或到达链的顶端。原型链的顶端是Object.prototype，其[[Prototype]]为null。原型链实现了属性和方法的继承。
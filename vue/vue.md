Vue2和Vue3的区别  
**答案：** Vue2和Vue3的主要区别体现在响应式系统、Composition API、性能优化、TypeScript支持、组件语法等多个方面。Vue3采用了基于Proxy的响应式机制，引入了Composition API以更好地组织逻辑代码，提升了性能并原生支持TypeScript

为什么要设计箭头函数  
**答案：** 箭头函数是ES6（ECMAScript 2015）引入的一种更简洁的函数语法，其主要设计目的是为了简化函数的书写方式，同时解决传统函数中this绑定的复杂性问题。箭头函数没有自己的this、arguments、super或new.target，它会从外层作用域继承this，这使得它在回调函数、事件处理和函数式编程中更加直观和安全。

移动端适配  
**答案：**移动端适配是指在不同尺寸、分辨率和设备像素比（DPR）的移动设备，常见的适配方案包括使用弹性布局（如百分比布局、flexbox）、rem/vw单位、媒体查询、响应式设计框架（如Bootstrap）、以及移动端UI框架（如Vant、Element Plus的移动端组件）等。

为什么promise可以一直.then  
**答案：**Promise 可以一直 .then 是因为每次调用 .then 方法都会返回一个新的 Promise 对象，这个新 Promise 能够链式地接收上一个 .then 中回调函数的返回值，并根据该返回值决定自身的状态（fulfilled 或 rejected），从而实现无限链式调用。

webpack和vite  
**答案：** 目前在实际项目中，Webpack 的使用仍然更为广泛，尤其是在大型企业和已有的生产项目中。但 Vite 正在快速增长，尤其在新项目、中小型项目和 Vue/React 社区中越来越受欢迎。从趋势上看，Vite 是未来前端构建工具的重要方向。
Vite 相比 Webpack 的主要优点包括：基于原生 ES 模块的开发服务器实现快速冷启动、按需编译、热更新更快；生产构建使用 Rollup，输出更优的静态资源；支持现代浏览器原生特性，减少打包负担。缺点包括：对旧浏览器兼容性支持较弱、生态系统相对较小、在复杂项目配置上不如 Webpack 成熟。
# vue2

# vue3
为什么Vue3去掉了Vue构造函数  
**正确答案：** Vue3 去掉 Vue 构造函数的主要原因是引入了基于 ES6 模块的函数式 API 设计，采用 createApp 工厂函数替代全局构造函数，提升了模块化、可 tree-shaking 支持，并更好地支持 TypeScript 和组合式 API（Composition API）。
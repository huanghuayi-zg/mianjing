###  CSS盒模型  
**答案：** CSS盒模型是用于布局网页元素的基础模型，每个HTML元素都被视为一个矩形盒子，这个盒子由四个部分组成：内容（content）、内边距（padding）、边框（border）和外边距（margin）。盒模型决定了元素在页面中所占的空间大小以及与其他元素的间距关系。CSS中有两种盒模型：标准盒模型（content-box）和IE盒模型（border-box）。

###  CSS样式如何实现垂直水平居中  
**答案：** 常见的包括使用 Flexbox、绝对定位 + transform、绝对定位 + margin auto、Grid 布局
Flexbox：
```
.container {
    display: flex;
    justify-content: center;  /* 水平居中 */
    align-items: center;      /* 垂直居中 */
    width: 100vw;
    height: 100vh;
}
```
绝对定位 + transform：
```
.container {
    position: relative;
    width: 100vw;
    height: 100vh;
}
.item {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%); /* 相对于自身宽高偏移一半 */
}
```

###  布局常用方式，flex和grid布局  
**答案：** Flex布局（Flexible Box Layout）

核心思想：为容器提供一种更有效的方式来分配空间和对齐子元素，尤其适合动态尺寸或未知尺寸的项目。

适用场景：一维布局，如导航栏、水平/垂直居中、等高列、空间均匀分布等。

基本结构：

容器（flex container）：设置 display: flex 或 display: inline-flex
项目（flex items）：容器的直接子元素
关键属性：

容器属性：
flex-direction：主轴方向（row | row-reverse | column | column-reverse）
flex-wrap：是否换行（nowrap | wrap | wrap-reverse）
justify-content：主轴对齐方式（flex-start, center, space-between 等）
align-items：交叉轴对齐方式（flex-start, center, stretch 等）
align-content：多行时行之间的对齐方式
项目属性：
flex-grow：项目放大比例（默认0）
flex-shrink：项目缩小比例（默认1）
flex-basis：项目在分配多余空间前的初始大小
flex：简写属性（如 flex: 1 等价于 flex: 1 1 0%）
order：项目的排列顺序
align-self：单个项目在交叉轴上的对齐方式

Grid布局（CSS Grid Layout）

核心思想：将页面划分为行和列，形成一个二维网格系统，允许精确控制元素的位置和大小。

适用场景：复杂二维布局，如网页整体结构（头部、侧边栏、主内容区、页脚）、卡片布局、模态框网格等。

基本结构：

容器：设置 display: grid 或 display: inline-grid
网格线（grid lines）、网格轨道（grid tracks）、网格单元（grid cells）、网格区域（grid areas）
关键属性：

容器属性：
grid-template-columns：定义列的宽度（如 1fr 2fr 100px）
grid-template-rows：定义行的高度
grid-template-areas：用命名区域定义布局
gap：行与列之间的间距（row-gap, column-gap 的简写）
justify-items / align-items：项目在单元格内的对齐方式
justify-content / align-content：整个网格在容器中的对齐方式
grid-auto-flow：自动放置未指定位置的项目（row | column | dense）
项目属性：
grid-column-start / grid-column-end：项目跨越的列
grid-row-start / grid-row-end：项目跨越的行
grid-column / grid-row：简写形式
grid-area：指定项目所在的区域名称，或简写行列范围


盒模型结构：

content：元素的实际内容区域，如文本或图像。
padding：内容与边框之间的空间，背景色会延伸到padding区域。
border：围绕内容和padding的边框线。
margin：元素与其他元素之间的空白区域，不包含背景色。 在标准盒模型（content-box）下，元素的总宽度 = width + padding-left + padding-right + border-left + border-right + margin-left + margin-right。其中width仅指content的宽度。
box-sizing属性：

content-box：默认值。此时设置的width和height只应用于content区域，padding和border会额外增加元素的实际占用空间。
border-box：此时设置的width和height包含了content、padding和border。即width = content + padding + border。这意味着即使添加padding或border，元素的总占据宽度也不会超出设定的width值，margin仍然独立计算。

###  CSS或JS动画
**答案：** CSS Transition：基于属性值的变化，在两个状态之间平滑过渡。它依赖于浏览器对特定可动画属性（如opacity、transform、color等）的插值计算。
CSS Animation：通过@keyframes定义关键帧，结合animation属性控制播放。支持更复杂的动画序列。
属性如animation-name、animation-duration、animation-timing-function（贝塞尔曲线）、animation-iteration-count等。

###  CSS选择器有哪些类型？
**答案：** CSS选择器是用于选择HTML元素的模式。类型包括：元素选择器（div）、类选择器（.class）、ID选择器（#id）、属性选择器（[attr]）、伪类选择器（:hover）、伪元素选择器（::before）、后代选择器（div p）、子选择器（div > p）、相邻兄弟选择器（div + p）、通用选择器（*）等。

###  CSS优先级？
**答案：** CSS优先级决定哪个样式规则会被应用。优先级计算：内联样式（1000）> ID选择器（100）> 类选择器（10）> 元素选择器（1）。!important声明具有最高优先级。优先级相同时，后定义的规则覆盖先定义的规则。

###  什么是CSS的浮动？有什么问题？
**答案：** CSS浮动是让元素脱离文档流，向左或向右浮动的布局方式。浮动元素会脱离文档流，可能导致父元素高度塌陷、文字环绕等问题。解决方法包括：清除浮动（clear）、使用overflow:hidden、使用伪元素清除浮动、使用flexbox或grid布局替代。

###  什么是CSS的定位？有哪些类型？
**答案：** CSS定位是控制元素位置的方式。定位类型包括：static（默认）、relative（相对定位）、absolute（绝对定位）、fixed（固定定位）、sticky（粘性定位）。relative相对于自身位置定位，absolute相对于最近的定位父元素定位，fixed相对于视口定位，sticky在滚动时粘性定位。

###  什么是CSS的媒体查询？如何使用？
**答案：** CSS媒体查询是响应式设计的基础，根据设备特性应用不同样式。语法：@media (条件) { 样式 }。常用条件：max-width、min-width、orientation、device-pixel-ratio等。媒体查询适用于：响应式布局、打印样式、高分辨率屏幕适配等。

###  什么是CSS的容器查询？如何使用？
**答案：** CSS容器查询是响应容器尺寸变化的新特性，类似于媒体查询但基于容器而非视口。语法：@container (条件) { 样式 }。容器查询需要设置container-type属性。容器查询适用于：组件级响应式设计、卡片布局、侧边栏等场景。目前浏览器支持有限，需要polyfill。

###  如何实现一个三栏布局？
**答案：** 三栏布局可以使用Flexbox、Grid、Float等方式实现。Flexbox方式：设置display: flex，左右栏固定宽度，中间栏flex: 1。Grid方式：使用grid-template-columns定义三列，grid-template-areas定义区域。Float方式：左右栏浮动，中间栏设置margin。不同方式有不同的兼容性和适用场景。

###  CSS中的BFC是什么？如何触发？
**答案：** BFC（块级格式化上下文）是页面中的一块渲染区域，内部元素的布局不会影响外部元素。触发BFC的条件：根元素、float不为none、position为absolute或fixed、display为inline-block、overflow不为visible、display为flex或grid等。BFC可以解决margin重叠、清除浮动等问题。

###  如何实现一个响应式布局？
**答案：** 响应式布局通过媒体查询、弹性布局、相对单位等技术实现。媒体查询：@media (max-width: 768px) { 样式 }。弹性布局：使用Flexbox或Grid布局。相对单位：使用百分比、em、rem、vw、vh等。响应式设计需要考虑：断点设置、移动端优先、图片适配、字体缩放等。

###  CSS中的层叠上下文是什么？
**答案：** CSS层叠上下文是决定元素层叠顺序的上下文。创建层叠上下文的条件：position不为static且z-index不为auto、opacity小于1、transform不为none、filter不为none、will-change指定特定属性等。层叠上下文的特点：内部元素不会影响外部元素的层叠顺序、z-index只在当前上下文内有效。

###  如何实现一个居中的布局？
**答案：** 居中布局可以使用多种方式实现。水平居中：text-align: center（行内元素）、margin: 0 auto（块级元素）、justify-content: center（Flexbox）。垂直居中：line-height等于height（单行文本）、display: flex + align-items: center（Flexbox）、position: absolute + transform（绝对定位）。不同方式有不同的适用场景。

###  CSS中的动画如何实现？
**答案：** CSS动画可以通过transition和animation实现。transition：基于属性值变化，在两个状态之间平滑过渡。animation：通过@keyframes定义关键帧，结合animation属性控制播放。动画属性包括：duration、timing-function、delay、iteration-count、direction、fill-mode等。动画可以创建丰富的视觉效果。

###  如何实现一个网格布局？
**答案：** 网格布局使用CSS Grid实现。设置display: grid，使用grid-template-columns定义列，grid-template-rows定义行。可以使用grid-template-areas定义区域，使用grid-gap设置间距。网格布局适用于：复杂布局、响应式设计、卡片布局等。网格布局提供了强大的二维布局能力。
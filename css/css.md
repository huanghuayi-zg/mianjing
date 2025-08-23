CSS盒模型  
**答案：** CSS盒模型是用于布局网页元素的基础模型，每个HTML元素都被视为一个矩形盒子，这个盒子由四个部分组成：内容（content）、内边距（padding）、边框（border）和外边距（margin）。盒模型决定了元素在页面中所占的空间大小以及与其他元素的间距关系。CSS中有两种盒模型：标准盒模型（content-box）和IE盒模型（border-box）。

CSS样式如何实现垂直水平居中  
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
## 目录
### 缘起 
前端项目 - 需要制作一个动画，用来动态展示最新加入的的用户

![page-1-](https://user-images.githubusercontent.com/10766546/53630230-906fc000-3c4a-11e9-844d-f7cca165c160.png)

### 方案一 - CSS3实现

#### 实现思路：
![blog-2](https://user-images.githubusercontent.com/10766546/52911168-42b69780-32db-11e9-9759-2fe8726f0739.jpg)

1. 设置一个容器元素，`position`属性为`relative`
2. 创建弹幕元素，`position`属性为`absolute`
3. 在一个范围之内，随机生成元素的`top`值
4. 在一个范围之内，随机生成动画的执行时间，让弹幕有快有慢
5. 修改弹幕元素的 `transform` 或者 `left` 属性，来启动动画，动画执行结束时，会将弹幕元素自身属性重置
6. 每隔1500毫秒去唤醒下一次动画

***

#### 重绘与回流

![v2-b2b7c07bd7f5af231cdeaa0c3804a686_1200x500](https://user-images.githubusercontent.com/10766546/52911235-16e7e180-32dc-11e9-8e3d-3e07f7938496.jpg)

**回流** 当Render Tree中部分或全部元素的尺寸、结构、或某些属性发生改变时，浏览器重新渲染部分或全部文档的过程称为回流。

**重绘** 当一个元素的外观的可见性visibility发生改变的时候，重绘(repaint)也随之发生，但是不影响布局。

top/left是布局类的样式，这个样式的变化会导致重排（reflow/relayout），所谓重排即指对这些节点以及受这些节点影响的其它节点，进行CSS计算->布局->重绘过程，这个过程的前2步是消耗大量资源的

translate是一个绘制样式（这名词我瞎编的），这个样式的变化会导致重绘（repaint），即在屏幕上重新画一下，不会进行CSS计算和布局这2个性能大户，所以我们认为translate性能上要明显好于top/left

translate3D传说因为走的是3D，所以能得到更完整的GPU加速的支持，在GPU中还有贴图缓存等手段帮你优化性能，所以更快

![blog-4](https://user-images.githubusercontent.com/10766546/53630108-45ee4380-3c4a-11e9-9a32-a7b67e23dc31.png)

结论，最好使用 translate 属性来代替 left 属性
。而且，目前市面上的浏览器对于 CSS3 2D Transforms 的支持是 	92.77%。CSS3 3D Transforms 的支持是 89.84%。包含了主流手机浏览器，可以放心使用

https://caniuse.com/#search=translate

#### 结合 **CSSTransition**

**CSSTransition** 是一个为了方便使用 CSS 的 transitions 和 animations 属性来实现动画的React组件。

**CSSTransition**的原理是，通过切换in的属性来为组件添加appear，enter以及exit过渡的阶段，并在每个状态结束的时候，添加 done 的类名来保持动画的状态。

当in = true时，将获得`example-enter`CSS类，

所以，在开始的时候，需要给每个元素设置一个初始的位置

```
transform: translate3d(${this.state.containerWidth}px,0,0)
```

只需要在 `example-enter-done` 来设置，每个元素的结束位置。

```
// wrong 会很卡（笑哭）
transform: translate3d(-100%, 0, 0) !important;

// right 假设这个元素的最大宽度为200px
transform: translate3d(-200px, 0, 0) !important;
```

#### 需要优化的地方

- 需要在 `example-exit` , `example-exit-done` 来设置 `display: none`，然后每个动画的时长不超过5s，所以，在每个动画开始5s之后，需要修改 in 的值，置为false，来触发动画 exit 的状态，隐藏元素。
- Page Visibility，当用户最小化窗口或切换到另一个选项卡时，需要暂停动画，等到用户切换回这个页面的时候，再恢复动画。 


### 方案二 - JS实现

#### 实现思路

同上，不过现在是通过js修改元素的内嵌样式 `transform`来实现元素的移动。如果该元素还在屏幕内，则递归调用`requestAnimationFrame()` 来更新元素的下一帧动画。如果该元素已经完全移出屏幕，就重置该元素样式，准备下一次动画。

#### 优化

##### requestAnimationFrame()

requestAnimationFrame接受一个动画执行函数作为参数，这个函数的作用是仅执行一帧动画的渲染，并根据条件判断是否结束，如果动画没有结束，则继续调用requestAnimationFrame并将自身作为参数传入。从示例来看，得到了效果平滑流畅的动画，这样就巧妙地避开了每一帧动画渲染的时间间隔问题。

使用 requestAnimationFrame 就是让浏览器流畅的执行动画效果。可以将其理解为专门用来实现动画效果的api，通过这个api,可以告诉浏览器某个JavaScript代码要执行动画，浏览器收到通知后，则会运行这些代码的时候进行优化，实现流畅的效果，而不再需要开发人员烦心刷新频率的问题了。

### 方案三 - Canvas实现

#### 实现思路

Canvas是HTML5新增的组件，它就像一块幕布，可以用JavaScript在上面绘制各种图表、动画等。

同上，不过是使用Canvas在幕布上面画出弹幕，并调用相关的动画API来移动元素。如果该元素还在屏幕内，就继续下一帧动画。如果该元素已经完全移出屏幕，就重置该元素样式，准备下一次动画。

但是，直接使用 Canvas 的API来完成会比较麻烦，需要看一下有没有什么好用的第三方库


#### konva with React

> react-canvas 不支持 react 16.x 所以在这里先放弃了

Konva是一个基于 Canvas 开发的 2d JavaScript框架库, Konva 可以实现高性能动画, 过渡, 节点嵌套, 局部操作, 滤镜, 缓存, 事件等功能, 不仅仅适用于桌面与移动开发, 还有更为广泛的应用。

Konva 官方已经支持了 React 框架，极大的降低了程序的复杂性，可以放心使用。

##### 使用 Konva 的 API 画出来一条弹幕

一切都是从一个包含了一系列用户的图层`Konva.Layer`，和舞台对象`Konva.Stage`开始的。这里只需要一个图层，大致结构层次如图：


![stage](https://user-images.githubusercontent.com/10766546/52911268-64644e80-32dc-11e9-83f8-c621c373bdfb.png)


##### Konva 动画

要使用Konva创建自定义动画，我们可以使用Konva.Animation构造函数, 这个函数接受两个参数，包括一个必需的动画函数和
一个可选的图层或图层数组，通过参数指定的图层将随每个动画帧更新。 动画函数中传递了一个frame对象，它拥有一个time属性，表示
动画已经运行的毫秒数， 一个timeDiff属性, 表示自最后一帧以来经过的毫秒数，以及一个frameRate属性，表示每秒显示的帧数。

动画函数中不需要重绘舞台或图层，因为Konva的动画引擎将智能地为我们处理。
动画函数中只需要包含在动画中要更新的节点属性，例如position, rotation, scale, width, height, radius, colors等。
一旦动画被创建，我们可以随时使用start()方法启动它。

这里只需要设定一个定时器，每隔 1500 毫秒根据下一个弹幕元素来创建新的动画，在动画函数里面修改元素的 `X` 值，并在弹幕移除屏幕时，关闭动画即可。

### css, js, canvas 性能对比

![- 001](https://user-images.githubusercontent.com/10766546/52911287-a5f4f980-32dc-11e9-9090-4aa133e8c6c8.jpeg)


### 参考链接

前端实现弹幕效果的方法总结(包含css3和canvas的实现方式)：https://segmentfault.com/a/1190000015582928

JS弹幕实现：https://www.bestvist.com/p/35

Konva：https://www.konvajs.com

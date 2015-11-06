# CHIscene 帧控制

## 使用前提

### 对库的依赖

因为我是使用jQuery的，所以肯定要包含jQuery，里边的easing函数，我是写了jQeury.easing的全部字的，但是可以不使用它，只使用默认的`swing`或`linear`。当然，想要创建更复杂的效果，可以包入jQuery.easing，并使用里边的easing函数。大家也可以自行引入jQuery.transit，并将其改写成使用CSS3转换效果的过渡效果。

### 使用本功能的基础

1. 要掌握CHIscene，必须熟练使用jQuery  
2. 请仔细阅读本文，因为CHIscene的写法有一定的规则要求
3. CHIscene可以配合CHIanimate或CHIstage一起使用，也可以单独使用（制作单独的播放效果）

> CHIscene没有对固有的库进行任何的扩充，除了在`window`对象上加了CHIscene以方便使用  
> 默认的，一个CHIscene对象的父级元素，被默认成CHIstage，如果使用CHIstage配合CHIscene的话，请使用一个舞台容器，包裹各个场景  

## 使用方法

### 创建一个场景

```javascript
var s=CHIscene(sJQcontainer, oOptions);
```
其中，参数的说明：  

1. `sJQcontainer`：是场景的JQ选择器字符串，当然也可以直接是一个JQ对象，此参数对应的对象必须只能是唯一一个对象，不然我也不知道会发生什么事情。容器会被包裹后或自己执行移动效果，所以最好是`position:relative/absolute`的样式的  
2. `oOptions`：是一个`{attr:value}`对象，可以使用的属性有
**inWay及outWay**：场景入场时的效果，可以使用如下关键字或省略  

> `*`代表的是`left``right``top``bottom`中的任意一个
> `fold-*`，单向收缩/展开效果，通过增减帧的尺寸达到  
> `slide-*`，滑入测出效果，通过增减帧的定位属性达到  
> `toggle-*`，滑动一半再滑回来，两个相反的`toggle`配合就会像抽走一张，拿出下一张的样子  
> `fade`，原位淡入淡出效果  
> `shrink`，向中心缩小或由中心扩张  
> `static`，帧直接出现在屏幕的位置上，比较适合与`fade`或`shrink`配合，作为入场方式  


**inEasing及outEasing**：场景出场时的效果

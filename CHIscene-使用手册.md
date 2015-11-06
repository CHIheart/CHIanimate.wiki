# CHIscene 帧控制

## 使用前提

### 对库的依赖

因为我是使用jQuery的，所以肯定要包含jQuery，里边的easing函数，我是写了jQeury.easing的全部字的，但是可以不使用它，只使用默认的`swing`或`linear`。当然，想要创建更复杂的效果，可以包入jQuery.easing，并使用里边的easing函数。大家也可以自行引入jQuery.transit，并将其改写成使用CSS3转换效果的过渡效果。

### 使用本功能的基础

1. 要掌握CHIscene，必须熟练使用jQuery  
2. 请仔细阅读本文，因为CHIscene的写法有一定的规则要求
3. CHIscene可以配合[CHIanimate](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-0.%E6%A6%82%E8%A6%81%E6%89%8B%E5%86%8C)或[CHIstage](https://github.com/CHIheart/CHIanimate/wiki/CHIstage-%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)一起使用，也可以单独使用（制作单独的播放效果）

> CHIscene没有对固有的库进行任何的扩充，除了在`window`对象上加了CHIscene以方便使用  
> 默认的，一个CHIscene对象的父级元素，被默认成CHIstage，如果使用[CHIstage](https://github.com/CHIheart/CHIanimate/wiki/CHIstage-%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)配合CHIscene的话，请使用一个舞台容器，包裹各个场景  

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

**inEasing及outEasing**：场景出场时的效果，可以使用的关键字请参照jQuery.easing插件  

### 场景对象的一般方法

1. `.set()`：设置场景的参数，可以使用`{attr:value}`形式，也可以使用双参`(attr,value)`形式，可供设置的参数就是`inWay``inEasing``outWay``outEasing``duration``time(duration的别名)`，还可以使用`in`及`out`，值为`"way,easing"`的形式  
2. `.runin()`及`.runout()`：场景入场或出场  
3. `.show()`及`.hide()`：显示或隐藏场景  
4. `.on()`及`.off()`：脱离或加入舞台（即使没有使用CHIstage，也可以将场景从其父元素中暂时移除）  

## 场景对象的控制方法（极其重点）

### 概念及流程

**场景**，其实就是一个容器对象，它里边可以只是单纯的一些内容，也可以是一大串由[CHIanimate](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-0.%E6%A6%82%E8%A6%81%E6%89%8B%E5%86%8C)链接成的动画对象，场景可以置于舞台（CHIstage生成的对象）中，也可以只是一个单独的场景  
**舞台**，是场景的直接父容器，可以由[CHIstage](https://github.com/CHIheart/CHIanimate/wiki/CHIstage-%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)来定义，也可以只是一个单纯的容器，它包含了若干个场景，并可以控制场景的流程  

场景的运作流程一般为：  

1. 文档开始时，会执行`scene.init()`方法，对场景进行初始化  
2. 舞台第一场景，会自动执行`scene.ready()`方法及`scene.start()`方法，使第一场景准备并启动（详细的内容请参照CHIstage使用手册）  
3. 每切换一次场景，都可能会进行以下的过程：上一帧的停止`scene.stop()`，上一帧的复位`scene.reset()`，下一帧的准备`scene.ready()`，下一帧的开始`scene.start()`  
4. **但必做的过程一定有：上一帧的出场`scene.runout()`及下一帧的入场`scene.runin()`**  

### 各动作方法

1. `.init()`：初始化动作，只会执行一次，各个帧中内容的初始过程，一般都是直接行为，不是动画过渡行为  
2. `.ready()`：准备动作，是要入场的帧在入场之前的准备过程，一般都是直接行为，不是动画过渡行为  
3. `.runin()`：入场动作，就是本帧作为下一帧的入场过程，使用此帧的`inWay`及`inEasing`参数控制  
4. `.start()`：开始动作，入场之后的播放过程，可以是静态的，也可以使用CHIanimate放一串动画进去  
5. `.stop()`：停止动作，一般情况下由播放下一帧或停止按钮来触发，一般都是直接行为，当然也可以是动画过渡行为
6. `.over()`：终结动作，一般情况下，在`.stop()`之后，执行的结束动作，像`.start()`一样
6. `.reset()`：复位动作，**停止的帧**回复成准备动作完成时的过程，可以是直接行为或动画过渡  
7. `.runout()`：出场动作，就是本帧作为上一帧的出场过程，使用此帧的`outWay`及`outEasing`参数控制  

### 各动作的写法  

大家查看源代码中，一定都发现，各个动作，除`.runin()`及`.runout()`之外，都只是一个空壳，像下边这样  

```javascript
oResult.init = function(fCallback) {
    if ($.isFunction(fCallback)) fCallback();
}
```

因为正常情况下（比如要结合[CHIanimate](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-0.%E6%A6%82%E8%A6%81%E6%89%8B%E5%86%8C)及CHIstage时）各个动作是要在生成对象之后重新编写的，但这个格式一定要注意：就是那个回调函数参数`fCallback`，在自定义各动作的时候，一定要带上这个参数，而且你的动作代码块中，必须有一个**肯定会执行到的位置**放这个参数，这里需要简单介绍一下CHIstage控制各场景的流程：  

1. 首先创建一个[CHIstage](https://github.com/CHIheart/CHIanimate/wiki/CHIstage-%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)，它的参数“容器选择器”，必须是各个场景（CHIscene对象）的父容器，各场景为同级元素，都是舞台（CHIstage对象）的直接子级  
2. 逐一创建各帧，并将它们推入舞台中（使用stage.push(scene)方法）  
3. 手动或自动启动舞台，舞台会初始化各帧，并自动执行舞台第一帧的`.ready()`及`.start()`方法  
4. 舞台可以自动播放，或手动控制播放，切换下一帧的过程可能是  

+ 当上一帧的`bStopBeforeOut=true`时，上一帧会先执行`.stop()`方法；如果为`false`会直接忽略下一条  
+ 在上一条的基础上，当上一帧的`bOverBeforeOut=true`时，上一帧会在`.stop()`完成之后执行`.over()`方法；此处也可以换用`bResetBeforeOut=true`时，执行`.reset()`来替换`.over()`方法，但一般情况下，建议区分为：`.over()`方法为出场前的结束动作，`.reset()`为手动触发**重播**行为之前的复位动作  
+ 当下一帧的`bSaveAfterOut=true`时，由于它之前出场会临时退场（执行`.off()`方法），所以会先执行`.on()`方法上场  
+ 当下一帧的`bReadyBeforeIn=true`时，下一帧会执行`.ready()`方法  
+ 上一帧执行`.runout()`出场，下一帧执行`.runin()`入场
+ 当上一帧的`bSaveAfterOut=true`时，它会执行`.off()`方法临时退场  
+ 当上一帧的`bStartAfterIn=true`时，它会在入场完成后，自动执行`.start()`方法； 如果入场帧的`bStartOnce=true`时，它仅会在第一次入场后执行一次`.start()`，之后再入场就不会再执行`.start()`了  

如果这一段看着很迷糊，那么请去查看CHIstage使用手册，上边有一张图解来说明这个流程
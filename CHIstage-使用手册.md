# CHIstage 舞台

## 基本说明

### 功能用途

我写它是用来将包含了一大堆CHIanimate动作的一堆CHIscene组合起来，并控制播放的，所以结构上是“舞台--场景--动作”，一个舞台上有若干场景，一个场景包含若干动作，这样就可以简单的编写出像影片播放的那种复杂效果了。  

### 其它库的依赖

很遗憾的是，因为我更早写过[CHImovie](https://github.com/CHIheart/CHIanimate/wiki/CHImovie-%E6%9C%89%E7%95%8C%E5%88%86%E9%A1%B5%E6%BB%9A%E5%8A%A8%E6%95%88%E6%9E%9C)效果，所以CHIstage就没改写成可以单独控制子元素播放的那种形式，所以它的源代码很短，而且它不可以像[CHIanimate](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-0.%E6%A6%82%E8%A6%81%E6%89%8B%E5%86%8C)或[CHIscene](https://github.com/CHIheart/CHIanimate/wiki/CHIscene-%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)那样，单独来完成一件事情。所以CHIstage至少需要CHIscene来配合，完成逐帧效果（但如果那样的话，还不如直接使用CHImovie还比较简单）。  

CHIstage依然是依赖jQuery的，如果你想使用鼠标的滚轮来控制播放的话，还需要jQuery.mousewheel插件，来使JQ支持滚轮，当然也要考虑到CHIanimate及CHIscene对jQuery.easing的依赖  

  
## 使用说明

### 创建一个舞台
```javascript
var stage=CHIstage();
```

就酱紫，没有任何参数，因为规则就是各个CHIscene对象是同级的，它们的父级就是CHIstage本人，所以不要参数…… 舞台对象也没有任何配置参数，只有以下的一些方法  

### 对象方法

1. `.push(scene)`及`.pull(scene)`：就是将创建好的CHIscene对象推入或拉出舞台中  
2. `.init()`：初始化舞台，因为是要建立舞台，然后`push`帧全部完成之后，才要初始化，所以舞台的初始化是需要手动触发的  
3. `.start()`：舞台开始播放，有的时候舞台需要按条件开始播放，所以这个也是手动触发的，如果舞台还没初始化的话，在触发播放时会自动执行初始化过程，所以如果你想入帧之后直接播放，就可以只写`.start()`方法，不写`.init()`方法；如果你想要在外边加一个什么按钮之类的来触发它播放，就在入帧完成之后，先写`.init()`方法，再在想要的触发行为中写`.start()`方法  
4. `.next()`及`.prev()`：就是播放上一帧或下一帧，很方便地写在其它事件的处理函数中，来控制播放  
5. `.play(index)`：就是指定播放某一帧，当然参数`index`必须是`0~scenes.length-1`之间的数字，大于的话，会被`%=`运算一下  
6. `.wheel(bool)`：启用或禁用鼠标滚轮控制播放，首先启用的时候必须要引入jQuery.mousewheel插件，其实，这个滚轮控制是在`document`上注册的事件，如果你想在某些位置禁止的话，请在对应位置对应事件的处理函数中，使用`event.stopPropagation()`方法，来禁止事件冒泡  
7. `.key(bool)`：启用或禁用键盘控制播放，也是注册在`document`上的事件，目前我只写了前后播放，没有写指定帧播放（感觉没什么必要），键盘上的`<``[``PageUp``←``↑`就是向前播放，相当于`.prev()`方法；而对应地`>``]``PageDown``↓``→`就是向后播放，相当于`.next()`方法  


> 本舞台的播放是会卡住的，也就是在某一次入场出场动作进行时，是禁止再次指定播放的，必须在入场出场完成之后，才可以再次控制播放，以免出现混乱  

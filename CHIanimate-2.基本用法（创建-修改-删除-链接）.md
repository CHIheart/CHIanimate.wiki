0. [概要手册](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-0.%E6%A6%82%E8%A6%81%E6%89%8B%E5%86%8C)
1. [准备工作](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-1.%E4%BD%BF%E7%94%A8%E4%B9%8B%E5%89%8D%E7%9A%84%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C)
2. **基本用法**
3. [组动画](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-3.%E7%BB%84%E5%8A%A8%E7%94%BB%EF%BC%88%E4%BD%BF%E7%94%A8function%E4%BD%9C%E4%B8%BA%E5%80%BC%EF%BC%89)
4. [动画树](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-4.%E5%8A%A8%E7%94%BB%E6%A0%91%EF%BC%88%E5%B0%86%E5%8A%A8%E7%94%BB%E9%93%BE%E8%B5%B7%E6%9D%A5%EF%BC%89)
5. [计数器事件](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-5.%E4%BA%8B%E4%BB%B6%EF%BC%88%E5%BE%AA%E7%8E%AF%E5%8A%A8%E4%BD%9C%E8%AE%A1%E6%95%B0%EF%BC%89)

----------

# 基本用法
**目前仅以JQ对象为例，Raphael对象可以使用相同的原理**  

## 一个元素上的动作
### 创建动作
```CSS
/*CSS代码*/
#abc{ width:100px; height:100px; background-color:red;}
#def{ width:50px; height:50px; background-color:yellow;}
```

```HTML
<!--HTML代码-->
<div id="abc"></div>
<div id="def"></div>
```

```javascript
//Javascript代码
//请自行包含jQ库，如果需要额外的easing函数，或使用JQ操作颜色变化的话
//请分别包入对应的库插件jquery.easing/jquery.color

//1.使用选择器作为第一参数
var a=CHIanimate("#abc",{width:200,height:300});

//2.使用JQ对象作为第一参数（并设置一些简单的配置）
var t=$("#abc");
var b=CHIanimate(
    t,
    //这里可以使用JQ或Raphael自带的效果
    "fadeOut",
    //当然你也可以使用扩展过的`$.fn.methodname`或`Raphael.el.methodname`
    {
        easing:'linear',
        delay:1000
    }
);

//3.使用DOM对象作为第一参数
var T=document.getElementById("abc");
var c=CHIanimate(
    T,
    {
        marginTop:100,
        marginLeft:200
    },{
        done:function(){
            alert(123);
        }
    }
);
```
### 修改动作配置
```javascript
//Javascript代码
//修改动作耗时
a.duration(3000);
//修改动作延迟
b.delay(5000);
//修改动作目标
c.change("#def");
c.setActor("#xyz");
//修改其它配置
c.setOption({
    delay:2000,
    done:function(){
        alert("OK  ^3^");
    },
    easing:'easeOutElastic'//这一项需要包含jquery.easing
});
//修改动作，可以使用字符串方法名，会替换掉原有动作
c.setAction("fadeOut");
//修改动作，可以使用对象，会并入到原有动作中
c.setAction({
    left:200
});
//第二参为true时会替换原有动作
c.setAction({
    left:200
},true);
```

### 执行动作
```javascript
//Javascript代码
//普通的执行方法
a();
//只使用临时配置并执行，会忽略原始设置（此动作中的delay会被忽略）
b({
    done:"destroy",//destroy关键字用于使动作完成后自动解构
    easing:'swing'
});
//临时修改配置并执行，会在本次执行时，将新配置修改入基本配置，但不会改变基本配置
c({
    done:function(){
        alert(2);
    }
},true);
```

## 一组元素上的动作
### 创建动作
```CSS
/*CSS代码*/
div{ width:100px; height:100px; border:1px solid #ccc; float:left;}
```
```HTML
<!--HTML代码-->
<div></div><div></div><div></div>
```
```javascript
//Javascript代码
//使紧密排列的div有慢慢变大的空隙
var act=CHIanimate("div",{marginLeft:30,marginTop:50});
act();
```

### 几种回调函数
**`each`**：为每个单元的动作完成之后，各自执行的回调  
```javascript
//Javascript代码
//让空隙变完之后，div淡出
var act=CHIanimate(
    "div",
    {
        marginLeft:30,
        marginTop:50
    },{
        each:function(index){
        //这里的this指针指向每一个单元元素，index参数为各单元的索引号
            $(this).fadeOut();
        }
    }
);
act();
```
**`done`**：为本组所有单元动作完成之后，才执行的整体回调  
```javascript
//Javascript代码
var act=CHIanimate(
    "div",
    {
        marginLeft:30,
        marginTop:50
    },{
        done:function(count){
        //这里的this指针指向组整体，参数count是本动作执行完的次数，一般情况下是在循环动画中使用
            $(this).fadeOut();
        }
    }
);
```
**`step`**：为每个元素在每动一下时候执行的函数  
相当于jQuery中的$().animate({attr:value...},{step:function(){}})这里边的step  
相当于Raphael中的element.onAnimation()  
```javascript
var act=CHIanimate(
    "div",
    {
        marginLeft:30,
        marginTop:50
    },{
        step:function(index){
        //这里的this指针指向每一个单元元素，index参数为各单元的索引号
            console.log($(this).css("marginTop"));
        }
    }
);
```
## 复制一个动作
有的时候会将一个动作在不同的时刻应用在不同的对象上，所以就要复制动作  
```javascript
var a=CHIanimate();
var b=a.clone();      //浅拷贝，只复制对象的构造参数
var c=a.clone(true);  //深拷贝，复制对象的所有配置，包括事件，上下线动作
var d=a.clone({
    events:false,     //不复制对象的事件
    nexts:true,       //复制对象的下线动作
    follows:true      //复制对象的上线动作
});
//一般在复制动作之后，就要使用.change()方法改变动作作用的主体目标（actor参数）
```

----------

0. [概要手册](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-0.%E6%A6%82%E8%A6%81%E6%89%8B%E5%86%8C)
1. [准备工作](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-1.%E4%BD%BF%E7%94%A8%E4%B9%8B%E5%89%8D%E7%9A%84%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C)
2. **基本用法**
3. [组动画](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-3.%E7%BB%84%E5%8A%A8%E7%94%BB%EF%BC%88%E4%BD%BF%E7%94%A8function%E4%BD%9C%E4%B8%BA%E5%80%BC%EF%BC%89)
4. [动画树](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-4.%E5%8A%A8%E7%94%BB%E6%A0%91%EF%BC%88%E5%B0%86%E5%8A%A8%E7%94%BB%E9%93%BE%E8%B5%B7%E6%9D%A5%EF%BC%89)
5. [计数器事件](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-5.%E4%BA%8B%E4%BB%B6%EF%BC%88%E5%BE%AA%E7%8E%AF%E5%8A%A8%E4%BD%9C%E8%AE%A1%E6%95%B0%EF%BC%89)

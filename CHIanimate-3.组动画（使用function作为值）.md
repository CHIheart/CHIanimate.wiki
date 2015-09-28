0. [概要手册](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-0.%E6%A6%82%E8%A6%81%E6%89%8B%E5%86%8C)
1. [准备工作](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-1.%E4%BD%BF%E7%94%A8%E4%B9%8B%E5%89%8D%E7%9A%84%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C)
2. [基本用法](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-2.%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95%EF%BC%88%E5%88%9B%E5%BB%BA-%E4%BF%AE%E6%94%B9-%E5%88%A0%E9%99%A4-%E9%93%BE%E6%8E%A5%EF%BC%89)
3. **组动画**
4. [动画树](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-4.%E5%8A%A8%E7%94%BB%E6%A0%91%EF%BC%88%E5%B0%86%E5%8A%A8%E7%94%BB%E9%93%BE%E8%B5%B7%E6%9D%A5%EF%BC%89)
5. [计数器事件](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-5.%E4%BA%8B%E4%BB%B6%EF%BC%88%E5%BE%AA%E7%8E%AF%E5%8A%A8%E4%BD%9C%E8%AE%A1%E6%95%B0%EF%BC%89)

----------

# 组动画
是基于一组元素集合的动画，可以是jQuery集合对象，也可以是Raphael的Set对象  

## 让各个元素分别动作
```CSS
/*CSS代码*/
*{ margin:0; padding:0; list-style: none;}
html,body{ width:100%; height:100%;}
ul{ position:absolute; left:50%; top:100%;}
li{
    position:absolute; width:50px; height:50px;
    border:1px solid #000; left:-25px; top:-60px;
    font-size: 24px; line-height: 50px; text-align: center;
}
```
```HTML
<!--HTML代码-->
<ul>
    <li></li>
    <li></li>
    <li></li>
    <li></li>
    <li></li>
    <li></li>
    <li></li>
</ul>
```
```javascript
//javascript代码
var radius=200;
function a2t(angle){return angle*Math.PI/180;}
function cos(angle){return Math.cos(a2t(angle));}
function sin(angle){return Math.sin(a2t(angle));}
var action=CHIanimate(
    "li",
    {
        left:function(index){
            return cos(360/12 * (index-6)) * radius -25
        },
        top:function(index){
            return sin(360/12 * (index-6)) * radius -60
        }
    }
);
action();
```
在构造动画时，无论是样式属性（第二参）的值，还是配置属性（第三参）的值，有很多都是可以使用函数作为属性值的，这样可以给组内每个元素都返回不同的值，可以根据元素的索引号来生成序列值，也可以直接返回随机值，这样可以省去很多单独声明动画的麻烦。  

## 正向与反向延迟

在组动画上常用的配置，有`delta`和`each`  

### delta配置
`delta`可以使用数字，也可以使用函数  
1.当使用正数时，则各个元素从索引小的到索引大的，依次加倍延迟`index*delta`
2.当使用负数时，则各个元素从索引大的到索引小的，依次加倍延迟`(count-index)*delta`
3.当使用函数时，函数的this指针指向每个单元元素，函数的唯一参数是元素的索引号
```javascript
//javascript代码
var action=CHIanimate(
    "li",
    {
        left:function(index){
            return cos(360/12 * (index-6)) * radius -25
        },
        top:function(index){
            return sin(360/12 * (index-6)) * radius -60
        }
    },
    {
        delta:100//你可以自行把它改成负值以查看效果
    }
);
action();
```

使用负值的话就等同于下边的代码  

```javascript
//javascript代码
var action=CHIanimate(
    "li",
    {
        left:function(index){
            return cos(360/12 * (index-6)) * radius -25
        },
        top:function(index){
            return sin(360/12 * (index-6)) * radius -60
        }
    },
    {
        delta:function(index){
            return ($("li").length -index-1) * 100
        }
    }
);
action();
```
### each回调
可以使每个元素在执行完自己的动作之后，执行一次回调函数，函数的this指针就是元素自己，函数的唯一参数是元素的索引号  
上边的JS代码可以改成   
```javascript
//javascript代码
var action=CHIanimate(
    "li",
    {
        left:function(index){
            return cos(360/12 * (index-6)) * radius -25
        },
        top:function(index){
            return sin(360/12 * (index-6)) * radius -60
        }
    },
    {
        delta:-100,
        each:function(index){
            console.log(index);
            $(this).fadeOut();
        }
    }
);
action();
```

----------

0. [概要手册](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-0.%E6%A6%82%E8%A6%81%E6%89%8B%E5%86%8C)
1. [准备工作](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-1.%E4%BD%BF%E7%94%A8%E4%B9%8B%E5%89%8D%E7%9A%84%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C)
2. [基本用法](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-2.%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95%EF%BC%88%E5%88%9B%E5%BB%BA-%E4%BF%AE%E6%94%B9-%E5%88%A0%E9%99%A4-%E9%93%BE%E6%8E%A5%EF%BC%89)
3. **组动画**
4. [动画树](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-4.%E5%8A%A8%E7%94%BB%E6%A0%91%EF%BC%88%E5%B0%86%E5%8A%A8%E7%94%BB%E9%93%BE%E8%B5%B7%E6%9D%A5%EF%BC%89)
5. [计数器事件](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-5.%E4%BA%8B%E4%BB%B6%EF%BC%88%E5%BE%AA%E7%8E%AF%E5%8A%A8%E4%BD%9C%E8%AE%A1%E6%95%B0%EF%BC%89)

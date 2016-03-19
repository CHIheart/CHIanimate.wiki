0. [概要手册](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-0.%E6%A6%82%E8%A6%81%E6%89%8B%E5%86%8C)
1. **准备工作**
2. [基本用法](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-2.%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95%EF%BC%88%E5%88%9B%E5%BB%BA-%E4%BF%AE%E6%94%B9-%E5%88%A0%E9%99%A4-%E9%93%BE%E6%8E%A5%EF%BC%89)
3. [组动画](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-3.%E7%BB%84%E5%8A%A8%E7%94%BB%EF%BC%88%E4%BD%BF%E7%94%A8function%E4%BD%9C%E4%B8%BA%E5%80%BC%EF%BC%89)
4. [动画树](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-4.%E5%8A%A8%E7%94%BB%E6%A0%91%EF%BC%88%E5%B0%86%E5%8A%A8%E7%94%BB%E9%93%BE%E8%B5%B7%E6%9D%A5%EF%BC%89)
5. [计数器事件](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-5.%E4%BA%8B%E4%BB%B6%EF%BC%88%E5%BE%AA%E7%8E%AF%E5%8A%A8%E4%BD%9C%E8%AE%A1%E6%95%B0%EF%BC%89)

----------

# 首先你需要了解以下内容：  

1. HTML + CSS + Javascript
2. Jquery 或 Raphael 之一
3. DOM、链式语法、回调函数
4. 树型结构、CSS3的`nth-`选择器公式

## CHIanimate的原理
应用jQuery或Raphael的animate方法，将各个动画元素用回调函数的方式链接起来，组成有树型结构的动画树，并按树的方向，由根处逐一执行出来。  

## jQuery及Raphael的不同

### 元素对象
jQuery对象本身就是一个集合，但Raphael的Element跟Set是两个不同的对象  

### animate语法
jQuery的animate方法的语法结构是  
```javascript
//语法一
$(selector).animate(
    {
        attr1:value1,
        attr2:[value2,easing]
    }
    [,duration='fast/normal/slow 或 毫秒数']
    [,easing='easing name']
    [,callback=function(){}]
);
//语法二
$(selector).animate({
    attr1:value1,
    attr2:[value2,easing]
},{
    step:function(){},
    done:function(){},
    duration:function(){},
    easing:function(){},
    specialEasing:[
        {
            attr3:easing3,
            attr4:easing4
        }
    ]
})
```

1.Raphael只具有类似jQuery语法一的结构，而且无法使用attr:[value,easing]的格式  
2.Raphael的animate参数中的duration是必须写的，而且没有字符串格式，只能使用数字  
3.jQuery语法二中的step回调，相当于Raphael的Element.onAnimation事件  

### 作用在同一对象上的连续动作
```javascript
$(selector).animate().animate()//等等连续的动作
```
jQuery中会先进行动作1，再进行动作2（当没设置queue=false时）  
Raphael会同时执行两个动作，就像jQuery的attr:[value,easing]设置多个的效果一样  

### 集合的遍历

```javascript
//jQuery遍历的参数，与Raphael顺序不同
$(selector).each(function(index,element){});
RaphaelSet.forEach(function(element,index){});
```

----------

0. [概要手册](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-0.%E6%A6%82%E8%A6%81%E6%89%8B%E5%86%8C)
1. **准备工作**
2. [基本用法](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-2.%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95%EF%BC%88%E5%88%9B%E5%BB%BA-%E4%BF%AE%E6%94%B9-%E5%88%A0%E9%99%A4-%E9%93%BE%E6%8E%A5%EF%BC%89)
3. [组动画](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-3.%E7%BB%84%E5%8A%A8%E7%94%BB%EF%BC%88%E4%BD%BF%E7%94%A8function%E4%BD%9C%E4%B8%BA%E5%80%BC%EF%BC%89)
4. [动画树](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-4.%E5%8A%A8%E7%94%BB%E6%A0%91%EF%BC%88%E5%B0%86%E5%8A%A8%E7%94%BB%E9%93%BE%E8%B5%B7%E6%9D%A5%EF%BC%89)
5. [计数器事件](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-5.%E4%BA%8B%E4%BB%B6%EF%BC%88%E5%BE%AA%E7%8E%AF%E5%8A%A8%E4%BD%9C%E8%AE%A1%E6%95%B0%EF%BC%89)

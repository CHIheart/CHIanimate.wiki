# 链接动作
我们可以将每个生成的动作，用lead方法或follow方法链接起来，让它们做彼此的回调，这样就可以在一个动画完成之后，才执行另外的动画，不用自己一层一层地写回调了。  

## 本页统用代码
先保证页面上包含了jQuery.js和jQuery.easing.js  

```CSS
/*CSS代码*/
*{ margin:0; padding:0; list-style: none; font-family: Microsoft Yahei;}
body,html{ width: 100%; height: 100%;}
html{ display: table;}
body{ display: table-cell; vertical-align: middle;}
h1{ font-size: 50px; font-weight: normal; width: 600px; margin: 30px auto 20px; position: relative;}
ul{ width: 600px; margin: 0 auto; overflow: hidden;}
li{ font-size: 24px; line-height: 40px; margin-bottom: 5px; height: 40px;}
i{ display: inline-block; font-style: normal; background-color: #ccc;
 padding: 0 5px; border-radius: 5px; margin-right: 10px;}
```
```HTML
<!--HTML代码-->
<h1>可以使用的链接命令</h1>
<ul>
    <li><i>-></i>.lead(a1,a2,a2...)</li>
    <li><i>-></i>.nolead(a1,a2,a3...)</li>
    <li><i>-></i>.follow(a1,a2,a3...)</li>
    <li><i>-></i>.nofollow(a1,a2,a3...)</li>
</ul>
```
```javascript
//javascript代码
var h1In=CHIanimate(
    "h1",
    "fadeIn",
    {
        easing:"easeInElastic",
        duration:"slow"
    }
),
lisIn=CHIanimate(
    "li",
    {
        marginLeft:0
    },{
        easing:"easeOutBack",
        duration:"4000",
        delta:-200
    }
),
lisOut=CHIanimate(
    "li",
    {opacity:0},
    {
        easing:"easeOutElastic",
        delta:function(){
            return Math.ceil(Math.random()*1000);
        },
        delay:5000,
        duration:3000
    }
),
h1Out=CHIanimate(
    "h1",
    {top:-1000,opacity:0},
    {easing:"easeInBack",duration:"1000"}
);

//不要太常使用fadeIn跟fadeOut，因为它们会设置
//display:none，常常影响布局，可以代替使用opacity:0
$("h1").hide();
$("li").css('marginLeft', 600);

lisOut.lead(h1Out).follow(lisIn);
h1In.lead(lisIn)();
```

## 基本链接方法

### 正向链接
```javascript
//在执行动作1之后，执行动作2
act1.lead(act2);
//可以链接多个动作
act1.lead(act2,act3,act4...);
//链接也可以取消
act1.nolead(act4);
//取消也可以放多个
act1.nolead(act2,act3);
```

### 反向链接
```javascript
//在执行动作1之后，执行动作2
act2.follow(act1);
//同样可以取消，或同时设置多个
//在执行完动作1跟3后，执行动作2
act2,follow(act1,act3);
//可以复合链接，执行顺序 1-2-3
act2.follow(act1).lead(act3);
```

## 树型链接
我们来创建一个下边的结构   
```HTML
1━2━3  
 ┣4━5┳7  
 ┗6━ ┛  
```
```javascript
a1.lead(a2.lead(a3),a4.lead(a5),a6);
a7.follow(a5,a6);
//入口执行的动作一定要放到最后，不然可能会发生链接进树的动作被忽略
a1();
```


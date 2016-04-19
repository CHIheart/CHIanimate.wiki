0. [概要手册](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-0.%E6%A6%82%E8%A6%81%E6%89%8B%E5%86%8C)
1. [准备工作](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-1.%E4%BD%BF%E7%94%A8%E4%B9%8B%E5%89%8D%E7%9A%84%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C)
2. [基本用法](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-2.%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95%EF%BC%88%E5%88%9B%E5%BB%BA-%E4%BF%AE%E6%94%B9-%E5%88%A0%E9%99%A4-%E9%93%BE%E6%8E%A5%EF%BC%89)
3. [组动画](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-3.%E7%BB%84%E5%8A%A8%E7%94%BB%EF%BC%88%E4%BD%BF%E7%94%A8function%E4%BD%9C%E4%B8%BA%E5%80%BC%EF%BC%89)
4. [动画树](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-4.%E5%8A%A8%E7%94%BB%E6%A0%91%EF%BC%88%E5%B0%86%E5%8A%A8%E7%94%BB%E9%93%BE%E8%B5%B7%E6%9D%A5%EF%BC%89)
5. **计数器事件**

------

# 循环动作计数事件

## 循环动作
当一个动作的下线是自己的时候，这个循环就是循环动作  

### 创建循环动作
```javascript
var a=CHIanimate();
a.lead(a)();
```

## 添加动作事件
循环动作，在其函数内部，每执行一次，计数器都会+1，这样，根据它执行的次数判断，就可以触发一些行为，这里的事件次数可以使用CSS3的`nth-child`公式，也就是`ax+b`的形式  

### 事件计数公式

1. 当`a=0`且`b>0`时，`ax+b`代表的是一个常数，也就是在第b次执行完毕时，执行事件  
2. 当`a>0`且`b>=0`时，`ax+b`代表的是一个无限变大的数列，`x`从0开始，每得到一个数字就执行事件  
3. 当`a>0`且`b<0`时，`ax+b`代表的是一个有限的变小数列，`x`从0开始，直到得到的结果小于0，每得到一个数字就执行事件  
4. a与b不可能同时为非正数，也就是不存在`a<=0`且`b<=0`的，因为会得不到一个正数  


```javascript
a.before(5,function(piTimes){});  //在1-5次执行完毕的时候，执行事件
a.after(5,function(piTimes){});   //在5次及以后执行完成的时候，执行事件
a.at(5,function(piTimes){});      //在第5次执行完成后，执行事件
a.each(5,function(piTimes){});    //在每5次（5，10，15...）执行完成后，执行事件
a.when(3,2,function(piTimes){})  //在第3x+2（即2，5，8...）次执行完成后，执行事件
```
`.when()`方法是其它四个方法的基础，`.when()`可以做到其它四个方法可以做到的任何事情  
`piTimes`参数就是这个动画一共执行过了几次，至少是1，因为事件总是在执行完第n次时才发生   

### 事件方法说明

1. 事件方法的`this`指针，指向的是`actor`所对应的元素整体
2. 事件方法只接收一个参数，就是循环计数器，**数字型整数**

## 对应删除事件
```javascript
a.before(5,functionName,true);  //删除1-5次执行完成的时候要执行的这个事件
```
其它几个用法相同，它只会删除对应的公式所代表的事件计数器，比如说用`.before()`添加的事件，如果要完全删除只能用`.before()`或`.when()`删除，不能用其它几个函数删除  

```javascript
//伪代码
var a=CHIanimate(...),
    b=CHIanimate(...);
a.lead(a);
a.before(3,b);//在a执行完第1，2，3次时会执行b
a.after(6,b);//在a执行完第6，7，8...次时会执行b
a();
```

### 要完全删除一个事件，用哪个命令加的就要用哪个命令才能完全删除

> 如果使用了`.when(3,2,f)`在第2，5，8次上添加了事件，要删除的话就必须得用`.when`删除，没办法单独用`.at(5,f,true)`删除第5次上的事件，因为事件在保存时，使用的CSS3的`nth-`模式，每次添加对应一个公式，删除就得用相同的公式删除。

如果要删除所有的b则使用  
```javascript
a.remove(b);
```
如果要删除第2，5，8次则使用  
```javascript
a.when(3,2,b,true);
```
如果要删除第1，2，3次的b则使用  
```javascript
a.before(3,b,true);
```
如果要删除第6,7,8...次的b则使用  
```javascript
a.after(6,b,true);
```
如果只删除第10次的b则使用
```javascript
a.at(10,b,true);
```
如果要在循环第15次时停止a的循环则使用  
```javascript
a.at(15,function(){
    a.nolead(a);
});
```
如果是双向循环  
```javascript
a.lead(b.lead(a))();
```
那么删除的时候就要双向解链  
```javascript
a.at(15,function(){
    a.nolead(b.nolead(a));
});
```

## 完全删除一个事件
```javascript
a.remove(一个画变量)
```
`.remove()`方法是遍历事件数组，并找到所有同名函数将其删除的方法，不管它是用什么公式注册的，都会直接删除  

----------

0. [概要手册](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-0.%E6%A6%82%E8%A6%81%E6%89%8B%E5%86%8C)
1. [准备工作](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-1.%E4%BD%BF%E7%94%A8%E4%B9%8B%E5%89%8D%E7%9A%84%E5%87%86%E5%A4%87%E5%B7%A5%E4%BD%9C)
2. [基本用法](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-2.%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95%EF%BC%88%E5%88%9B%E5%BB%BA-%E4%BF%AE%E6%94%B9-%E5%88%A0%E9%99%A4-%E9%93%BE%E6%8E%A5%EF%BC%89)
3. [组动画](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-3.%E7%BB%84%E5%8A%A8%E7%94%BB%EF%BC%88%E4%BD%BF%E7%94%A8function%E4%BD%9C%E4%B8%BA%E5%80%BC%EF%BC%89)
4. [动画树](https://github.com/CHIheart/CHIanimate/wiki/CHIanimate-4.%E5%8A%A8%E7%94%BB%E6%A0%91%EF%BC%88%E5%B0%86%E5%8A%A8%E7%94%BB%E9%93%BE%E8%B5%B7%E6%9D%A5%EF%BC%89)
5. **计数器事件**

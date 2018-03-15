## arguments什么情况下使用   
如果你调用一个函数，当这个函数的参数数量比它显式声明的参数数量更多的时候，你就可以使用 arguments 对象   
## arguments的属性   
 1、arguments.callee   
 指向当前指向的函数   
 callee 是 arguments 对象的属性。在该函数的函数体内，它可以指向当前正在执行的函数。当函数是匿名函数时，这是很有用的， 比如没有名字的函数表达式 (也被叫做"匿名函数")。   
 2、arguments.caller   
 指向调用当前函数的函数（已被弃用）   
 3、arguments.length   
## 安全使用arguments   
1. arguments.length   
2. arguments[i]  i总是一个确定的整数索引指向arguments  不能越界
3. 不要在没有.length  或者 [i] 直接使用arguments
4. 严格的  fn.apply(y,arguments)是ok的，其他的比如  .slice  Function#apply 是特别用法
5. 需要注意的是 向函数中添加属性（比如 fn.$inject = ...）以及绑定函数（比如 Function#bind的结果）会生成隐形的类，因此当使用apply时是不安全的。   
代码：[arguments安全使用](https://jsbin.com/lusiya/27/edit?html,console)   

## 例子   
用setTimeout模拟setInterval
```
     var i = 1;
     setTimeout(function(){
          console.log(i);
          i++;
          setTimeout(arguments.callee, 1000);
     }, 1000);
```
arguments.callee已经逐渐废弃，我们换一种方式实现，并且添加了限制(显示到10)：
```
var i = 1;
var timerOut = setTimeout(function timer(){
  console.log(i);
  var inner = setTimeout(timer, 1000);
  if(i < 10) {
    i++;
  }else{
    clearTimeout(timerOut);
    clearTimeout(inner);
  }
},1000)
```
通过具名函数实现自我调用，同时达到限制时清除两个定时器。清除的顺序对结果没有影响。

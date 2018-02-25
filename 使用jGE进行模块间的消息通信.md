# 概述
jGE内置了消息模块`EventManager`，可以方便的注册和实现事件的通知。这能达到类似浏览器中，在元素上点击鼠标会触发`onclick`事件的效果。

# 绑定事件
可以通过on或one绑定事件，区别在one会第一次执行回调后，自动注销事件的监听。
## on(message,callback) 或 one(message,callback) 
参数|类型|说明
--|--|--
message|string|需要监听的消息名，内置的消息名按jGE开头
callback|function|回调函数，当监听消息发生时，调用的处理函数
### 例子
```js
let t = new jGE();
t.on("jGE.Message.Name",e=>{
  console.log(e);
});
```
# 广播事件
## broadcast(message,[param])
参数|类型|说明
--|--|--
message|string|需要广播的消息名，内置的消息名按jGE开头
param|any|传递参数，用于给回调函数作参数传入
### 例子
```js
let t = new jGE();
t.broadcast("jGE.Message.Name",{a:"a",b:"b"});
```
# 解绑事件
## off(message)
参数|类型|说明
--|--|--
message|string|需要解绑的事件名，内置的消息名按jGE开头
### 例子
```js
let t = new jGE();
t.off("jGE.Message.Name");
```

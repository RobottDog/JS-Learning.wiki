# Javascript 标准教程中：面向对象编程章节总结

### 自定义 bind 方法
```
Function.prototype.bind = function(){
  var fn = this;
  var context = arguments[0];
  var args = Array.prototype.slice.call(arguments,1);
  return function(){
    return fn.apply(context,args);
  }
}
```
### 找出是原型链上哪儿个对象自身的属性
```
function getDefiningObject(obj,key){
  while( obj && !Object.hasOwnProperty.call(obj,key) ){
    obj = Object.getPrototypeOf(obj);
  }
}
```


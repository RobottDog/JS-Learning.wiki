# Javascript 标准教程：面向对象编程章节总结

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
### 获取对象原型方法的三种方式
```
- obj._proto_
- obj.constructor.prototype
- Object.getPrototypeOf（推荐）
```
### 对象的拷贝
- 拷贝后的对象与原对象有相同的 prototype 原型对象
- 拷贝后的对象与原对象有相同的属性
```
function copyObject(org){
	var copy = Object.create(Object.getPrototypeOf(org));
	copyProperties(copy,org);
	return copy;
}

function copyProperties(copy,org){
	Object
	.getOwnPropertyNames(org)
	.forEach(function(pro){
		var value = Object.getOwnPropertyDescriptor(org,pro);
		Object.defineProperty(copy,pro,value);
	});
	return copy;
}
```

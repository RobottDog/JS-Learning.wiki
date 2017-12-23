### 组合使用构造函数模式与原型模式
- 构造函数传参，包含实例属性
- 原型对象包含共享的函数方法

### 动态原型模式
通过检查某个需要初始化的函数是否有效，决定是否需要初始化原型对象
```
function Person(name, age, job){
  this.name = name
  this.age
  this.job = job
  //方法
  if( typeof this.sayhello !== "function" ){
    Person.prototype.sayhello = function(){
        alert(this.name)
    }
  } 
}
```

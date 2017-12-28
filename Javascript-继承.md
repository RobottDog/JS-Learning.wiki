### 原型链的问题
- 包含引用类型值的原型：通过原型来继承时，原型实际上变成了另一个类型的实例，原先的实例属性变成了现在的原型属性
- 创建子类型的实例时，不能向超类型的构造函数传递参数（不影响所有的对象实例的前提下）
实践中，很少单独使用原型链

### 借用构造函数 (constructor stealing)
- 解决原型中包含引用类型的值带来的问题
- 子类型构造函数内部调用父类型构造函数
优势：可以向父类型构造函数传参
问题：超类型的原型中定义的方法，对子类型不可见

### 组合继承
将原型链和借用构造函数相结合，使用原型链实现对原型属性和方法的继承，使用构造函数对实例属性进行继承
```
function Supertype(name){
    this.name = name;
    this.friend = ['a', 'b', 'c'];
}

Supertype.prototype.sayName = function(){
    console.log(this.name)
}

function Subtype(name, age){
    Supertype.call(this, name);
    this.age = age; 
}

Subtype.prototype = new Supertype();

Subtype.prototype.sayAge = function(){
    console.log(this.age);
}
```

### 寄生组合式继承
- 组合继承的不足：调用两次超类型构造函数
- 子类型的原型：父类型原型的副本，父类型的属性会在调用父类型的构造函数时初始化
- 应用类型最理想的继承范式



### 使用链接link和导入import的好处是易于维护
但当网速比较慢的时候，会出现加载中断的情况，导致页面排版错误

作用相同当时服务对象不同：
*@import为CSS*服务；link是为当前页服务*

- 本质上，link属于XHTML标签，除了CSS还可以定义RSS、rel连接属性等，@import就只能加载CSS了
- 加载顺序的差别：当一个页面被加载时，link引用的CSS会被同时加载，而@import等页面加载完之后开始加载
- 兼容性的差别：@import在CSS2.1 、IE5以上才被识别
- @import不是dom可以控制的
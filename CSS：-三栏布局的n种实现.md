- 利用绝对定位的特点
- 利用两侧浮动，中间部分设置margin。在 html 中，中间栏放在左右边栏的后面，其实就是左右边栏脱离了文档流，后面的块级元素相应的补上
- 利用浮动和 margin 的负值（圣杯布局）:
中间栏在100%宽度的块中，左右margin撑开，左右栏利用负值margin前进
- 利用 inline-block 的特点
- 利用 inline-block 与 calc (ie9+):
```
width: calc(100%-300px);
```
- 利用 flexbox
左右两栏通过 flex-basis 预设宽度，中间栏:flex=1 自动伸展
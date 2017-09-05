### 三栏布局的n种实现
- 利用绝对定位的特点
- 利用两侧浮动，中间部分设置margin
- 利用浮动和margin的负值:
中间栏在100%宽度的块中，左右margin撑开，左右栏利用负值margin前进
- 利用 inline-block 的特点
- 利用 inline-block 与 calc (ie9+):
```
width: calc(100%-300px);
```
- 利用 flexbox
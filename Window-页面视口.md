### 跨浏览器
IE9+、Firefox、Safari、Chrome、Opera 提供了 innerWidth\innerHeight\outerHeight\outerWidth 属性
这些属性在不同浏览器的含义不同

虽然确定浏览器窗口本身的大小，但却可以通过 DOM 获取视口大小：
```
var pageWidth = window.innerWidth;
var pageHeight = window.innerHeight;

if(typeof pageWith != "number"){
   if(document.compatMode != 'CSS1Compet'){
      pageWidth = document.documentElement.clientWidth;
      pageHeight = document.documentElement.clientHeight;
   } else {
      pageWidth = document.body.clientWidth;
      pageHeight = document.body.clientHeight;
   }
}
```
以上代码，首先检测 innerWidth\innerHeight 是否有效; 无效则检测页面是否处于标准模式，是的话使用 documentElement, 否则使用 body

### 移动设备
- 移动设备中，innerWidth\innerHeight 保存着可视视口（ IE 中通过 documentElement 来替代）
- 其他浏览器通过 documentElement 来保存布局视口，IE 使用 document.body 来替代
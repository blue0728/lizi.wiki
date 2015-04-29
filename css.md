# 前端开发规范之 - CSS篇

***

> "字是门面书是屋"，我们不会去手写代码，但是敲出来的代码要好看、有条理，这还必须得有一点约束~.团队开发中，每个人的编码风格都不尽相同，有时候可能存在很大的差异，为了便于压缩组件对代码进行压缩以及书写样式的规范统一和美观，很有必要大家一起来研究一套基本规范（模板）！

- ```tab```键用（必须）四个空格代替

> 因为在不同系统的编辑工具对tab解析不一样，windows下的tab键是占四个空格的位置，而在linux下会变成占八个空格的位置（除非你自己设定了tab键所占的位置长度）。

```sublimeText```设置方法' 右下角 **选择Indent Using Spaces，Tab Width：4两项即可。** '

- 每个样式属性后（必须）加 " ```;``` "

> 方便压缩工具"断句"。

- ```class```命名中（禁止）出现大写字母，（必须）采用” ```_``` “对 ```class``` 中的字母分隔

> ” ```_``` “ 连接，双击时可以全部选中

- ```class```命名规则 （推荐） **模块 - 位置 - 状态**  的命名规则，具体看实际应用，至少保证其他开发人员一眼就知道是什么意思,避免无意义的命名。

```css
.box{}
.box_hd{}
.box_bd{}
.box_fd{}
.box_btn_current{}
```

- 推荐属性的书写顺序, 举个例子:

```css
.hotel_content {
     /* 定位 */
     display: block;
     list-style: none;
     position: absolute;
     left: 0;
     top: 0;
     /* float/clear */

     /* 盒模型 */
     width: 50px;
     height: 50px;
     margin: 10px;
     padding: 10px;
     border: 1px solid black;
     / *其他* /
     background: #fff;
     color: #efefef;
     line-height: 1.5em;
     /* 
      * font/text-decoration/text-align/
      * text-indent/vertical-align/white-space/
      * content/cursor/z-index/zoom/
      * transform/transition/animation/box-shadow/border-radius
     */
}
```

* 定位相关, 常见的有：```display``` ```position``` ```left``` ```top``` ```float``` 等
* 盒模型相关, 常见的有：```width``` ```height``` ```margin``` ```padding``` ```border``` 等
* 其他属性

> 按照这样的顺序书写可见提升浏览器渲染```DOM```的性能。简单举个例子，网页中的图片，如果没有设置```width```和```height```，在图片载入之前，他所占的空间为0，但是当他加载完毕之后，那块为0的空间突然被撑开了，这样会导致，他下面的元素重新排列和渲染，造成重绘（```repaint```）和回流（```reflow```）。我们在写```css```的时候，把元素的定位放在前头，首先让浏览器知道该元素是在文本流内还是外，具体在页面的哪个部位，接着让浏览器知道他们的宽度和高度，```border```等这些占用空间的属性，其他的属性都是在这个固定的区域内渲染的，差不多就是这个意思吧~(@frec)


- 空格的使用
  
  * 选择器与 ``{`` 之前（必须）要有空格
  * 属性名的 ```:``` 后（必须）要有空格
  * 属性名的 ```:``` 前（禁止）加空格

> 一个原因是美观，其次IE 6存在一个```bug```， 戳[BUG](http://www.cnblogs.com/hustskyking/articles/css-bug-in-IE6.html)

```css
.hotel_content {
     font-weight: bold;
}
```

- 多选择器规则之间（必须）换行

```css
a.btn,
input.btn,
input[type="button"] {
     
}
```

- 不建议将样式写为单行, 如

```css
.hotel_content {margin: 10px; background-color: #efefef;}
```
> 单行显示不好注释，不好备注，不好直观看到```CSS```编写顺序，这应该是压缩工具的活儿~

- 禁止向 ```0``` 后添加单位, 如：

```css
.obj {
    left: 0px;
}
```

- 禁止使用```css```原生```import```

> 使用```css```原生```import```有很多弊端，比如会增加请求数等.... [Don't use @import](http://www.stevesouders.com/blog/2009/04/09/dont-use-import/)


- 推荐当编写针对特定```html```结构的样式时，使用元素名 + 类名  

```css
/* 所有的nav都是针对ul编写的 */
ul.nav {
     ......
}
```

> ```.a div```和```.a div.b```，为什么后者好？如果需求有所变化，在```.a```下有多加了一个```div```，试问，开始的样式是不是会影响后来的div啊~

- IE Hack List

```css
 /* 针对ie的hack 注意写hack的顺序*/
 body {
     background: red;          /* 所有浏览器 */ 
     background: blue\9;       /* IE6、7、8 */ 
     background: yellow\0;     /* IE8、9 */
     background: green\9\0;    /* IE9 */ 
     +background: white;       /* IE7 */
     _background: black;       /* IE6 */
     *background: orange;      /* IE6-7 */
 }
```

- 不推荐```ie```使用```filter``` ```expression``` 这里主要是效率问题，应该当格外注意，咱们要少用烧CPU的东西~

- 禁止使用行内样式

- ```id``` 和 ```class``` 最好不要一样,易混淆

- 文件头注释

```css
/*
 * @description: 中文说明
 * @author: name
 * @create: name (2014-12-10 00:00)
 * @modify: 最后修改时间 每次修改需写明负责人和时间。
*/
```

- 模块注释

```css
/* module: module1 by zhuxj */
```

- 单行注释 （可以写在单独一行，也可以写在行尾）

```css
a {
    color: red; /*颜色红色*/
}
```

- 特殊注释

```css
/* TODO: xxxx by name 2014-12-10 00:00 */
/* BUGFIX: xxxx by name 2014-12-10 00:00 */
```
- 图片规范

 * 图片格式仅限于```gif```、```png```(24位或IE6使用8位)、```jpg```；
 * 命名全部用小写英文字母、数字、下划线的组合，其中不得包含汉字、空格、特殊字符；尽量用易懂的词汇，便于团队其他成员理解；
 * 在保证视觉效果的情况下选择最小的图片格式与图片质量，以减少加载时间；
 * 小图片必须 ```sprite``` 合并

|图片分类	                                |       命名           |
| --------------------------------------------  | -------------------- |
|广告、装饰图案等长方形的图片	                |ad_                   |
|标志性的图片	                                |log_                  |
|在页面上位置不固定并且带有链接的小图片（按钮）	|btn_                  |
|导航图片	                                |nav_                  |
|菜单图片	                                |men_                  |
|装饰用的照片取名	                                |pic_                  |
|不带链接表示标题的图片取名	                |tit_                  |
|小图标	                                        |ico_                  |
|背景图片	                                |bg_                   |

- ```css```颜色值一律使用16进制颜色码可以使用缩写的必须使用缩写

```css
.btn {
   color: #363636;
}

.btn:hover {
   color: #333;
}
```

- 其他规范
 
 * 使用单引号，不允许使用双引号
 * 如果使用CSS3的属性，如果有必要加入浏览器前缀，则按照

> -webkit- / -moz- / -ms- / -o- / std 

```css
div.animation-demo {
    -webkit-animation: mymove 5s infinite; 
       -moz-animation: mymove 5s infinite; 
         -o-animation: mymove 5s infinite; 
            animation: mymove 5s infinite;
}
```

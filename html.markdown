# 前端开发规范之 - HTML篇

***

> 我们不会停止探索，而我们一切探索的终点,将会到达我们出发的地方,于是我们第一次认识了这个地方。

- 推荐使用```html5```的文档声明  ```<!DOCTYPE HTML>```

- 标签语义化  [相关资料](http://www.w3cfuns.com/forum.php?mod=viewthread&tid=576&fromuid=1439)

- 启用 IE Edge 模式。 [详细说明](http://blog.sina.com.cn/s/blog_5ea463780100xwni.html)

```html
<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
```

> HTML5文档类型具备前后兼容的特质，并且易记易书写

- 清晰树形结构，统一缩进格式（四个空格）。

- 适当空行来保持结构清晰

- 所有的```HTML```标签必须小写；

- 所有的```HTML```属性必须小写；

- 如非必要不允许在标签内写样式；

- 在页面底部引入```javascript```文件（能够提高页面打开速度）

- 在文档doctype申明之前，不允许加上任何非空字符；

> 任何出现在```doctype```申明之前的字符都将使得你的HTML文档进入非标准模式

- 以 ```UTF-8``` 无 ```BOM``` 编码作为文件格式；

> 以 ```UTF-8``` ```BOM``` 编码的文件，某些情况下会出现中文乱码

- 在HTML中文档中用 ```<meta charset="utf-8" />``` 来指定编码；
- ```title``` 不可缺少，控制在25个字、50个字节以内。“二级栏目 - 一级栏目 - 网站名称”。
- ```keywords```很重要，关键词，针对```SEO```。(5个左右,单个8汉字以内；禁忌堆砌，与网站主题无关。)
- ```description```网站描述，字数尽量空制在80个汉字，160个字符以内
- 书写注释，方便程序开发嵌套。
 
```
开始注释：<!-- 注释 -->
结束注释：<!-- /注释文案 -->
允许只有开始注释
```

```注意``` 浮动的地方不要加注释，可能导致布局错位或文字的BUG。

- ```img```添加```alt```属性，增加可访问性。
- 带有实体名称的 ```ASCII``` 实体或特殊字符要使用实体名。

| 字符   | 名称                 | 实体名 |
| ------ | -------------------- | ------ |
|&yen;	 |人民币符号：元	    |```&yen;```
|&copy;	 |版权	                |```&copy;```
|&reg;	 |注册商标	            |```&reg;```
|&trade; |商标TM          	    |```&trade;```
|&middot;|间隔符号	            |```&middot;```
|&quot;  |双引号         	    |```&quot;```
|&amp;	 |&符	                |```&amp;```
|&lt;    |左尖括号（小于号）	|```&lt;```
|&gt;	 |右尖括号（大于号）	|```&gt;```
|&nbsp;  |半角空格	            |```&nbsp;```
|&times; |乘号	                |```&times;```
|&divide;|除号	                |```&divide```;


- 标签一定要正确嵌套，标签一定要闭合。
- 用```div```等标签布局；表格型数据，```table```首选。
- 代码风格采用树形结构，提高可读性；避免冗余嵌套。
- 模块之间必须保持独立，区块化布局，方便随意增删改，多人协作维护。
- 在调用```CSS```和```JavaScript```时，可以将```type```属性省略不写

```html
<link rel="stylesheet" href="base.css" />
<script src="base.js"></script>
```
> 因为```HTML5```在引入```CSS```时，默认```type```值为```text/css```；在引入```JavaScript```时，默认```type```值为```text/javascript```

- 非必须属性值可以省略

```html
<input type="text" readonly />
<input type="text" disabled />
```

> 这里的 ```readonly``` 和 ```disabled``` 属性的值是非必须的，可以省略不写，我们知道```HTML5```表单元素新增了很多类似的属性，如: ```required```

- 用双引号包裹属性值

```html
<a href="http://www.lizi.com" class="home">丽子美妆</a>
```

- 不允许```inline```元素包含```block```元素；

```html
<!-- 错误的 -->
<span>
    <h1>这是一个块级h1元素</h1>
    <p>这是一个块级p元素</p>
</span>

<!-- 正确的 -->
<div>
    <h1>这是一个块级h1元素</h1>
    <p>这是一个块级p元素</p>
</div>
```

- 不允许非法的子元素嵌套。

```html
<!-- 错误的 -->
<ul>
    <h3>xx列表</h3>
    <li>asdasdsdasd</li>
    <li>asdasdsdasd</li>
</ul>

<!-- 正确的 -->
<div>
    <h3>xx列表</h3>
    <ul>
        <li>asdasdsdasd</li>
        <li>asdasdsdasd</li>
    </ul>
</div>
```

> 规则可参考：```HTML4/XHTML1.0 Strict```: [嵌套规则](http://www.cs.tut.fi/~jkorpela/html/strict.html)。```HTML5```: [嵌套规则](http://www.w3.org/TR/html5/)

- ```label```请加上```for``` （当用户点击文字光标就会聚焦到对应的表单）

```html
<label for="username">用户名</label><input id="username" />
````

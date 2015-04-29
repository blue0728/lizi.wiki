# artTemplate-3.0

新一代 javascript 模板引擎

##  特性

1.  性能卓越，执行速度通常是 Mustache 与 tmpl 的 20 多倍（[性能测试](http://aui.github.com/artTemplate/test/test-speed.html)）
2.  支持运行时调试，可精确定位异常模板所在语句（[演示](http://aui.github.io/artTemplate/demo/debug.html)）
3.  对 NodeJS Express 友好支持
4.  安全，默认对输出进行转义、在沙箱中运行编译后的代码（Node版本可以安全执行用户上传的模板）
5.  支持``include``语句
6.  可在浏览器端实现按路径加载模板（[详情](#使用预编译)）
7.  支持预编译，可将模板转换成为非常精简的 js 文件
8.  模板语句简洁，无需前缀引用数据，有简洁版本与原生语法版本可选
9.  支持所有流行的浏览器

## 快速上手

### 编写模板

使用一个``type="text/html"``的``script``标签存放模板：
    
    <script id="test" type="text/html">
    <h1>{{title}}</h1>
    <ul>
        {{each list as value i}}
            <li>索引 {{i + 1}} ：{{value}}</li>
        {{/each}}
    </ul>
    </script>

### 渲染模板
    
    var data = {
        title: '标签',
        list: ['文艺', '博客', '摄影', '电影', '民谣', '旅行', '吉他']
    };
    var html = template('test', data);
    document.getElementById('content').innerHTML = html;


[演示](http://aui.github.com/artTemplate/demo/basic.html)

##  模板语法

有两个版本的模板语法可以选择。

### 简洁语法

推荐使用，语法简单实用，利于读写。

    {{if admin}}
        {{include 'admin_content'}}
        
        {{each list}}
            <div>{{$index}}. {{$value.user}}</div>
        {{/each}}
    {{/if}}
    
[查看语法与演示](https://github.com/aui/artTemplate/wiki/syntax:simple)


    
##  使用预编译 

可突破浏览器限制，让前端模板拥有后端模板一样的同步“文件”加载能力：

一、**按文件与目录组织模板**

```
template('tpl/home/main', data)
```

二、**模板支持引入子模板**


    {{include '../public/header'}}

### 基于预编译：

*   可将模板转换成为非常精简的 js 文件（不依赖引擎）
*   使用同步模板加载接口
*   支持多种 js 模块输出：AMD、CMD、CommonJS
*   支持作为 GruntJS 插件构建
*   前端模板可共享给 NodeJS 执行
*   自动压缩打包模板

预编译工具：[TmodJS](http://github.com/aui/tmodjs/)

  
  
## 丽子就是用预编译的形式   
  

##  安装

使用 [NodeJS](http://nodejs.org) 附带的``npm``命令，执行：

```
npm install -g tmodjs
``` 

> Mac OSX 可能需要管理员权限运行： ``sudo npm install -g tmodjs``

##  编写模板

TmodJS 的前端模板不再耦合在业务页面中，而是和后端模板一样有专门的目录管理。目录名称只支持英文、数字、下划线的组合，一个模板对应一个``.html``文件。

支持基本的模板语法，如输出变量、条件判断、循环、包含子模板。[模板语法参考](https://github.com/aui/tmodjs/wiki/模板语法)

> 完全支持 [artTemplate](https://github.com/aui/artTemplate) 的语法

##  编译模板

只需要运行``tmod``这个命令即可，默认配置参数可以满足绝大多数项目。

```
tmod [模板目录] [配置参数]
```

模板目录必须是模板的根目录，若无参数则为默认使用当前工作目录，tmodjs 会监控模板目录修改，每次模板修改都会增量编译。

### 配置参数
            
*   ``--debug``         输出调试版本
*   ``--charset value`` 定义模板编码，默认``utf-8``
*   ``--output value``  定义输出目录，默认``./build``
*   ``--type value``    定义输出模块格式，默认``default``，可选``cmd``、``amd``、``commonjs``
*   ``--no-watch``      关闭模板目录监控
*   ``--version``       显示版本号
*   ``--help``          显示帮助信息

配置参数将会保存在模板目录[配置文件](#配置)中，下次运行无需输入配置参数（``--no-watch`` 与 ``--debug`` 除外）。

####    示例

```
tmod ./tpl --output ./build
```

##  使用模板

根据编译的``type``的配置不同，会有两种不同使用方式：

### 使用默认的格式

TmodJS 默认将整个目录的模板压缩打包到一个名为 template.js 的脚本中，可直接在页面中使用它：

    <script src="tpl/build/template.js"></script>
    <script>
        var html = template('news/list', _list);
        document.getElementById('list').innerHTML = html;
    </script>

> template.js 还支持 RequireJS、SeaJS、NodeJS 加载。[示例](http://aui.github.io/tmodjs/test/index.html)

### 指定格式（amd / cmd / commonjs)

此时每个模板就是一个单独的模块，无需引用 template.js：

```
var render = require('./tpl/build/news/list');
var html = render(_list);
```

>   注意：模板路径不能包含模板后缀名

##  演示

[TmodJS 源码包](https://github.com/aui/tmodjs/archive/master.zip)中``test/tpl``是一个演示项目的前端模板目录，基于默认配置。切换到源码目录后，编译：

```
tmod test/tpl
```

编译完毕后你可以在浏览器中打开 [test/index.html](http://aui.github.io/tmodjs/test/index.html) 查看如何使用编译后的模板。

##  配置

TmodJS 的项目配置文件保存在模板目录的 package.json 文件中：

```
{
    "name": "template",
    "version": "1.0.0",
    "dependencies": {
        "tmodjs": "1.0.0"
    },
    "tmodjs-config": {
        "output": "./build",
        "charset": "utf-8",
        "syntax": "simple",
        "helpers": null,
        "escape": true,
        "compress": true,
        "type": "default",
        "runtime": "template.js",
        "combo": true,
        "minify": true,
        "cache": false
    }
}
```

字段 | 类型 | 默认值| 说明
------------ | ------------- | ------------ | ------------
output | String | ``"./build"`` | 编译输出目录设置
charset | String | ``"utf-8"`` | 模板使用的编码（暂时只支持 utf-8）
syntax | String | ``"simple"`` | 定义模板采用哪种语法。可选：``simple``、``native``
helpers | String | ``null`` | 自定义辅助方法路径
escape | Boolean | ``true`` | 是否过滤 XSS。如果后台给出的数据已经进行了 XSS 过滤，就可以关闭模板的过滤以提升模板渲染效率
compress | Boolean | ``true`` | 是否压缩 HTML 多余空白字符
type | String | ``"default"`` |  输出的模块类型，可选：``default``、``cmd``、``amd``、``commonjs``
runtime | String | ``"template.js"`` | 设置输出的运行时名称
alias | String | ``null`` | 设置模块依赖的运行时路径（仅针对于非``default``的类型模块配置字段。如果不指定模块内部会自动使用相对 runtime 的路径）
combo | Boolean | ``true`` | 是否合并模板（仅针对于 default 类型的模块）
minify | Boolean | ``true`` | 是否输出为压缩的格式
cache | Boolean | ``true`` | 是否开启编译缓存

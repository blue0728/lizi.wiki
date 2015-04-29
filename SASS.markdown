## GRUNT配置SASS自动编译 ##

- 什么是``SASS``

``SASS``是一种``CSS``的开发工具，提供了许多便利的写法，大大节省了设计者的时间，使得``CSS``的开发，变得简单和可维护。

``SASS``是``Ruby``语言写的，但是两者的语法没有关系。不懂``Ruby``，照样使用。只是必须先安装``Ruby``，然后再安装``SASS``。

``SASS``文件格式一般为``.scss`` 或 ``.sass`` ,我们统一使用 ``.scss`` 后缀名。

- 使用``SASS``的目的

在项目越来越大的情况下，``CSS``维护变得非常麻烦，为了使``CSS``变得易维护，因此对SASS做调研，逐步替换现有的``CSS``。

- SASS基础语法

[SASS教程](http://www.w3cplus.com/sassguide/)

+ ``GRUNT``配置``SASS``自动编译 - ``WINDOW``环境下

  - 安装``Ruby``环境 [下载地址](https://www.ruby-lang.org/zh_cn/downloads/)

  - 安装``SASS`` ,命令行 ``gem install sass``

  - 安装``compass``,命令行 ``gem install compass``

  - 命令行``cd``进入``lizi-www-front``目录，执行``compass init``，执行成功后，出现``config.rb``,``sass``,``stylesheets``,删除多余的文件夹,保留``config.rb``

  - ``GRUNT``安装三个插件 ``grunt-contrib-compass``,``grunt-contrib-watch`` 

  - ``Gruntfile.js``配置

```
compass: {
   dist: {
      options: {
         sassDir: 'scss',
         cssDir: 'css',
         outputStyle: 'compressed'
       }
      }
},
watch: {
   compass: {
       files: ['scss/**/*.scss'],
       tasks: ['compass']
   },
   css: {
       files: ['css/**/*.css']
   }
}
// 加载任务的插件
grunt.loadNpmTasks('grunt-contrib-compass');
grunt.loadNpmTasks('grunt-contrib-watch');

// 任务
grunt.registerTask('watch', ['watch']);
```

  - 执行``grunt watch``命令，监听文件改动，保存``.scss``文件时，自动编译为``.css``文件



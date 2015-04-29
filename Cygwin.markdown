# Cygwin工具使用 #

> ```Cygwin```是一个在```windows```平台上运行的类```UNIX```模拟环境，是```cygnus solutions```公司开发的自由软件,它对于学习```UNIX/Linux```操作环境，或者从```UNIX```到```Windows```的应用程序移植，或者进行某些特殊的开发工作

[下载地址64位](http://pan.baidu.com/s/11xgmy)

- 由于我们前端开发大多是在```windows```上进行的，对于```git``` ```grunt```等一些工具的使用，不是很方便，所以借助```Cygwin```这个软件帮我们进行开发

## 安装步骤 ##

1. 下一步
2. 选择```install from internet```  下一步
3. 选择安装目录如：```D:\Cywin```  ,选择```All Users``` 下一步
4. 下一步
5. 选择```User Internet Explore Proxy Settings``` 下一步
6. 选择```http://mirrors.ustc.edu.cn``` 下一步
7. 搜索```git```选择```Devel```版本勾选,搜索```vim```选择```Editors```版本勾选 下一步  （安装Git和Vim工具）
8. 安装完成

## 修改个人配置 ##

1. 双击打开```Cygwin```，右键弹出设置信息，自己设置
2. ```Cygwin```默认打开目录是  安装路径+ ```\home\Administrator```  我们需要修改到自己的工作录，方便工作使用。
   新建环境变量```HOME```  值：你自己的工作录如：```e:work\```
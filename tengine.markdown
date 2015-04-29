## TENGINE 服务器安装与配置  
  

**简介：**
Tengine是由淘宝网发起的Web服务器项目。它在Nginx的基础上，针对大访问量网站的需求，添加了很多高级功能和特性。Tengine的性能和稳定性已经在大型的网站如淘宝网，天猫商城等得到了很好的检验。它的最终目标是打造一个高效、稳定、安全、易用的Web平台。  

**官网：**
http://tengine.taobao.org  


## 安装步骤  

**0.首先centos要安装好以下插件**  

```
yum install perl  

yum install gcc gcc-c++ kernel-devel
```
**1. 下载源码压缩包：**   

我们前端服务器，系统为centos，一般安装软件目录为：/usr/local/

``` 
cd /usr/local/
wget http://tengine.taobao.org/download/tengine-2.1.0.tar.gz
```  

**2.解压：**  

```
tar -xvzf tengine-2.1.0.tar.gz
```

**3.解压后，目录中出现 tengine-2.1.0的文件夹，进入该目录，然后准备编译：**  

  由于我们将使用 Tengine中的合并CSS,JS的模块：ngx_http_concat_module   
  使用后，我们可以这样来访问静态文件：http://example.com/??style1.css,style2.css,foo/style3.css  
  
  但由于nginx 1.6.+ 的新版本对JS使用标准MIME-Type：application/javascript，  
  而本模块的代码中，写的是application/x-javascript的类型，  
  所以我们要统一类型，直接编辑模块文件：
```

vi /usr/local/tengine-2.1.0/src/http/modules/ngx_http_concat_module.c

```

或者搜索下模块所在地址，然后vi编辑： find /usr/local/tengine-2.1.0/ -name '*http_concat_module*'  

```

#找到如下代码

static ngx_str_t  ngx_http_concat_default_types[] = {
    ngx_string("application/x-javascript"),
    ngx_string("text/css"),
    ngx_null_string
};

替换为：

static ngx_str_t  ngx_http_concat_default_types[] = {
    ngx_string("application/javascript"),
    ngx_string("text/css"),
    ngx_null_string
};

```
最后wq保存退出。  


**4.配置编译：**    

在tengine-2.1.0目录下，执行一下命令：  

```
./configure --prefix=/usr/local/nginx --with-http_concat_module  

make && make install

```  
  
  
**5.编译完成，开始配置Tengine**     

进入Tengine安装目录中的配置目录：cd /usr/local/nginx/conf   
编辑配置文件: vi nginx.conf

```
location / {
    concat on;   # http_concat_module合并功能 启动
    root   /home/web;
    index  index.html index.htm;
}


```

**6.继续优化下配置，设置环境变量**  

```

cd /etc/profile.d    #打开环境变量配置目录  

vi lizi.sh           #新建lizi环境变量

#将以下代码复制进去

#!/bin/bash
export NODEJS_HOME=/usr/local/nodejs
export PATH=${NODEJS_HOME}/bin:$PATH:/usr/local/nginx/sbin   


```  
:wq保存退出  
/usr/local/nginx/sbin 就是 Tengine的执行路径  
这样，我们就能在全局执行node（nodejs安装好后）和 nginx的命令了。 

**7. 启动Tengine：**  
nginx -s start  
访问服务器IP，是不是出现了：welcome to Tengine  

停止：nginx -s stop  
重启：nginx -s start

然后新建2个JS，2个CSS，测试下concat的功能：http://ip地址/??test/2.js,test/1.js  
  

### 附录  

**Tengine 动态模块加载**  
Tengine的新特性中的动态加载，在安装后的Tengine的sbin目录里，有nginx和dso_install两个指令.  

可以用 nginx -m 查看已经加载的相关模块，用 nginx -l查看相关模块列表，包含详细的配置指令。  
用dso_install来安装模块要简单得多。
教程地址：http://tengine.taobao.org/document_cn/dso_cn.html

### 未完待续





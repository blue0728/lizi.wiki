### 前端静态文件--服务器说明：  

```  
软件安装位置： /usr/local
```  
目前安装的有: nodejs, tengine, grunt, artTemplate tmodjs;



### WEB 前端目录信息   
  
配置了：test、dev目录，分别对应：测试分支、开发分支。  

**测试分支test**

git库代码上传目录：/home/lizi/static/web/test/upload
编译后将代码复制到以下运行目录：/home/lizi/static/web/test  

192.168.101.99  s.lizi.com 
```  
location / {
   root   /home/lizi/static/web/test
}
```  

**开发分支dev**

git库代码上传目录：/home/lizi/static/web/dev/upload
编译后将代码复制到以下运行目录：/home/lizi/static/web/dev

192.168.101.99  s-dev.lizi.com 
```  
location / {
   root   /home/lizi/static/web/dev
}
```  

### 线上环境  
IP：122.225.11.172  
目录： /home/lizi/static/web/  



**沃通证书的安装教程**  
http://www.wosign.com/Docdownload/index.htm  

  

**1、生成证书，创建存放证书的目录/home/sslkey，并进入该目录，输入如下命令，按照提示填写相关的注册信息，完成后，会生成web.key、web.csr、web.key.org、web.crt这几个文件**   

```  
openssl genrsa -des3 -out web.key 2048  
openssl req -new -key web.key -out web.csr  
cp web.key web.key.org  
openssl rsa -in web.key.org -out web.key  
openssl x509 -req -days 365 -in web.csr -signkey web.key -out web.crt  
```

**2、配置nginx.conf**   

```  
server {
    listen       80;
    listen       443 ssl;
    server_name  s.tlizi.com;

    ssl_certificate      /usr/local/sslkey/web.crt;
    ssl_certificate_key  /usr/local/sslkey/web.key;

    location / {
        root /home/lizi/web/test;
        index  index.html;

    }

}

```
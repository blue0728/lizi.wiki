### Tengine nginx.conf配置信息   

**nginx 目录为：/usr/local/ **   

```java

#user  nobody;
worker_processes  auto;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}

# load modules compiled as Dynamic Shared Object (DSO)
#
#dso {
#    load ngx_http_fastcgi_module.so;
#    load ngx_http_rewrite_module.so;
#}

http {
    include       mime.types;
    default_type  application/octet-stream;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;   

    autoindex on;                //自动显示目录
    autoindex_localtime on;      //按服务器时间显示，否则以gmt时间显示

    gzip  on;
    gzip_types application/javascript text/css text/plain application/json;
    gzip_min_length 1k;
    gzip_buffers 4 16k;
    gzip_comp_level 4;

    concat on;

    charset utf-8;

    expires 10y;

    add_header Access-Control-Allow-Origin *;

    server {
        listen       80;
        server_name  localhost;

        #access_log  logs/host.access.log  main;

        location / {
            root   /home/web;
            index  index.html index.htm;
        }

        #error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

        # proxy the PHP scripts to Apache listening on 127.0.0.1:80
        #
        #location ~ \.php$ {
        #    proxy_pass   http://127.0.0.1;
        #}

        # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
        #
        #location ~ \.php$ {
        #    root           html;
        #    fastcgi_pass   127.0.0.1:9000;
        #    fastcgi_index  index.php;
        #    fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
        #    include        fastcgi_params;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #    deny  all;
        #}
    }

    include /usr/local/nginx/conf/*.tlizi.conf;



    # another virtual host using mix of IP-, name-, and port-based configuration
    #
    #server {
    #    listen       8000;
    #    listen       somename:8080;
    #    server_name  somename  alias  another.alias;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}


    # HTTPS server
    #
    #server {
    #    listen       443 ssl;
    #    server_name  localhost;

    #    ssl_certificate      cert.pem;
    #    ssl_certificate_key  cert.key;

    #    ssl_session_cache    shared:SSL:1m;
    #    ssl_session_timeout  5m;

    #    ssl_ciphers  HIGH:!aNULL:!MD5;
    #    ssl_prefer_server_ciphers  on;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}

}


```    


### 新建 *.tlizi.conf 的各域名配置文件  
如：s1.tlizi.conf 代表http:s1.tlizi.com的配置  

```
server {
    listen       80;
    server_name  s1.tlizi.com;

    location / {
        root /home/web/s1目录;
        index  index.html;
    }
}

```






### 这里将整个配置文件的结构简化一下，就是这样：   

```
main块
    event块｛             
        #定义nginx的事件模型，不可或缺。 
    ｝

    http块 ｛  #http服务器的必要块。  

        server块 ｛ #定义虚拟主机的块。
            if块 ｛｝
            location块 ｛    #定义uri规则的块，可以使用正则表达式。
                if块 ｛｝   #类似Apache RewriteCond的重新规则条件的功能。
            ｝
        ｝
    ｝
```   


**配置说明**   

```
2、Tengine的指令介绍：
在配置中，所有的全部是nginx指令，指令都要以分号结尾；
指令分为块指令和行指令；
指令有配置域，只能在允许的块中配置；
单条指令可以分行书写；
多条指令可以写在一行上面；
指令可以定义携带数量不等的参数；
指令的参数有的可以支持变量；

3、Tengine的常见配置指令的功能介绍：
worker_processes     auto;
worker_cpu_affinity  auto;
根据cpu数量自动设定Tengine的worker进程数量，并进行cpu绑定。

user    admin;
设置worker进程的用户名为admin。

worker_rlimit_nofile    1000000;
设置打开的文件句柄最大数量为100000。这个参数跟系统的ulimit有关哦，你懂的。

error_log    logs/error.log warn;
指定error_log的日志文件为logs/error.log并设置记录级别为warning。

pid     /home/admin/cai/logs/nginx-proxy.pid;
指定tengine的pid文件位置，tengine通过此文件得到master进程的进程id。

events {
    use    epoll;
    worker_connections    20480;
}
设定事件模型使用epoll，每个worker进程可用的最大连接数是20480。
为什么nginx比apache快，epoll起到了比较关键的作用。

root    /home/admin/cai/htdocs;
设置静态文件所在地，也就是网站根目录。

sendfile    on;
打开会使用sendfile系统调用，用来发送静态文件，节省了文件在用户空间和内核空间拷贝的消耗。

tcp_nopush     on;
打开后，会使TCP在发送数据时进行缓存，提高传输效率，但是会增加客户端响应时间。

server_tokens     off;
关闭后，nginx在错误页面和响应的Server头中不会携带版本号信息。

keepalive_timeout     15s;
keepalive_requests     100;
设置keepalive连接的超时时间为15s，并且每处理100个请求以后就关闭链接。

client_header_timeout    1m;
设置请求头的读入超时，在此段时间内请求头未读完，则返回408错误。

client_body_timeout    1m;
send_timeout               1m;
从客户端读取数据和发送数据到客户端的超时时间为1秒，如果此段时间内未从客户端收到任何数据或未接收到客户端的ACK响应，则认为超时。

client_max_body_size     3M;
设置客户端上传正文的最大长度。

index       index.html   index.htm;
这个，我就不解释了，很多东西，大家都懂的！！！

log_format       proxyformat   "...";
定制access_log的格式。  顺便提一下， error_log的格式是固定的。

access_log      logs/access.log    proxyformat;
设置使用proxyformat格式将access log写入logs/access.log  文件。

log_not_found     off;
当请求的文件不存在的时候，不记录error log。404的错误不记入日志文件呀。

gzip                         on;
gzip_http_version   1.0;
gzip_comp_level     6;
gzip_min_length     1024;
gzip_proxied           any;
gzip_vary                 on;
gzip_disable            msie6;
gzip_buffers            96 8k;
gzip_types               text/xml  text/plain  text/css  application/javascript  application/x-javascript  application/rss+xml;
打开gzip压缩功能，指定压缩比为6级别，buffer大小是96*8k，并且输出vary头信息。
压缩的条件是http/1.0以上，内容长度在1024字节以上，浏览器非msie6及一下版本，并且内容content-type为定义类型。

proxy_set_header       Host $host;
proxy_set_header       X-Real-IP  $remote_addr;
proxy_set_header       Web-Server-Type  nginx;
proxy_set_header       WL-Proxy-Client-IP    $remote_addr;
proxy_set_header       X-Forwarded-For  $proxy_add_x_forwarded_for;
proxy_redirect            off;
proxy_buffers             128 8k;

设置反向代理属性，包括传递给后端服务器的请求头信息，关闭对相应中的Location头信息和Refresh头信息做文本替换，以及设置缓冲区大小为128 * 8k。
后端服务器需要从“X-Real-IP”的HTTP头部取得客户端的ip信息。
```

### Tengine 自启动配置  
  
  
**vi /etc/rc.d/init.d/nginx**     


```
#!/bin/bash
# Tengine Startup script
# chkconfig: - 85 15
# description: nginx is a World Wide Web server. It is used to serve
# processname: nginx
# pidfile: /var/run/nginx.pid
# config: /usr/local/nginx/conf/nginx.conf

nginxd=/usr/local/nginx/sbin/nginx
nginx_config=/usr/local/nginx/conf/nginx.conf
nginx_pid=/usr/local/nginx/logs/nginx.pid
RETVAL=0
prog="nginx"

# Source function library.
.  /etc/rc.d/init.d/functions

# Source networking configuration.
.  /etc/sysconfig/network

# Check that networking is up.
[ ${NETWORKING} = "no" ] && exit 0
[ -x $nginxd ] || exit 0

# Start nginx daemons functions.
start() {
if [ -e $nginx_pid ];then
   echo "nginx already running...."
   exit 1
fi
   echo -n $"Starting $prog: "
   daemon $nginxd -c ${nginx_config}
   RETVAL=$?
   echo
   [ $RETVAL = 0 ] && touch /var/lock/subsys/nginx
   return $RETVAL
}
# Stop nginx daemons functions.
stop() {
        echo -n $"Stopping $prog: "
        killproc $nginxd
        RETVAL=$?
        echo
        [ $RETVAL = 0 ] && rm -f /var/lock/subsys/nginx /usr/local/nginx/logs/nginx.pid
}
reload() {
    echo -n $"Reloading $prog: "
    #kill -HUP `cat ${nginx_pid}`
    killproc $nginxd -HUP
    RETVAL=$?
    echo
}
# See how we were called.
case "$1" in
start)
        start
        ;;
stop)
        stop
        ;;
reload)
        reload
        ;;
restart)
        stop
        start
        ;;
status)
        status $prog
        RETVAL=$?
        ;;
*)
        echo $"Usage: $prog {start|stop|restart|reload|status|help}"
        exit 1
esac
exit $RETVAL

```

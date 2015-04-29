### sublime text 常用快捷键：   

```javascript
Ctrl+Alt+f   //格式化代码，必须先保存文件
Ctrl+D   //选词，再按1下，就再选中1个，方便相同的文本进行同时编辑
Alt+F3    //可一次性选择全部的相同文本进行同时编辑
Ctrl+/    //行注释
Ctrl+Shift+/    //块注释
Ctrl+P   //查找当前项目中的文件和快速搜索；输入 @ 查找文件主标题/函数；或者输入 : 跳转到文件某行；
Ctrl+Shift+P    //打开命令面板
Ctrl+Shift+K    //删除整行
Tab    //缩进&自动完成
Shift+Tab    //去除缩进
ctrl+shift+F    //在文件夹内查找
Ctrl+Shift+K    //删除整行
Ctrl+Shift+↑    //可以移动此行代码，与上行互换
Ctrl+Shift+↓    //可以移动此行代码，与下行互换
Ctrl+Shift+[    //折叠代码
Ctrl+Shift+]    //展开代码

----------
以上快捷键非常常用，请熟记并应用
----------


Ctrl+G   //跳转到相应的行
Ctrl+J   //合并行（已选择需要合并的多行时）
Ctrl+L   //选择整行（按住-继续选择下行）
Ctrl+M   //光标移动至括号内开始或结束的位置
Ctrl+R   //快速列出/跳转到某个函数
Ctrl+KB   //开启/关闭侧边栏
Ctrl+K Backspace   //从光标处删除至行首
Ctrl+KK   //从光标处删除至行尾
Ctrl+KT    //折叠属性
Ctrl+KU    //改为大写
Ctrl+KL    //改为小写
Ctrl+K0    //展开所有
Ctrl+Z    //撤销
Ctrl+Y    //恢复撤销
Ctrl+鼠标左键    //可以同时选择要编辑的多处文本
Alt+.    //闭合当前标签
F2     //下一个书签
F11    //全屏模式
```


### BC3的Package Control 安装    
   
```
import urllib.request,os; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); open(os.path.join(ipp, pf), 'wb').write(urllib.request.urlopen( 'http://sublime.wbond.net/' + pf.replace(' ','%20')).read())
```  

- 常用插件  
 + Emmet  
 + CSS Format  
 + JsFormat
 + Tag  
 + YUI Compressor  

**常用的代码片段snippet**    
下载地址： http://pan.baidu.com/s/1jGKKsy6   


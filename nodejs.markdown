## Node.JS&Grunt在centos系统下安装部署  

官网：http://nodejs.org/download/      
grunt: http://www.gruntjs.org/   
npm插件：https://www.npmjs.com   


### 安装准备：CentOS 安装完成后，默认没有编译环境。需要安装的组件有gcc,make,gcc-c++,openssl-devel以及wget  

```  
yum -y install gcc make gcc-c++ openssl-devel wget   

#png压缩需要用到的库吧  
 yum install libpng  
```


**1.下载，解压**  

下载二进制的版本，无需编译，解压就可运行：  

```
wget http://nodejs.org/dist/v0.12.2/node-v0.12.2-linux-x64.tar.gz  

tar -xzf node-v0.12.2-linux-x64.tar.gz  

vi /etc/profile.d/nodejs.sh

#nodejs.sh里的内容：
export NODEJS_HOME=/home/nodejs  
export PATH=$PATH:${NODEJS_HOME}/bin

然后执行下：
source /etc/profile.d/nodejs.sh
``` 

**2.下载所需模块**    
先进入工作目录，然后输入命令：   

```

#全局安装grunt  
npm install -g grunt-cli  


#新文件模块
npm install grunt-newer --save-dev  
   
#CSS压缩模块   
npm install grunt-contrib-cssmin --save-dev      
   
#JS压缩模块   
npm install grunt-contrib-uglify --save-dev      
   
#文件复制模块   
npm install grunt-contrib-copy --save-dev      
   
#图片压缩模块   
npm install grunt-contrib-imagemin --save-dev   

#合并模块   
npm install grunt-contrib-concat --save-dev   

```   

**3.package.json 代码**
  
```javascript
{
  "name": "LIZI",
  "version": "0.1.0",
  "description": "lizi static files",
  "devDependencies": {
    "grunt": "^0.4.5",
    "grunt-contrib-concat": "^0.5.0",
    "grunt-contrib-copy": "^0.7.0",
    "grunt-contrib-cssmin": "^0.10.0",
    "jpegtran-bin": "0.2.0",
    "grunt-contrib-imagemin": "^0.9.2",
    "grunt-contrib-jshint": "^0.10.0",
    "grunt-contrib-uglify": "^0.6.0"
  }
}

//注意windows环境压缩图片需要"jpegtran-bin": "0.2.0"这个插件，centos不需要

//安装tmodjs  
npm install -g tmodjs  
```   

**4.Gruntfile.js 代码**   

```javascript

module.exports = function(grunt) {

    // 项目配置
    grunt.initConfig({
        pkg: grunt.file.readJSON('package.json'),

        concat: {
            options: {
                separator: ';'
            },
            dist: {
                src: ['src/js/lib/jquery.js', 'src/js/lib/require.js'],
                dest: 'src/js/lib/lib.js'
            }
        },

        uglify: {
            my_target: {
                files: [{
                    expand: true,
                    cwd: 'src/js',
                    src: '**/*.js',
                    dest: 'dist/js'
                }]
            }
        },

        cssmin: {
            my_target: {
                files: [{
                    expand: true,
                    cwd: 'src/css',
                    src: '**/*.css',
                    dest: 'dist/css'
                }, {
                    expand: true,
                    cwd: 'src/js/modules',
                    src: '**/*.css',
                    dest: 'dist/js/modules'
                }]
            }
        },

        jshint: {
            options: {
                // 忽略分号
                '-W033': true
            },
            files: ['src/js/*.js']
        },

        imagemin: {
            my_target: {
                files: [{
                    expand: true,
                    cwd: 'src/images',
                    src: ['**/*.{png,gif,jpg}'],
                    dest: 'dist/images'
                }]
            }
        }
    });

    // 加载任务的插件
    grunt.loadNpmTasks('grunt-contrib-concat');
    grunt.loadNpmTasks('grunt-contrib-uglify');
    grunt.loadNpmTasks('grunt-contrib-cssmin');
    grunt.loadNpmTasks('grunt-contrib-imagemin');
    grunt.loadNpmTasks('grunt-contrib-jshint');

    // 默认任务
    // grunt.registerTask('default', ['jshint', 'concat', 'uglify', 'cssmin', 'imagemin']);

    // 各自任务
    grunt.registerTask('css', ['cssmin']);
    grunt.registerTask('js', ['jshint', 'uglify']);
    grunt.registerTask('image', ['imagemin']);
    grunt.registerTask('check', ['jshint']);
}

```   
    
**5.运行grunt任务**  
grunt 任务名  








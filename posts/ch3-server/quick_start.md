## 快速开始

### 1.获取项目

您可以从master分支获取最新版本的代码，在项目根目录中执行 

`mvn install`

也可以直接从https://github.com/fishstormX/logsight/releases 获取最新的稳定版压缩包

### 2.数据和配置的准备

Logsight默认使用本地的h2db作为存储介质，您也可选择mysql作为数据库，初始化SQL已经存在于项目中，无需手动进行初始化操作。
配置项目目录下的logsight.yml，您可以修改数据库连接的配置，也可以使用自定义的配置：
```
#如果为true，表示使用自定义的数据库连接
#数据存储位置，作为数据库的h2db也会存放在此处
data-dir:
#custom-database: true
#datasource:
#  h2:
#    driver-class-name: org.h2.Driver  #配置h2数据库的连接地址
#    url: jdbc:h2:file:${data-dir}/logsight #配置h2数据库的连接地址
#    username: sa
#    password: sa
```


### 3.启动项目

可通过项目目录下的logsight.sh启动和关闭、重启项目，启动者应拥有相关日志目录的权限 

`./logsight [options]`

参数：  
start 启动项目  
stop 停止项目  
restart 重启项目
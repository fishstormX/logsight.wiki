## 快速开始

### 获取项目

您可以从master分支获取最新版本的代码，在项目根目录中执行 

`mvn install`

也可以直接从https://github.com/fishstormX/logsight/releases 获取最新的稳定版压缩包

### 数据和配置的准备

Logsight默认使用本地的h2db作为存储介质，您也可选择mysql作为数据库。
创建logsight.yml到项目目录，您可以修改数据库连接的配置，也可以使用自定义的配置：


### 启动项目

可通过项目目录下的logsight.sh启动和关闭、重启项目，建议启动者应拥有root用户的权限 

`./logsight [options]`

参数：start 启动项目  
stop 停止项目
restart 重启项目
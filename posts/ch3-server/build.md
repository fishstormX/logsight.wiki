# 部署文档（暂未开放）

***
## 1. 环境准备
* 准备Java环境，要求Jdk 8及以上
* 日志服务器建议选择Linux
* （可选）数据库Mysql或H2 DB，默认使用H2Db，挂载于硬盘目录下
* 可以从主干拉取最新的源码打包，也可以使用稳定版打包好的tar.gz
* 确保使用root用户权限进行操作，否则可能引发日志读写权限不足的问题

## 2. 部署实施
从仓库下载合适版本的tar.gz并解压缩，进入到logsight目录中。
### step 1. 初始化目录和配置
  执行bin目录下的build.sh（Windows执行build.bat）构建数据目录和初始化配置，默认的目录是/data/logsight(Linux下)或C:/data/logsight/(Windows下)。
### step 2. 配置logsight.yml
  修改目录下的logsight.yml文件，配置默认策略和数据库链接，目前版本仅支持H2DB和Mysql:

### step 3.启动项目
   在bin目录下执行如下指令，启动Logsight。  
`./logsight.sh -e start`
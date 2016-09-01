# 安装服务(路径需求切换至服务程序路径，用cd命令)
## redis-server --service-install redis.windows.conf
### 1.服务名(redis-server省略了.exe)
### 2.安装命令(--service-install)
### 3.服务器程序配置文件(redis.windows.conf)
# 启动服务
## redis-server --service-start
# 停止服务
## redis-server --service-stop
# 安装多个实例
## redis-server --service-install –service-name redisService1 –port 10001
## redis-server --service-start –service-name redisService1
## redis-server --service-install –service-name redisService2 –port 10002
## redis-server --service-start –service-name redisService2
## redis-server --service-install –service-name redisService3 –port 10003
## redis-server --service-start –service-name redisService3
# 卸载服务
## redis-server --service-uninstall

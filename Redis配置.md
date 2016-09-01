### 安装服务(路径需求切换至服务程序路径，用cd命令)
`redis-server --service-install redis.windows.conf`<br/>
`1.服务名(redis-server省略了.exe)`<br/>
`2.安装命令(--service-install)`<br/>
`3.服务器程序配置文件(redis.windows.conf)`<br/>
### 启动服务
`redis-server --service-start`<br/>
### 停止服务
`redis-server --service-stop`<br/>
### 安装多个实例
`redis-server --service-install –service-name redisService1 –port 10001`<br/>
`redis-server --service-start –service-name redisService1`<br/>
`redis-server --service-install –service-name redisService2 –port 10002`<br/>
`redis-server --service-start –service-name redisService2`<br/>
`redis-server --service-install –service-name redisService3 –port 10003`<br/>
`redis-server --service-start –service-name redisService3`<br/>
### 卸载服务
`redis-server --service-uninstall`<br/>

#tdss安装配置
1. 添加tdss账号，并创建tdss目录  
`useradd tdss`
2. 编译tdss  
`./configure --prefix=/home/tdss`  
`make`  
`make install`  
3. 配置tdss  
   1).复制tdss源码目录data_server中的etc到tdss账号目录中  
   2).在tdss账号目录中创建log,data目录  
   3).切换到tdss账号  
   4).根据data_server.ini和name_server.ini中指定IP及端口启动data_server及name_server程序  
   5).最后启动master程序，绑定IP及端口自定  
4. 测试tdss
   连接master程序端口，发送status命令检测服务状态
   成功返回所有服务器状态，其它出错




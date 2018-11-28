服务器：10.192.168.3
1.1	安装erlang：
RabbitMQ是由erlang实现的，需先安装erlang；
下载地址：https://github.com/rabbitmq/erlang-rpm/releases
版本：erlang-21.1.3-1.el7.centos.x86_64.rpm
命令：yum install erlang-21.1.3-1.el7.centos.x86_64.rpm
1.2	安装RabbitMQ
下载地址：http://www.rabbitmq.com/install-rpm.html
版本：rabbitmq-server-3.7.9-1.el7.noarch.rpm
命令：yum install rabbitmq-server-3.7.9-1.el7.noarch.rpm
1.3	RabbitMQ管理
systemctl start rabbitmq-server  #启动服务
systemctl status rabbitmq-server #停止服务
systemctl status rabbitmq-server #查看服务状态

#启动web访问
rabbitmq-plugins enable rabbitmq_management

如果服务器开了防火墙，那么需要打开RabbitMQ的端口5672（服务监听端口）,15672（网站访问地址）
firewall-cmd --zone=public --add-port=15672/tcp --permanent

firewall-cmd --zone=public --add-port=5672/tcp --permanent

firewall-cmd --reload

注意：rabbit默认的用户名和密码都是 guest, 这个只能够本地访问，可添加的其他用户进行远程访问。
#rabbitmq加入myAccount用户，密码为123456
rabbitmqctl add_user myAccount 123456
#为spring分配管理员权限
rabbitmqctl set_user_tags myAccount administrator 
rabbitmqctl set_permissions -p / myAccount '.*' '.*' '.*' 
1.4	验证：
打开http://10.192.168.3:15672，用户名为myAccount，密码为123456；
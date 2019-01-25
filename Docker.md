Docker从入门到实践
kubernetes-chinese-docs
Kubernetes权威指南+从Docker到Kubernetes实践全接触

个人用过三种docker镜像仓库：
1、registry：docker官方的仓库，超级土，图形化界面都没有，用户管理也很繁琐，可能是因为官方下的蛋吧，百度一下docker私有仓库全是推荐这个的。
2、Apphouse： 国产的软件，功能比较花哨，可以监控cpu内存硬盘使用率，还可以管理dockerfile（不过dockerfile都在git上管理）。
3、Harbor： vmware公司的产品，功能朴素，但是支持仓库内容的迁移和复制，对于一个仓库来说可靠性是最重要的啊。所以支持备份比其他啥功能都重要。

总结：
个人使用的话可以使用Apphouse，功能比较多可以玩一玩。作为公用资源使用推荐Harbor，配上备份策略稳稳的。两种仓库都支持离线安装，安装都是install.sh 一个脚本。
下载地址：
Harbor：https://github.com/vmware/harbor
Apphouse：http://www.youruncloud.com/soft.html
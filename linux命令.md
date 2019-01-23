1.查看目录或文件大小
du -sh
du –shS
---------------------------------------------------------------------------------------------------------------
2.查看磁盘情况

df -h
---------------------------------------------------------------------------------------------------------------
3.查看用户列表
cat /etc/passwd|grep -v nologin|grep -v halt|grep -v shutdown|awk -F":" '{ print $1"|"$3"|"$4 }'|more
---------------------------------------------------------------------------------------------------------------
4.查看当前linux系统中登陆用户，并踢掉非法账户:
a、查看当前登录用户：
[root@localhost~]#who
root     pts/1        2010-08-09 08:05 (192.168.1.191)
kaifa    pts/2        2010-08-09 09:07 (192.168.1.191)
第一列是用户名；
第二列是连接的终端，tty表示显示器，pts表示远程连接；
第三列是登录时间。

b、查看登录用户行为：
[root@localhost ~]# w
 09:11:36 up 81 days, 13:12,  2 users,  load average: 0.30, 0.40, 0.20
USER     TTY      FROM              LOGIN@   IDLE   JCPU   PCPU WHAT
root     pts/1    192.168.1.191   08:05    0.00s  0.07s  0.00s w
kaifa    pts/2    192.168.1.191   09:07    3.00s  0.03s  0.02s vim kaifa.sh

users表示当前系统登录用户总数为2；
LOAD AVERAGE与后面的数字一起表示系统在过去1、5、10分钟内的负载程度，数值越小，系统负载越轻；

第二行构成了一个表格，共有8个栏目，分别显示各个用户正在做的事情及该用户所占用的系统资料。
USER：显示登陆用户账号名。用户重复登录，该账号也会重复出现。
TTY：用户登录所用终端。
FROM：显示用户在何处登录。
LOHIN@：是Login At的意思，表示登录进入系统时间。
JCPU：在某段时间内，所有与该终端相关的进程任务所耗费的CPU时间。
PCPU：指WHAT域的任务执行后耗费的CPU时间。
WHAT：表示当前执行的任务。

c、查看单个用户执行任务情况：
当登录系统用户很多的时候，可以在W后面加上某个用户名，来查看该用户执行任务的情况。
[root@localhost ~]# w kaifa
 09:12:26 up 31 days, 13:13,  2 users,  load average: 0.00, 0.00, 0.00
USER     TTY      FROM              LOGIN@   IDLE   JCPU   PCPU WHAT
kaifa    pts/2    192.168.1.191   09:07   53.00s  0.03s  0.02s vim kaifa.sh

d、查看登录用户历史：
[root@localhost ~]# last
kaifa    pts/2        192.168.1.191   Mon Aug  9 09:07   still logged in   
root     pts/1        192.168.1.191   Mon Aug  9 08:05   still logged in   
root     pts/1        192.168.1.191   Sun Aug  8 21:23 - 22:39  (01:15)    
root     pts/1        192.168.1.191   Sun Aug  8 02:14 - 07:51  (05:37)    
root     pts/3        192.168.1.191   Fri Aug  6 16:19 - 16:21  (00:01) 
wtmp begins Wed May 12 18:38:10 2010

e、查看单个用户登录历史：
[root@localhost ~]# last kaifa
kaifa    pts/2        192.168.1.191   Mon Aug  9 09:07   still logged in   
kaifa    pts/4        192.168.1.191   Thu Jul 29 14:25 - 16:56  (02:31)    
kaifa    pts/5        192.168.1.191   Fri Jul 23 18:49 - 18:50  (00:00)    
kaifa    pts/4        192.168.1.191   Fri Jul 23 18:49 - 18:49  (00:00)    
kaifa    pts/1        192.168.1.191   Wed Jul 21 18:01 - 21:02  (03:00)    
kaifa    pts/4        192.168.1.191   Wed Jul 21 13:56 - 18:01  (04:04)    
kaifa    pts/1        192.168.1.191   Tue Jul 20 17:07 - 17:46  (00:39)   
wtmp begins Wed May 12 18:38:10 2010

f、踢除某个不活动用户：
想踢除kaifa这个用户和他所有开启的程序
[root@localhost ~]# pkill -u kaifa
或
[root@localhost ~]#pkill –9 -t pts/1    结束pts/1进程所对应用户登录

注意：这个命令需要谨慎使用，因为这个用户所有操作都将立即截止并不保存。安全做法是先查看终端号，然后查看该终端执行的所有进程，根据进程号来停止服务。

安全剔除用户：
[root@localhost ~]# ps -ef |grep pts/2
[root@localhost ~]# kill -9 pid

---------------------------------------------------------------------------------------------------------------
5.查看所有登录用户的操作历史

        在linux系统的环境下，不管是root用户还是其它的用户只有登陆系统后用进入操作我们都可以通过命令history来查看历史记录，可是假如一台服务器多人登陆，一天因为某人误操作了删除了重要的数据。这时候通过查看历史记录（命令：history）是没有什么意义了（因为history只针对登录用户下执行有效，即使root用户也无法得到其它用户histotry历史）。那有没有什么办法实现通过记录登陆后的IP地址和某用户名所操作的历史记录呢？答案：有的。
通过在/etc/profile里面加入以下代码就可以实现：
PS1="`whoami`@`hostname`:"'[$PWD]'
history
USER_IP=`who -u am i 2>/dev/null| awk '{print $NF}'|sed -e 's/[()]//g'`
if [ "$USER_IP" = "" ]
then
USER_IP=`hostname`
fi
if [ ! -d /tmp/dbasky ]
then
mkdir /tmp/dbasky
chmod 777 /tmp/dbasky
fi
if [ ! -d /tmp/dbasky/${LOGNAME} ]
then
mkdir /tmp/dbasky/${LOGNAME}
chmod 300 /tmp/dbasky/${LOGNAME}
fi
export HISTSIZE=4096
DT=`date "+%Y-%m-%d_%H:%M:%S"`
export HISTFILE="/tmp/dbasky/${LOGNAME}/${USER_IP} dbasky.$DT"
chmod 600 /tmp/dbasky/${LOGNAME}/*dbasky* 2>/dev/null
.csharpcode, .csharpcode pre { font-size: small; color: black; font-family: consolas, "Courier New", courier, monospace; background-color: #ffffff; /*white-space: pre;*/ } .csharpcode pre { margin: 0em; } .csharpcode .rem { color: #008000; } .csharpcode .kwrd { color: #0000ff; } .csharpcode .str { color: #006080; } .csharpcode .op { color: #0000c0; } .csharpcode .preproc { color: #cc6633; } .csharpcode .asp { background-color: #ffff00; } .csharpcode .html { color: #800000; } .csharpcode .attr { color: #ff0000; } .csharpcode .alt { background-color: #f4f4f4; width: 100%; margin: 0em; } .csharpcode .lnum { color: #606060; }
source /etc/profile 使用脚本生效
退出用户，重新登录
上面脚本在系统的/tmp新建个dbasky目录，记录所有登陆过系统的用户和IP地址（文件名），每当用户登录/退出会创建相应的文件，该文件保存这段用户登录时期内操作历史，可以用这个方法来监测系统的安全性。
root@zsc6:[/tmp/dbasky/root]ls 
10.1.80.47 dbasky.2013-10-24_12:53:08 
root@zsc6:[/tmp/dbasky/root]cat 10.1.80.47 dbasky.2013-10-24_12:53:08
.csharpcode, .csharpcode pre { font-size: small; color: black; font-family: consolas, "Courier New", courier, monospace; background-color: #ffffff; /*white-space: pre;*/ } .csharpcode pre { margin: 0em; } .csharpcode .rem { color: #008000; } .csharpcode .kwrd { color: #0000ff; } .csharpcode .str { color: #006080; } .csharpcode .op { color: #0000c0; } .csharpcode .preproc { color: #cc6633; } .csharpcode .asp { background-color: #ffff00; } .csharpcode .html { color: #800000; } .csharpcode .attr { color: #ff0000; } .csharpcode .alt { background-color: #f4f4f4; width: 100%; margin: 0em; } .csharpcode .lnum { color: #606060; }
查看在12:53:08从10.1.80.47登录的root用户操作命令历史

---------------------------------------------------------------------------------------------------------------

一、从第3000行开始，显示1000行。即显示3000~3999行
cat filename | tail -n +3000 | head -n 1000
二、显示1000行到3000行
cat filename| head -n 3000 | tail -n +1000
注意两种方法的顺序
分解：
tail -n 1000：显示最后1000行
tail -n +1000：从1000行开始显示，显示1000行以后的
head -n 1000：显示前面1000行
三、用sed命令
sed -n '5,10p' filename 这样就可以只查看文件的第5行到第10行。

远程复制：

scp root@10.22.76.131:/usr/local/intellitest/mysql/mysql-5.7.19-1.el7.x86_64.rpm-bundle.tar  /usr/local/intellitest/mysql/mysql-5.7.19-1.el7.x86_64.rpm-bundle.tar

---------------------------------------------------------------------------------------------------------------
git reflog  #查看历史节点
git reset --hard origin/dev   #还原本地分支为 远程dev原点
git reset --hard HEAD@{1}     #还原为最新的第二个历史节点
---------------------------------------------------------------------------------------------------------------
mysql区分大小写查询
SELECT
	*
FROM
	t_aw_info
WHERE
	alias COLLATE UTF8_BIN LIKE '%aw_test%'
	
mysql不区分大小写查询
SELECT
	*
FROM
	t_aw_info
WHERE
	alias COLLATE UTF8_GENERAL_CI LIKE '%aw_test%'

按中文排序
SELECT * FROM testbot_aw_test.t_aw_info  order by convert(alias using gbk) asc;


mysql备份还原

mysqldump -h *.*.*.* -u root --password=root testbot_aw_pro > testbot_aw_pro.20180921.sql
zip testbot_aw_pro.20180921.zip testbot_aw_pro.20180921.sql
还原
CREATE DATABASE `testbot_aw_pro` DEFAULT CHARACTER SET utf8  DEFAULT COLLATE utf8_general_ci;
source testbot_aw_pro.20180608.sql

---------------------------------------------------------------------------------------------------------------
Linux下修改文件的编码格式：
linux-93:~ # file gqz.ini 
gqz.ini: UTF-8 Unicode text


linux-93:~ # iconv -f UTF-8 -t UTF-32 gqz.ini -o gqz01.ini


linux-93:~ # file gqz01.ini 
gqz01.ini: Unicode text, UTF-32, little-endian

iconv -l可以查看支持的文件格式类型
---------------------------------------------------------------------------------------------------------------

执行sh的时候可能报错"#!/bin/bash no such file or directory"，修复方法

chmod 777 start.sh

vi start.sh  ---> :set ff=unix --> :set nobomb ---> :wq

./start.sh


---------------------------------------------------------------------------------------------------------------

Linux文件及目录权限讲解

1	前言
Linux是一个多人多任务的操作系统。同时可以有多个用户登录上同一服务器工作，所以权限管理显的尤为的重要。
2	权限基本结构介绍
Linux 一般将文件和目录可操作的身份分为三种，分别是owner/group/others，每种身份都有read/write/execute 权限。
一般来说：
owner表示文件或者目录的最初创建者、group表示和owner有共同特性的一群用户、others是区别于owner和group用户的其他用户。
read权限对应的数字是4、write权限对应的数字是2、execute对应的数字是1，这个在chmod命令时需要使用到
3	文件权限介绍
3.1	设计场景：
scott、tom、jerry都是A组的成员，现在scott创建了一份test.log的文件，权限分配为：自己能读写执行，同组的成员可以读写，其他成员没有任何权限。
3.2	使用ll命令查看结果如下：
-	rwx           rw- ---. 1 scott  A  0 Jan  8 14:45 test.log
1    2  3    4   5                  6
3.3	结果说明(权限部分)
1、	是owner的权限标示
2、	是group的权限标示
3、	是others的权限标示
4、	owner的用户名
5、	group的组名
6、	文件的名称
3.4	权限具体作用
read                表示可以读取该文件的内容
   write     表示可以编辑该文件的内容
   execute  表示如果文件是可执行的，那么就有执行权限
4	目录权限介绍
4.1	使用ll命令查看结果如下：
d rwx       ---        ---        .  7       devdeploy          devdeploy 4096 Jan  6 18:44 devdeploy
1   2  3   4                                                5                                  6                                                                    7
4.2	结果说明(权限部分)
1、	d表示为目录类型
2、	是owner的权限标示
3、	是group的权限标示
4、	是others的权限标示
5、	owner的用户名
6、	group的组名
7、	目录的名称
4.3	权限具体作用
read                表示可以ls查看该目录的内容
   write     表示可以操作该目录下的任何文件(移动、删除、重命名)
execute            表示可以进入该目录
5	相关命令参考
ls –lrt                     列出当前目录下的所有文件及目录的详细信息，按最近修改的时间排序
chmod                    修改文件或者目录的权限命令
chown                    修改文件或者目录的所属主或者所属组的命令


---------------------------------------------------------------------------------------------------------------
前言
记下CentOS 7查看系统版本及查看机器位数x86-64的方法，由于不经常使用Linux，每当使用的时候就是安装软件，安装软件的时候就要选择安装包平台，是32位的还是64位的。这时候突然发现不知道怎么查，于是百度。虽然轻而易举百度出来，但仍旧没有自己的笔记看起来舒服。所以，还是记录下来。
辨识标准
首先要清楚什么样标识是32位的，什么样的是64位的。
PC server X86 系列
I386--I686 都是32位
x86_64 是 64位
查看位数命令
命令实在是不要太多，为了防止选择性障碍，一致选择第一种方式，后面的仅作为补充。
方法1：
[root@linuxidc ~]# uname -a
Linux linuxidc 3.10.0-327.18.2.el7.x86_64 #1 SMP Thu May 12 11:03:55 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux
方法2：显示系统程序信息
[root@linuxidc ~]# file /bin/ls
/bin/ls: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked (uses shared libs), for GNU/Linux 2.6.32, BuildID[sha1]=aa7ff68f13de25936a098016243ce57c3c982e06, stripped
方法3：
[root@linuxidc ~]# cat /proc/version
Linux version 3.10.0-327.18.2.el7.x86_64 (builder@kbuilder.dev.centos.org) (gcc version 4.8.3 20140911 (Red Hat 4.8.3-9) (GCC) ) #1 SMP Thu May 12 11:03:55 UTC 2016
方法4：
（32位的系统中int类型和long类型一般都是4字节，64位的系统中int类型还是4字节的，但是long已变成了8字节inux系统中可用"getconf WORD_BIT"和
"getconf LONG_BIT"获得word和long的位数。64位系统中应该分别得到32和64。）
[root@linuxidc ~]# getconf LONG_BIT
64
查看系统版本
方法1：
[root@linuxidc ~]#  lsb_release -a
LSB Version:    :core-4.1-amd64:core-4.1-noarch:cxx-4.1-amd64:cxx-4.1-noarch:desktop-4.1-amd64:desktop-4.1-noarch:languages-4.1-amd64:languages-4.1-noarch:printing-4.1-amd64:printing-4.1-noarch
Distributor ID: CentOS
Description:    CentOS Linux release 7.2.1511 (Core) 
Release:    7.2.1511
Codename:   Core
方法2：

[root@linuxidc ~]# cat /etc/os-release
NAME="CentOS Linux"
VERSION="7 (Core)"
ID="centos"
ID_LIKE="rhel Fedora"
VERSION_ID="7"
PRETTY_NAME="CentOS Linux 7 (Core)"
ANSI_COLOR="0;31"
CPE_NAME="cpe:/o:centos:centos:7"
HOME_URL="https://www.centos.org/"
BUG_REPORT_URL="https://bugs.centos.org/"

CENTOS_MANTISBT_PROJECT="CentOS-7"
CENTOS_MANTISBT_PROJECT_VERSION="7"
RedHat_SUPPORT_PRODUCT="centos"
REDHAT_SUPPORT_PRODUCT_VERSION="7"
方法3：
[root@linuxidc ~]# cat /etc/redhat-release
CentOS Linux release 7.2.1511 (Core) 
方法4：
[root@linuxidc ~]# rpm -q centos-release
centos-release-7-2.1511.el7.centos.2.10.x86_64
查看内核版本
方法1：
[root@linuxidc ~]# cat /proc/version
Linux version 3.10.0-327.18.2.el7.x86_64 (builder@kbuilder.dev.centos.org) (gcc version 4.8.3 20140911 (Red Hat 4.8.3-9) (GCC) ) #1 SMP Thu May 12 11:03:55 UTC 2016
方法2：
[root@linuxidc ~]# uname -a
Linux linuxidc 3.10.0-327.18.2.el7.x86_64 #1 SMP Thu May 12 11:03:55 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux

---------------------------------------------------------------------------------------------------------------
zlib安装

1.解压安装包
tar -xzvf  zlib-1.2.8.tar.gz
2.指定安装路径
./configure --prefix=/usr/local/zlib
3.编译
make
4.安装
make install
5.系统配置
cd /etc/ld.so.conf.d
vi zlib.conf 写入--prefix的值，即/usr/local/zlib
6.加载配置
ldconfig

---------------------------------------------------------------------------------------------------------------
安装jdk命令：
cd /

mkdir /java

cd /java

copy dk-8u77-linux-x64.tar.gz 到该目录
tar xzvf jdk-8u91-linux-x64.gz
vim /etc/profile


export JAVA_HOME=/java/jdk1.8.0_91
export CLASSPATH=$JAVA_HOME/lib/*.*
export PATH=$JAVA_HOME/bin:$PATH


source /etc/profile

验证：java -version
---------------------------------------------------------------------------------------------------------------
安装python：
1.下载包
2.进行configure
./configure --prefix=/opt/python
3.编译安装
make
make install
4.修改环境变量
vi /etc/profile ==>   export PATH=$PATH:/opt/python/bin:
source /etc/profile

注意：configure的时候会进行依赖包的检查，有的必要包可能系统没有，如zlib等，不过一样可以编译成功，但是缺少zlib，
会导致setuptools不能安装成功，也就影响了pip或其他包的安装，所以最好保证必要包都已经安装好了

---------------------------------------------------------------------------------------------------------------
/etc/profile、~/.bash_profile、~/.bashrc等几个文件的执行过程


（1）/etc/profile： 此文件为系统的每个用户设置环境信息,当用户第一次登录时,该文件被执行. 并从/etc/profile.d目录的配置文件中搜集shell的设置。
（2）/etc/bashrc: 为每一个运行bash shell的用户执行此文件.当bash shell被打开时,该文件被读取。
（3）~/.bash_profile: 每个用户都可使用该文件输入专用于自己使用的shell信息,当用户登录时,该文件仅仅执行一次!默认情况下,他设置一些环境变量,执行用户的.bashrc文件。
（4）~/.bashrc: 该文件包含专用于你的bash shell的bash信息,当登录时以及每次打开新的shell时,该该文件被读取。
 PS:　如果修改.bashrc后重新开个窗口 或者掉线再连，感觉语句失效，需要再次执行source .bashrc，则可以试试.bash_profile.
 
/etc/profile、~/.bash_profile等几个文件的执行过程可以参考下图：

         ----------登陆--------------
         |                          |
	 |                         登录shell
	 |                          |
	 |                         /etc/profile
   交互式非登录                     |
	 |                         /etc/profile.d               
	 |                          |
	 |                         ~/.bash_profile
	 |                          |
	 |                         ~/.bash_login
         |                          |
	~/.bashrc     <----        ~/.profile

---------------------------------------------------------------------------------------------------------------
linux每次登陆都要 source ~/.bashrc

问题：
有时候修改了.bashrc文件后，每次登录都得重新执行source .bashrc才行。
或者用其他软件类似mobaXterm通过ssh终端连接时，没有ll等命令，也要执行source .bashrc才可以。

解决方法：
1）每次登录都执行一下，这是可以的
2）在当前用户目录，增加一个.profile文件，增加以下内容

-c代码
01
# if running bash
02
if [ -n "$BASH_VERSION" ]; then
03
    # include .bashrc if it exists
04
    if [ -f "$HOME/.bashrc" ]; then
05
    . "$HOME/.bashrc"
06
    fi
07
fi
08
 
09
# set PATH so it includes user's private bin if it exists
10
if [ -d "$HOME/bin" ] ; then
11
    PATH="$HOME/bin:$PATH"
12
fi
---------------------------------------------------------------------------------------------------------------
gcc 4.9.4 手动安装指南  

摘要：gcc 4.9.4 手动编译安装指南
C++11 在 gcc 4.9 之后才算支持的比较完善，因此打算将当前 Linux 服务器上的 gcc （4.8.3）升级一下。

一番折腾之后，总结如下：

1.  download http://ftp.gnu.org/gnu/gcc/gcc-4.9.4/gcc-4.9.4.tar.bz2

2.  tar xjvf gcc-4.9.4.tar.bz2

3.  cd gcc-4.9.4

    ./contrib/download_prerequisites (此操作需要联网，如不能联网使用下面步骤)

    download packages below, put them under gcc-4.9.4

    http://gcc.gnu.org/pub/gcc/infrastructure/mpfr-2.4.2.tar.bz2

    http://gcc.gnu.org/pub/gcc/infrastructure/gmp-4.3.2.tar.bz2

    http://gcc.gnu.org/pub/gcc/infrastructure/mpc-0.8.1.tar.gz

    http://gcc.gnu.org/pub/gcc/infrastructure/isl-0.12.2.tar.bz2

    http://gcc.gnu.org/pub/gcc/infrastructure/cloog-0.18.1.tar.gz

    tar xjvf mpfr-2.4.2.tar.bz2

    tar xjvf gmp-4.3.2.tar.bz2

    tar xzvf mpc-0.8.1.tar.gz

    tar xjvf isl-0.12.2.tar.bz2

    tar xzvf cloog-0.18.1.tar.gz

    ln -s mpfr-2.4.2 mpfr

    ln -s mpc-0.8.1 mpc

    ln -s gmp-4.3.2 gmp

    ln -s cloog-0.18.1 cloog

    ln -s isl-0.12.2 isl

4.  ./configure --enable-checking=release --enable-languages=c,c++ --disable-multilib

5.  make -j4

6.  make install
---------------------------------------------------------------------------------------------------------------
centos 6.5 Gcc和g++手动安装流程如下所示：

下载地址：http://vault.centos.org/6.5/os/x86_64/Packages

http://mirrors.163.com/centos/6/os/x86_64/Packages/
http://mirrors.aliyun.com/centos/7/os/x86_64/Packages/

rpm -ivh ppl-0.10.2-11.el6.x86_64.rpm
rpm -ivh cloog-ppl-0.15.7-1.2.el6.x86_64.rpm
rpm -ivh mpfr-2.4.1-6.el6.x86_64.rpm
rpm -ivh cpp-4.4.7-4.el6.x86_64.rpm --force
rpm -ivh kernel-headers-2.6.32-431.el6.x86_64.rpm
rpm -ivh glibc-headers-2.12-1.132.el6.x86_64.rpm --force
rpm -ivh glibc-devel-2.12-1.132.el6.x86_64.rpm --force
rpm -ivh gcc-4.4.7-4.el6.x86_64.rpm --force
rpm -ivh libstdc++-devel-4.4.7-4.el6.x86_64.rpm
rpm -ivh gcc-c++-4.4.7-4.el6.x86_64.rpm

或

rpm -ivh *.rpm --force  --nodeps

说明：--force参数是试用于冲突时候强制替换的，不一定都需要

./configure –prefix=/usr/local/python –with-zlib=/usr/local/zlib
---------------------------------------------------------------------------------------------------------------

配置yum镜像地址：
vi /etc/yum.repos.d/CentOS-Base.repo 
---------------------------------------------------------------------------------------------------------------
linux 下mysql安装：

本文操作系统: CentOS 7.2.1511 x86_64
MySQL 版本: 5.7.13

1、卸载系统自带的 mariadb-lib
[root@centos-linux ~]# rpm -qa|grep mariadb
mariadb-libs-5.5.44-2.el7.centos.x86_64
[root@centos-linux ~]# rpm -e mariadb-libs-5.5.44-2.el7.centos.x86_64 --nodeps

2、下载 rpm 安装包
[root@centos-linux ~]# wget http://dev.mysql.com/get/Downloads/MySQL-5.7/mysql-5.7.13-1.el7.x86_64.rpm-bundle.tar
然后解压
[root@centos-linux ~]# ls
mysql-5.7.13-1.el7.x86_64.rpm-bundle.tar
[root@centos-linux ~]# tar xvf mysql-5.7.13-1.el7.x86_64.rpm-bundle.tar
3、安装
[root@centos-linux ~]# rpm -ivh mysql-community-common-5.7.13-1.el7.x86_64.rpm
[root@centos-linux ~]# rpm -ivh mysql-community-libs-5.7.13-1.el7.x86_64.rpm
[root@centos-linux ~]# rpm -ivh mysql-community-client-5.7.13-1.el7.x86_64.rpm
[root@centos-linux ~]# rpm -ivh mysql-community-server-5.7.13-1.el7.x86_64.rpm
4、配置/etc/my.cnf
# For dvice on how to change settings please see
[client]
default-character-set=utf8
[mysql]
default-character-set=utf8
#socket=/data/mysql/mysql.sock
[mysqld]
character-set-server=utf8
collation-server=utf8_general_ci
max_allowed_packet = 128M
group_concat_max_len=10240
ngram_token_size = 4

sql-mode="STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION"
#slow_query_log=1
#slow_query_log_file=/tmp/mysql_slow_querys.log
#long_query_time=3
#log-queries-not-using-indexes
log-slow-admin-statements

query_cache_size = 40M
query_cache_type = ON
#
# Remove leading # and set to the amount of RAM for the most important data
# cache in MySQL. Start at 70% of total RAM for dedicated server, else 10%.
# innodb_buffer_pool_size = 128M
#
# Remove leading # to turn on a very important data integrity option: logging
# changes to the binary log between backups.
# log_bin
#
# Remove leading # to set options mainly useful for reporting servers.
# The server defaults are faster for transactions and fast SELECTs.
# Adjust sizes as needed, experiment to find the optimal values.
# join_buffer_size = 128M
# sort_buffer_size = 2M
# read_rnd_buffer_size = 2M
datadir=/var/lib/mysql
#datadir=/data/mysql
socket=/var/lib/mysql/mysql.sock
#socket=/data/mysql/mysql.sock

# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links=0

log-error=/var/log/mysqld.log
pid-file=/var/run/mysqld/mysqld.pid
#[mysqladmin]
#socket=/data/mysql/mysql.sock
#password=root
#[mysqldump]
#socket=/data/mysql/mysql.sock
5、数据库初始化
mysqld --initialize --user=mysql
6、查看系统生成的数据库密码
root@centos-linux ~]# cat /var/log/mysqld.log
2016-07-16T07:56:38.282824Z 0 [Warning] TIMESTAMP with implicit DEFAULT value is deprecated. Please use --explicit_defaults_for_timestamp server option (see documentation for more details).
2016-07-16T07:56:38.422114Z 0 [Warning] InnoDB: New log files created, LSN=45790
2016-07-16T07:56:38.449315Z 0 [Warning] InnoDB: Creating foreign key constraint system tables.
2016-07-16T07:56:38.457910Z 0 [Warning] No existing UUID has been found, so we assume that this is the first time that this server has been started. Generating a new UUID: d3261dbf-4b2a-11e6-86ef-001c4260563f.
2016-07-16T07:56:38.458976Z 0 [Warning] Gtid table is not ready to be used. Table 'mysql.gtid_executed' cannot be opened.
2016-07-16T07:56:38.459524Z 1 [Note] A temporary password is generated for root@localhost: hm9dKgzQdm:W
7、修改 root 密码，支持局域网访问
[root@centos-linux ~]# systemctl start mysqld
[root@centos-linux ~]# mysql -uroot -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 2
Server version: 5.7.13

Copyright (c) 2000, 2016, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql>ALTER USER 'root'@'localhost' IDENTIFIED BY 'new_password';
mysql>grant all privileges on *.* to 'root'@'%' identified by 'new_password' with grant option;
mysql>flush privileges;


---
mysqldump -h 10.64.77.160 -u root --password=root xxxxx > xxx20180608.sql
zip xxx20180608.zip xxx20180608.sql
还原
CREATE DATABASE `xxxx` DEFAULT CHARACTER SET utf8  DEFAULT COLLATE utf8_general_ci;
source xxx20180608.sql
---------------------------------------------------------------------------------------------------------------
mysql主从配置
#启动mysql服务
"D:\WorkTools\database\mysql-5.1.65-a\bin\mysqld" --defaults-file="D:\WorkTools\database\mysql-5.1.65-a\my-small.ini" --skip-external-locking

"D:\WorkTools\database\mysql-5.1.65-b\bin\mysqld" --defaults-file="D:\WorkTools\database\mysql-5.1.65-b\my-small.ini" --skip-external-locking
#配置mysql-5.1.65-a

#my.ini/my.cnf

log-bin = mysql-bin
server-id = 2
innodb_flush_log_at_trx_commit = 1
sync_binlog = 1
binlog_do_db = test
binlog_ignore_db = mysql

-- 设置用户,给master_2复制用
GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'master_2'@'10.169.107.58' IDENTIFIED BY 'master_2'; 


#配置mysql-5.1.65-b

#my.ini/my.cnf

log-bin = mysql-bin
server-id = 2
innodb_flush_log_at_trx_commit = 1
sync_binlog = 1
binlog_do_db = test
binlog_ignore_db = mysql

-- 设置用户,给master_1复制用
CREATE USER master_2@'10.169.107.58' IDENTIFIED BY 'master_1';

GRANT REPLICATION SLAVE ON *.* TO master_2@'10.169.107.58' IDENTIFIED BY 'master_1';

#锁定数据库表
FLUSH TABLES WITH READ LOCK

#解
unlock tables

set global general_log=on;


---------------------------------------------------------------------------------------------------------------
压缩与解压命令
01-.tar格式
解包：[＊＊＊＊＊＊＊]$ tar xvf FileName.tar
打包：[＊＊＊＊＊＊＊]$ tar cvf FileName.tar DirName（注：tar是打包，不是压缩！）

02-.gz格式
解压1：[＊＊＊＊＊＊＊]$ gunzip FileName.gz
解压2：[＊＊＊＊＊＊＊]$ gzip -d FileName.gz
压 缩：[＊＊＊＊＊＊＊]$ gzip FileName

03-.tar.gz格式
解压：[＊＊＊＊＊＊＊]$ tar zxvf FileName.tar.gz
压缩：[＊＊＊＊＊＊＊]$ tar zcvf FileName.tar.gz DirName

04-.bz2格式
解压1：[＊＊＊＊＊＊＊]$ bzip2 -d FileName.bz2
解压2：[＊＊＊＊＊＊＊]$ bunzip2 FileName.bz2
压 缩： [＊＊＊＊＊＊＊]$ bzip2 -z FileName

05-.tar.bz2格式
解压：[＊＊＊＊＊＊＊]$ tar jxvf FileName.tar.bz2
压缩：[＊＊＊＊＊＊＊]$ tar jcvf FileName.tar.bz2 DirName

06-.bz格式
解压1：[＊＊＊＊＊＊＊]$ bzip2 -d FileName.bz
解压2：[＊＊＊＊＊＊＊]$ bunzip2 FileName.bz

07-.tar.bz格式
解压：[＊＊＊＊＊＊＊]$ tar jxvf FileName.tar.bz

08-.Z格式
解压：[＊＊＊＊＊＊＊]$ uncompress FileName.Z
压缩：[＊＊＊＊＊＊＊]$ compress FileName

09-.tar.Z格式
解压：[＊＊＊＊＊＊＊]$ tar Zxvf FileName.tar.Z
压缩：[＊＊＊＊＊＊＊]$ tar Zcvf FileName.tar.Z DirName

10-.tgz格式
解压：[＊＊＊＊＊＊＊]$ tar zxvf FileName.tgz

11-.tar.tgz格式
解压：[＊＊＊＊＊＊＊]$ tar zxvf FileName.tar.tgz
压缩：[＊＊＊＊＊＊＊]$ tar zcvf FileName.tar.tgz FileName

12-.zip格式
解压：[＊＊＊＊＊＊＊]$ unzip FileName.zip
压缩：[＊＊＊＊＊＊＊]$ zip FileName.zip DirName

13-.lha格式
解压：[＊＊＊＊＊＊＊]$ lha -e FileName.lha
压缩：[＊＊＊＊＊＊＊]$ lha -a FileName.lha FileName

14-.rar格式
解压：[＊＊＊＊＊＊＊]$ rar a FileName.rar
压缩：[＊＊＊＊＊＊＊]$ rar e FileName.rar     
rar请到：http://www.rarsoft.com/download.htm 下载！
解压后请将rar_static拷贝到/usr/bin目录（其他由$PATH环境变量
指定的目录也行）：[＊＊＊＊＊＊＊]$ cp rar_static /usr/bin/rar

---------------------------------------------------------------------------------------------------------------

Ruby 安装 - Linux


注意：在安装之前，请确保您有 root 权限。

1 源码安装
下载最新版的 Ruby 压缩文件。请点击这里下载。
下载 Ruby 之后，解压到新创建的目录下：
$ tar -xvzf ruby-2.2.3.tgz    
$ cd ruby-2.2.3
现在，配置并编译源代码，如下所示：
$ ./configure
$ make
$ sudo make install
安装后，通过在命令行中输入以下命令来确保一切工作正常：
$ruby -v
ruby 2.2.3……
如果一切工作正常，将会输出所安装的 Ruby 解释器的版本，如上所示。如果您安装了其他版本，则会显示其他不同的版本。

2 自动安装 Ruby
如果您的计算机已经连接到 Internet，那么最简单安装 Ruby 的方式是使用 yum 或 apt-get。在命令提示符中输入以下的命令，即可在您的计算机上安装 Ruby。

$  sudo yum install ruby    # CentOS, Fedora, 或 RHEL 系统

或

sudo apt-get install ruby-full # Debian 或 Ubuntu 系统
如果你是苹果系统，可以使用 brew 命令安装：

$ brew install ruby

使用 RVM 安装 Ruby
RVM 能在系统中安装和管理多个 Ruby 版本。同时还能管理不同的 gem 集。支持 OS X、Linux 和其它类 UNIX 操作系统。

3 安装 RVM
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
$ curl -sSL https://get.rvm.io | bash -s stable
然后，载入 RVM 环境（新开 Termal 就不用这么做了，会自动重新载入的）

$ source ~/.rvm/scripts/rvm
检查一下是否安装正确

$ rvm -v
rvm 1.22.17 (stable) by Wayne E. Seguin <wayneeseguin@gmail.com>, Michal Papis <mpapis@gmail.com> [https://rvm.io/]
用 RVM 安装 Ruby 环境
列出已知的 ruby 版本:

$ rvm list known
可以选择现有的 rvm 版本来进行安装（下面以 rvm 2.4.2 版本的安装为例）

$ rvm install 2.4.2
同样继续等待漫长的下载，编译过程，完成以后，Ruby, Ruby Gems 就安装好了。

4 rvm 常用命令
查询已经安装的 ruby

$ rvm list
卸载一个已安装版本

$ rvm remove 1.9.2
设置 Ruby 版本

RVM 装好以后，需要执行下面的命令将指定版本的 Ruby 设置为系统默认版本

$ rvm 2.0.0 --default
同样，也可以用其他版本号，前提是你有用 rvm install 安装过那个版本

这个时候你可以测试是否正确

$ ruby -v
ruby 2.0.0p247 (2013-06-27 revision 41674) [x86_64-darwin13.0.0]

$ gem -v
2.1.6
这有可能是因为 Ruby 的默认源使用的是 cocoapods.org，国内访问这个网址有时候会有问题，网上的一种解决方案是将远替换成 ruby-china 的，替换方式如下：

$ gem source -r https://rubygems.org/
$ gem source -a https://gems.ruby-china.org
要想验证是否替换成功了，可以执行：

$ gem sources -l  
正常的输出结果：

*** CURRENT SOURCES ***

https://ruby.taobao.org
　
请确保只有 gems.ruby-china.org

$ gem install rails
如果你使用 Gemfile 和 Bundle (例如：Rails 项目)

你可以用 Bundler 的 Gem 源代码镜像命令。

$ bundle config mirror.https://rubygems.org https://gems.ruby-china.org
这样你不用改你的 Gemfile 的 source。

source 'https://rubygems.org/'
gem 'rails', '4.1.0'
...　

---------------------------------------------------------------------------------------------------------------
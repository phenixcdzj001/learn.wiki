http://www.cnblogs.com/fsjohnhuang/p/4094777.html
https://blog.csdn.net/a724888/article/details/60871077

https://linlshare.github.io/2018/12/04/it/java/persistence/JPA/
https://docs.spring.io/spring-data/mongodb/docs/2.0.14.RELEASE/reference/html/#mongo-template
https://www.cnblogs.com/embraceU/p/9235318.html
https://www.ibm.com/developerworks/cn/websphere/library/techarticles/1012_zhangt_saml/1012_zhangt_saml.html

tomcat漏洞：基于jsessionId的Dos攻击  

背景：

当我们的客户端第一次请求到服务器连接，tomcat会创建一个Session，并生成一个与该Session相关联的JSESSIONID返回给客户端，客户端会保存这个JSESSIONID，并生成一个与该JSESSIONID关联的Cookie，第二次请求的时候，会把该Cookie（包含JSESSIONID）一起发送给服务器端，这次服务器发现这个请求有了Cookie，便从中取出JSESSIONID，然后根据这个JSESSIONID找到对应的Session，这样便把Http的无状态连接变成了有状态的连接。

但如果每次我们每次发送错误的JSESSIONID到服务端，tomcat会校验，然后每次会重新生成一个新的JSESSIONID返回给客户端。一旦出现大量恶意报文高并发的向服务端发送错误的JSESSIONID时，服务器会不停处理这些请求并生成大量JSESSIONID，导致内存无法释放，最终内存溢出、拒绝服务。


复现：

登录到系统，抓取一个有效业务请求，将其放置Burpsuite的Intruder中，将JSESSIONID设置为变量，然后调整并发数，开始泛红攻击


再开两台执行机，将burpsuite的intruder的线程开到800后，调这个接口,检查对应的服务器,可以明显看到该进程的CPU使用率升的非常高

修复：

server.xml中Context标签对中加入cookies="false"，并将web.xml中session-config中的tracking-mode注释掉。

再通过可视化,看到GC非常高,CPU难以回收,跑了几分钟之后,服务器内存溢出

https://www.cnblogs.com/unixshell/p/3451218.html
第一部分：LINUX基本常识简介

1. shell
   shell是一个命令行解释器，它读取用户输入，然后执行命令。
   常用的shell有：
• Bourne shell, /bin/sh
• C shell, /bin/csh
• KornShell, /bin/ksh
   Bourne shell应用最为广泛，所有Unix系统几乎都应用此shell；
   C shell是在伯克利开发的，所有BSD版本都提供这种shell；
   KornShell在大多数U N I X系统上运行，是Bourne shell的后继者；



2 文件和目录
Unix文件系统是目录和文件的一种层次安排，目录的起点称为根（root）
     其名字是一个字符/。
文件名中不能出现的字符只有两个，斜线( / )和空操作符（n u l l），斜线
     分隔构成路径名的各文件名，空操作符则终止一个路径名。 当创建一个 
     新目录时，自动创建了两个文件名： . (称为点)和. . (称为点-点)。点引用当前目录，点-点则引用父目录。
0个或多个以斜线分隔的文件名序列构成路径名，以斜线开头的路径名称
     为绝对路径名，否则称为相对路径名。


/  :根
/boot  :系统启动时的内核文件，模块映像等。
/bin : 普通用户可执行的命令文件夹
/etc : 系统配置目录及文件
/dev  :设备文件
/home : 普通用户主目录 (独立分区)
/lib : C库文件，内核驱动模块。
/mnt : 安装额外文件系统时的目录
/opt : 安装给所有用户使用的文件或程序
/root : 超级用户的主目录
/sbin : 超级用户使用的命令目录
/tmp : 存放临时文件
/usr : 存放应用程序，占用磁盘最大的目录。
/var :存放系统中经常变化的文件，如日志 。


3  输入和输出
文件描述符是一个小的非负整数，内核用以标识一个特定进程正在访问的文件。
按惯例，每当运行一个新程序时，所有的shell都为其打开三个文件描述符：标准输入(0)、标准输出(1)、以及标准出错(2)。
函数open，read，write，lseek以及close提供了不用缓存的I/O。这些函数都用文件描述符进行工作。
标准I/O函数提供一种对不用缓存的I/O函数的带缓存的界面。这些函数与流相结合对文件进行工作。

4  程序和进程
程序是存放在磁盘文件中的可执行文件。使用6个exec函数中的一个由内核将程序读入存储器，并使其执行。
程序的执行实例被称为进程。每个Unix进程都一定有一个唯一的数字标识符，称为进程ID，进程ID总是一非负整数。
有三个用于进程控制的主要函数： fork,exec和waitpid。

5  出错处理
当unix函数出错时，往常返回一个负值，而且整型变量errno通常设置为具有特定信息的一个值。
文件<errno.h>中定义了变量errno以及可以赋与它的各种常数。例如，若errno等于常数EACCES,这表示产生了权限问题。
对于errno应当知道两条规则:
第一条规则是：如果没有出错，则其值不会被一个例程清除。因此，仅当函数的返回值指明出错时，才检验其值。
第二条是：任一函数都不会将errno值设置为0，在<errno>中定义的所有常数都不为0。

6  用户标识  
通常每个用户有一个唯一的用户ID，用户ID为0的用户为超级用户。
组ID——多个用户有相同的组ID，这种机制允许同组的各个成员之间共享资源(例如文件)。
添加组ID——一个用户可以属于最多至16个另外的组。

7  信号
信号是通知进程已发生某种条件的一种技术，进程如何处理信号有三种选择：(1) 忽略该信号；(2) 按系统默认方式处理；(3) 提供一个函数，信号发生时则调用该函数。
很多条件会产生信号，比如：输入ctrl+c，它被用于中断当前运行进程;另一种产生信号的方法是调用kill函数。在一个进程中调用此函数可向另一个进程发送一个信号。
信号会导致进程被中断，类似于CPU被外部的硬件中断一样。

8  Unix标准及实现
ANSI C标准的意图是提供C程序的可移植性，此标准不仅定义了C程序设计语言的语法和语义，也定义了其标准库。
POSIX是一个由IEEE(电气和电子工程师学会)制订的标准族。POSIX的意思是计算机环境的可移植操作系统接口。
X/Open是一个国际计算机制造商组织。它提出了一个7卷本可移植性指南X/Open Portability Guide （ X/Open可移植性指南）第3版〔 X/Open 1989〕，我们将其称之为XPG3。

----------------------------------------------------------------------------------------------

第二部分：文件I/O访问

1    文件的访问方式
Unix中关于文件的访问方式 ，总体上可以分为两类：
①以文件描述符对文件进行的存储和调用；
②围绕流对文件进行存储和调用。
不带缓存的I/O函数对文件的描述符进行调用达到对文件进行操作的目的，耗费的CPU时间长；标准I/O函数围绕流对文件进行存储和调用，是一种带缓存的函数，输入的数据先存入内存中，当填满缓存或者刷新一个流时才将数据写到磁盘上
问题：为什么不带缓存的函数耗费的CPU时间长？
为了回答这一问题，首先需要了解缓存。

缓存：目的是尽可能的减少使用不带缓存的I/O函数，提高运行效率；对于标准I/O流来说，缓存可以进行自动的缓存管理，所以标准I/O无需担心选取最佳的缓存长度。
标准I/O提供了三种类型的缓存：
     ①全缓存；就是在填满标准I/O缓存后才进行实际I/O操作，第一次执行I/O操作时，相关函数调用malloc获得需使用的内存。对于驻在磁盘上的文件，通常采用全缓存
    ②行缓存；在标准输入或者输出遇到新行符时，才执行实际I/O操作，对于涉及到终端的I/O操作，一般使用行缓存
    ③不带缓存；标准I/O对于单个字符进行不带缓存的操作。
                
2   不带缓存的I/O函数  
int open (const char*pathname,int oflag);
int creat （const char *pathname,mode_t mode);
int  close(int filedes);
off_t lseek(int filedes, off_t offset, int whence);
ssize_t read(int filedes,void*buff,size_t nbytes);
ssize_t write(int filedes,const void*buff,size_t nbytes);
下来对典型函数open和lseek做一个具体的介绍；
open (const char*pathname,int oflag);  
    功能：打开一个文件。oflag由下面一个或者多个进行或运算构成
    O_RDONLY, O_WRONLY,O_RDWR三个中指定一个；
   下列选项可选：
    O_APPEND，每次写时都加到文件的尾端；
    O_TRUNC,    如果此文件存在，而且为只读或者只写成功打开，则将其截短为 0
    O_NOCTTY,如果pathname指的是终端设备，则不将此设备分配作为此进程的控制终端；
    O_NONBLOCK,如果pathname指的是一个FIFO，一个块特殊文件或一个字符特殊文件，则此选项为此文件的本次打开操作和后续的I/O操作设置非阻塞方式。

off_t lseek(int filedes, off_t offset, int whence);
                功能：求当前文件的文件位移量。参数offset的解释与whence的取值有关：
    ①若whence=SEEK_SET，将该文件的位移量设置为距文件开始处off_set个字节
    ②若whence=SEEK_CUR,将该文件的位移量设置为当前位置加offset,offset可为正或者负
    ③若whence=SEEK_END,将该文件的位移量设置为文件长度加offset,offset可为正或者负
     注意：当位移量为非负值整数时，表示它是一个普通文件，但是某些设备允许位移量为负值，故判断返回值时，采用是否等于-1进行判断。

举例，采用lseek函数创建一个具有空洞的文件
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include “ourhdr.h”
char  buf1[ ] = “abcdefghij”
char  buf2[ ] = “ABCDEFGHIJ”    //  定义两种字符数组
main  (void)
{
int    fd;
if   ((fd = creat (“fifle.hole”,FIFE_MODE ))<0)
  err_sys(“creat error”);
if   (write( fd , buf1 , 10) != 10)                 //此时的文件位移量为10
   err_sys(“write error”);    
if    (lseek ( fd , 40 ,SEEK_SET) == -1)         //此时文件位移量为40
    err_sys(“lseek error”);    
 if  (write ( fd , buf2 , 10) != 10)          //c此时文件位移量为50
   err_sys(“buf2 write error”);
   exit(0);
}
可以知道，文件file.hole创建成功的话前10个元素为abcdefghij，而第11个到第
39个元素为0，后10个元素为ABCDEFGHIJ。

标准I/O函数（带缓存）
打开一个标准I/O流：
FILE*fopen(const char*pathname,const char *type);
FILE*freopen(const char*pathname,const char *type,FILE*fp); 
FILE*fdopen(int filedes,const char*type);
流结构包含的内容：实际文件描述符，指向缓存的指针，缓存的长度，缓存中的实际字节数等。

参数type指定对该I/O流的读写方式：

type               说明
r或rb           为读而打开
w或wb                       使文件长度为0，或为写而创建
a或ab          添加；为在文件尾写而打开，或为写而创建
r+或r+b或rb+ 为读和写而打开
w+或w+b或wb+           使文件长度为0，或为读和写而打开
a+或a+b或ab+               为文件读和写而打开或创建

关闭一个打开的流： int   fclose(FILE*fp);
读和写流：
一次读一个字符                                 一次写一个字符                 
int getc(FILE*fp);           ——               int putc(intc,FILE*fp); 
int fgetc(FILE*fp);          ——               int fputc(intc,FILE*fp); 
int getchar(void);           ——               int putchar(int c);
一次读一行字符                                    一次写一行字符
char*fgets(char*buf,int n.FILE*fp); ——int fputs(const char*str,FILE*fp);
char*gets(char*buf);                       ——int puts(const char*str);  
注意：getc和fgetc的区别是getc可被实现为宏，而fgetc则不能实现为宏,调用fgetc所需时间很可能长于调用getc,因为调用函数通常所需的时间长于调用宏。gets不建议使用，因为未指明名缓存长度n，会造成缓存越界：1988年的因特网蠕虫事件就是由此函数导致的。


4  格式化I/O
格式化输出：
int   printf   (const char*format ,…);
int   fprintf(FILE *fp,  const  char  *format,…);
int   sprintf(char*buf,  const  char * format,…);
printf将格式化数据写到标准输出；fprintf写至指定的流；sprintf将格式化的字符送入数组buf中。
格式化输入：
int   scanf  (const   char*format ,…);
int   fscanf(FILE *fp,  const  char  *format,…);
int  sscanf(char*buf,  const  char * format,…);


5  高级I/O：阻塞式I/O
阻塞I/O：下面介绍几种可能会使进程阻塞的情况
如果数据并不存在，则读文件可能会使调用者永远阻塞
如果数据不能立即被接受，则发送此数据的进程可能会永远阻塞
在某些条件发生之前，打开文件会被阻塞，例如若以只写方式打开FIFO，那么在没有其他进程已用读方式打开该FIFO时也要等待
对已经加上强制性记录锁的文件进行读、写
某些ioctl操作，和select调用。
某些进程间通信函数

I/O多路转接
首先看一段程序如下：
while    ((n = read (STDIN_FILENO,buf,BUFSIZE)) > 0)
          if    (write(STDOUT_FILENO,buf,n) != n)
                  err_sys(write error);
此处为阻塞I/O，当此段代码读一个文件描述符然后写入另一个文件描述符时，没有任何问题，但是当要求读两个或者更多文件描述符时，就会出现其中有的文件描述符的数据得不到及时处理。
解决方法：使用非阻塞I/O，对第一个描述符进行处理，无数据立即返回，然后对第二个描述符进行处理，等待若干秒接着去执行第一个描述符，此种方式称为轮询；
缺点：浪费大量CPU时间去执行误用操作，此处两个描述符暂可行，但是若更多，则避免使用

I/O多路转接基本思想：先构造一张有关描述符的表，然后调用一个函数，它要到这些描述符中检查，若有一个描述符准备好进行I/O就返回。在返回时，它告诉进程哪一个描述符已准备好可以进行I / O。
int  select(int maxfdp1,  fd_set  readfds,  fd_set  writefds,  fd_set exceptfds,  struct  timeval *tvptr);
功能：测试描述符集。返回已经准备好的描述符的数量和哪一个描述符已准备好读，写或异常。
参数说明：先看最后一个参数tvptr，此参数指向一个结构，结构定义如下：
struct timeval{
       long  tv_sec;   //秒
       long  tv_usec;  //毫秒
}

对于tvptr解释如下：① tvptr == NULL，永远等待，当有描述符准备好或者捕捉到信号返回；② tvptr ->tv_sev == 0 ＆＆ tvptr ->tv_usev == 0 ,完全不等待，测试所有描述符后立即返回；③ tvptr ->tv_sev != 0 || tvptr ->tv_usev != 0 ,等待指定的秒数或者微秒数，有描述符准备好或超时则返回（超时返回0）；
readfds,writefds和exceptfds是指向描述符集的指针，这三个描述符集说明了我们关心的可读、可写或处于异常条件的各个描述符，数据类型为fd_set;
对于数据fd_set可以进行的操作为(a)分配一个这种类型的变量；(b)将这种类型的一个变量赋与同类型的另一个变量；(c)对于这种类型的变量使用下列四个宏
FD_ZERO(fd_set *fdset);                 //清空；
FD_SET(int  fd , fd_set  *fdset);     //添加fd;
FD_CLR(int  fd,  fd_set  *fdset);        //  删除fd;
FD_ISSET(int  fd,  fd_set  *fdset);        //检测fd;


举例：分析下列代码理解select函数
fd_set  readset,  writeset;  //定义变量
FD_ZERO (＆readset);        // 清空变量内容
FD_ZERO (＆writeset );
FD_SET(0,＆readset);       //设置readset第1位
FD_SET(3,＆readset);       //…….4…….
FD_SET(1,＆writeset);      //…writeset…2位
FD_SET(2,＆writeset);      //……3…
select(4,＆readset,＆writeset,NULL,NULL);


select第一个参数maxfdp1的意思是“最大f d加1”。

         fd0  fd1  fd2 fd3 ...
readset:  1    0    0   1
                        |-> 
writeset: 0    1    1   0
                        (注:maxfdp1=4)
                                                                                                
int poll(struct  pollfd  fdarray[ ], unsigned  long nfds, int  timeout);
功能：同select，测试描述符集。返回已经准备好的描述符的数量和哪一个描述符已准备好读，写或异常。只是调用形式不一样。
poll不是为每个条件构造一个描述符集，而是构造一个pollfd结构数组，此数组元素指定描述符编号和发生事件；结构如下：
      struct pollfd {
                int  fd; 
                short   events;             //告诉内核我们关心的事件
                short    revents；        //内核返回所发生的事件
            };
      nfds说明了数组中的元素个数；


timeout如同select一样，有三种不同的情形：①timeout == INFTIM,永远等待，当所指定的描述符中的一个已准备好，或捕捉到一个信号则返回；②timeout == 0 不等待。测试所有描述符并立即返回；③timeout > 0 等待timeout毫秒。



存储映射I/O：存储映射I/O使一个磁盘文件与存储空间中的一个缓存相映射，当从缓存中取数据，就相当于读文件中的相应字节。与其类似，将数据存入缓存，则相应字节就自动地写入文件。

目的：可以在不使用read和write的情况下执行I/O。



caddr_t  mmap(caddr_t addr, size_t  len,int  prot,int  flag,int filedes,off_t  off) ;
功能：将一个给定的文件映射到一个存储区域中。返回映射区的起始地址；
addr参数用于指定映射存储区的起始地址，filedes指定要被映射文件的描述符，len是映射的字节数，off是要映射字节在文件中的起始位移量，flag参数说明映射存储区的多种属性,prot说明存储区的保护要求。
int munmap(caddr_t addr,size_t len) ;
功能：此函数删除存储映射区。
注意：关闭文件描述符filedes并不解除映射区。

几种I/O处理常用函数
int  dup (int filedes);
int  dup2 (int filedes , int    filedes2);
功能：复制文件描述符。
    dup函数返回新的文件描述符，而且是当前可用描述符的最小值； dup2 用参数filedes2指定新描述符的数值，若fildes2已经打开，则先关闭，filedes等于filedes2,则dup2返回filedes2,而不关闭它。
注意：返回的新文件描述符与filedes共享同一个文件表项。

int  fcntl ( int filedes , int  cmd , …  /*int arg */);
功能：此函数用来改变已打开文件的性质。功能依赖于cmd:

cmd = F_DUPFD               复制一个现存的文件描述符；新文件描述符作为函数值返回，新描述符有自己的一套文件描述符标志
cmd = F_GETFD或F_SETFD        获得/设置文件描述符标记(FD_CLOEXEC);
设置时一般将此标记设置为0(exec不关闭)或者1（exec关闭）
cmd = F_GETFL或F_SETFL          获得/设置文件状态标志；文件状态标志：
只读，只写，读/写；一般设置为：非阻塞，等待写完成，写时添加至文件尾等等
cmd = F_GETOWN或F_SETOWN:           获得/设置异步I/O有权；取得或者设置接受信号SIFIO和SIGURG信号的进程ID或者进程组ID
cmd = F_GETLK,F_SETLK或F_SETLKW   获得/设置记录锁；

fcntl函数举例：对一个文件描述符打开一个或者多个文件状态标志
#  include <fcntl.h>
#  include”ourhdr.h”
Void
set_f1(int  fd ,  int  flags)         //flags为文件状态标志
{
int    val ;
if    ( (val = fcntl (fd,  F_GETFL,  0))<0   )      //取得文件fd的文件状态标志
err_sys(“fcntl F_GETFL error”);
val  |= flag;                                           //为文件设置多个文件状态标志
if    (fcntl(fd    ,F_SETFL,    val)<0)
err_sys(“fcntl F_SETFL error”);
}


int   ioctl(int  filedes,  int  request, … );
功能：对文件的I/O进行多种操作,这是一个杂项函数。
例如：在SVR4中，使用ioctl可对流执行29种不同的操作，request说明执行29中的哪一个，所有request都以I_开始。第三个参数与request有关，有时是一个整型值，有时是一个指针。
例如：使用I_CANPUT ioctl来测试由第三个参数说明的优先段是否可写，若可写，则不对流做任何改变；
     #  include <stropts.h>
     #  include  <unistd.h>
         int   
         isastream  (int  fd)
         {
         return  (ioctl(fd, I_CANPUT, 0) != 1);
          }

----------------------------------------------------------------------------------------------                     
第三部分：文件属性设置
1  stat,fstat,lstat函数
int  stat(const  char *pathname , struct   stat*buf);
int  fstat(int   filedes, struct   stat*buf);
int  lstat(const  char *pathname , struct   stat*buf);
功能：返回文件的许可权，大小等相关信息。
stat返回一个与pathname命名文件有关的信息结构。fstat获得已经在文件描述符filedes上打开的文件的有关信息。lstat返回的是符号连接的有关信息。
Buf指向一个结构，这些函数填写此结构。
struct  stat{
    mode_t     st_mode;
    ino_t         st_ino;
    dev_t        st_dev;
    dev_t        st_rdev;
    nlink_t      st_nlink;
    uid_t        st_uid;
    gid_t        st_gid;
    off_t        st_size;
    time_t     st_atime;
    time_t     st_mtime;
    time_t     st_ctime;
    long        st_blksize;
    long        st_blocks;
};
上面结构中的st_mode包含了对文件的存取许可权位，每个文件有9个存取许可权如下:
S_IRUSR  用户-读
S_IWUSR  用户-写
S_IXUSR               用户-执行
S_IRGRP  组-读
S_IWGRP  组-写
S_IXGRP              组-执行
S_IROTH  其他-读
S_IWOTH  其他-写
S_IXOTH              其他-执行
注意：
    1）用文件名打开任一类型的文件时，对名字中包含的每一个目录要求具有执行权；
    2）目录读与执行的区别：读可以得到文件名列表，执行则允许对目录进行搜索找特定文件名，如果对一个目录有读无执行，则Shell在此目录下不会找到可执行文件；
    3）在一个目录中创建一个文件，要求对该目录具有写与执行权；
    4）可用chmod命令修改文件访问权限，如为test.bin文件添加所有的读写执行权限：
       #chmod 777 /home/e5/test.bin


2.文件类型
普通文件；
目录文件；对一个目录文件具有读许可权的任一进程都可以读该目录的内容，但只有内核可以写目录文件；
字符特殊文件，这种文件用于系统中某些类型的设备；
块特殊文件，这种文件典型地用于磁盘设备；
FIFO,这种文件用于进程间的通信，有时也将其称为命名管道；
套接口( socket),这种文件用于进程间的网络通信;
符号连接(symbolic link),这种文件指向另一个文件，符号链接分为软连接和硬链接;

3  access函数
int   access (const  char  *pathname,  int   mode);
功能：进行许可权测试。其中参数mode是下列常数的逐位或运算
mode    说明
R_OK     测试读许可权
W_OK   测试写许可权
X_OK     测试执行许可权
F_OK     测试文件是否存在

4   chmod,fchmod 函数
  int  chmod(const  char *pathname,  mode_t   mode);
  int  fchmod(int  filedes,    mode_t  mode);
功能：更改文件的存取许可权。
chmod在指定的文件上操作，fchmod对已经打开的文件进行操作，常数mode为存取许可权位的或运算。
注意：为了改变一个文件的许可权位，进程的有效用户ID必须等于文件的所有者，或者该进程具有超级用户许可权。

chmod举例       改变文件的存取许可权
    # include <sys/tpyes.h>
    # include  <sys/stat.h>
    # include”ourhdr.h”
int    main (void)
{
struct    stat    statbuf;
if   (stat(“foo” , ＆statbuf) < 0)            //将文件foo的有关信息填写到 
                                                              statbuf中
err_sys(“stat error for foo”);
if    (chmod (“foo”,　S_IXGRP | S_ISGID < 0) 
                                                                                     //更改组执行和 设置组ID
err_sys(“chmod error for foo”);
if    (chmod (“bar”,S_IRUSR | S_IWUSR | S_IRGRP | S_IROTH< 0)  
                                                                      //更改用户读写   ，组读，其他执行
err_sys(“chmod error for bar”);
exit(0);
}  

5   chown,fchown,lchown函数
int   chown(const  char *pathname,uid_t  owner,  gid_t  group);
int   fchown(int  filedes, uid_t owner,  gid_t  group);
int   lchown(const  char *pathname,uid_t  owner,  gid_t  group);
功能：用于更改文件的用户ID和组ID。
注意：在符号连接情况下， lchown更改符号连接本身的所有者，而不是该符号连接所指向的文件

6  link,unlink函数
int  link(const  char*existing,  const  char  *newpath);
Int  unlink(const  char*pathname);
功能： link创建一个新目录项。
       unlink删除一个目录项。将pathname引用的文件连接计数减1。
注意：只有超级用户进程可以创建指向一个目录的新连接，使用unlink只有当连接计数达到0时，该文件的内容才可被删除。另一个条件也阻止删除文件的内容——只要有进程打开了该文件，其内容也不能删除。

7   符号连接
符号连接是对一个文件的间接指针，而link和unlink创建的是硬连接，二者的区别是：硬连接直接指向文件，而符号连接是对文件的间接引用。
硬连接的要求：( a )连接和文件位于同一文件系统中；( b )只有超级用户才能创建到目录的硬连接。
引进符号连接的原因是为了避免硬连接的这些限制。
举例：假设创建硬连接f2到文件f1，符号连接连接f3到文件f1;若删除硬连接f2，对f1和f3无影响，删除f3，对f1和f2也无影响，如果删除f1，对f2无影响，但是符号连接将显示错误
原因：一个文件可以有多个文件名，此处f1和f2指向同一个文件的i节点，删除一个，可以使用另一个对文件进行访问，但是符号连接f3属于一种特殊的文本文件，记录的是文件f1的位置，所以当删除f1的时候，f3会出现错误。

8  symlink，readlink函数
int   symlink（const  char*actualpath,  const  char*  sympath）;
功能：该函数创建一个新目录项sympath。由于此处创建的是符号连接，所以actualpath和sympath并不需要位于同一文件系统中。
当我们采用open函数打开一个文件时，如果文件路径存在符号连接（由于open函数跟随符号连接，也就是说执行符号连接指向的内容），所以就要求有一种方法打开该连接本身,readlink函数提供了这种功能:
int   readlink（const  char*actualpath, char*  buf,int  bufsize）;
功能：打开连接本身。如果此函数成功，则它返回读入b u f的字节数。在buf中返回的符号连接的内容不以null字符终止。


第四部分：linux进程运行环境

1 C程序的存储空间布局
c程序占用的内存：
程序代码区       存放函数的二进制代码
文字常量区       常量字符存储地，程序结束由系统释放
全局区（静态区）        全局变量，静态变量存储地，程序结束后由系统释放
堆区      由程序员进行分配和释放，如果程序员不释放，结束后可能由OS回收
栈区      由编译器自动分配和释放，存放函数参数值和局部变量
                   
举例说明：
int   a = 1;     //属于全局变量，存放在全局区；
char *p;        //属于全局变量，存放在全局区；
main{
int b;               //属于局部变量，存放在栈区；
char*p1;           //属于局部变量，存放在栈区；
char  s[ ] = “123”;   //属于局部变量，存放在栈区；
char *p3 = “456”;    //p3属于局部变量，存放在栈区；而怕p3所指的对象在文  
                                 字常量区
Static  int  c = 1;       //属于静态变量，存放在全局（静态）区
p = (char*)malloc(100);    
p1 = (char*)malloc(200);  //  p和p1在栈区，分配得到的100和200字节的区域
                                    在堆区
}
栈：  当剩余空间大于申请空间时，系统为其分配内存；否则溢出报错
堆：系统有一个记录空闲内存地址的链表，当程序员向堆申请空间时，系统会先遍历此链表找到合适的地址空间进行分配，一般分配后此空间的起始地址记录此次分配空间的大小
    全局变量与静态全局变量：全局变量可作用于各个源程序文件，并且在不同的源文件中都可以进行不同的初始化，而静态全局变量只作用于定义该变量的源文件中，并且只可以初始化一次。

2    存储空间动态分配函数
函数名 作用      优缺点
Malloc   分配指定字节数的存储区         
calloc     为指定对象分配指定空间         
realloc   更改以前分配区的大小              
alloca     在栈帧上分配存储空间              函数返回时自动释放空间

3   C中的跳转函数
实现跳转功能的函数setjmp,longjmp
int     setjmp      (jmp_buf   env);
void   longjmp  (jmp_buf env,  int  val);
参数env是一个特殊类型的jmp_buf,这种数据类型是某种形式的数组，存放着调用longjmp时能用来恢复栈状态的所有信息，一般env是全局变量，因为需要从别的函数中引用。
注意：在调用这两个函数时，要先调用setjmp 函数，再调用longjmp函数，否则longjmp读到的env不确定，会造成系统的崩溃。

-----------------------------------------------------------------------------------------------
第五部分 Linux进程的控制
1  进程标识
每个进程都有一个非负整型的唯一进程ID，通过ps命令可以查看到;【ps -aux | more】
进程ID 0是调度进程，常常被称为交换进程( swapper),该进程并不执行任何磁盘上的程序;
进程ID 1通常是init进程，在自举过程结束时由内核调用; init进程决不会终止,它是一个普通的用户进程,但是它以超级用户特权运行;
进程ID 2是页精灵进程,此进程负责支持虚存系统的请页操作;

每个进程还有一些其他标识符,下列函数返回这些标识符：
pid_t getpid(void);      返回：调用进程的进程I D
pid_t getppid(void);    返回：调用进程的父进程I D
uid_t getuid(void);      返回：调用进程的实际用户I D
uid_t geteuid(void);    返回：调用进程的有效用户I D
gid_t getgid(void);      返回：调用进程的实际组I D
gid_t getegid(void);    返回：调用进程的有效组I D

2   fork函数
一个现存进程调用fork函数是Unix内核创建一个新进程的唯一方法；
pid_t fork(void);
功能：创建新进程。
由fork创建的新进程被称为子进程，此函数返回两次，对于子进程的返回值是0，父进程的返回值则是新子进程的进程ID；
注意：fork后的子进程复制父进程的环境，堆栈，代码段，数据段等，这是子进程所拥有的拷贝，父子进程不共享这些存储空间部分，此时父子进程的数据是分开的，所以父子进程要进行数据交换的话就需要进行进程间通信。

fork有两种用法：
一个父进程希望复制自己，使父子进程执行不同的代码段；
一个进程要执行一个不同的程序。在这种情况下，子进程在从fork返回后立即调用exec执行另一个程序，当进程调用exec时，该进程由新程序代换，新程序从main函数开始执行；关于exec函数后面将会讲到。

3   exit函数
进程有三种正常终止法及两种异常终止法：
正常终止: (a)在main函数内执行return语句; (b) 调用exit函数,(c)调用_exit系统调用函数。此函数由exit调用.
异常终止(a)调用abort,它产生SIGABRT信号; (b) 当进程接收到某个信号时,进程终止。（此处的a是b的一种特殊情况）
注意：不管进程如何终止，最后都会执行内核中的同一段代码。这段代码为相应进程关闭所有打开描述符，释放它所使用的内存空间等等。

4  wait和waitpid函数
pid_t  wait  (int  *statloc);
pid_t  waitpid  (pid_t pid , int  *statloc , int   options);
功能：等待一个进程的终止。然后返回此进程的ID，此进程的终止状态存于整形指针statloc中；
区别：
在子进程终止前调用，wait会阻塞，waitpid可使调用者不阻塞；
若一个进程存在多个子进程，调用这两个函数的话，wait等待第一个终止的子进程就返回，而waitpid可根据参数pid等待任意的子进程的终止；
在UNIX 系统中,一个进程结束了,但是他的父进程没有等待(调用wait / waitpid)他, 那么他将变成一个僵尸进程. 但是如果该进程的父进程已经先结束了,那么该进程就不会变成僵尸进程, 因为每个进程结束的时候,系统都会扫描当前系统中所运行的所有进程, 看有没有哪个进程是刚刚结束的这个进程的子进程,如果是的话,就由Init 来接管他,成为他的父进程。

waitpid的参数pid解释如下：
pid == -1;等待任一子进程结束就返回，与wait等效；
pid > 0 ;等待进程ID为pid的子进程终止；
pid == 0，等待组ID与父进程的组ID相等的任一子进程；
pid < -1, 等待其组ID等于pid的绝对值的任一子进程。
参数options进一步控制waitpid的操作，此参数或者0，或者是下列常数的或运算：
WNOHANG        如果指定的子进程不立即可用，waitpid不阻塞，此时返回值为0
WUNTRACED     如果为作业控制，由pid指定的任一子进程状态已停，且状态未报，则返回其状态

5   wait3和wait4函数
4.3+BSD提供了两个附加函数wait3和wait4;定义如下：
pid_t wait3(int *statloc,int options,struct  rusage *rusage);
pid_t wait3(int *statloc,int options,struct  rusage *rusage);
这两个函数相比较wait和waitpid函数多了一个参数rusage,该参数要求内核返回由终止进程及其所有子进程使用的资源摘要:资源信息包括用户C P U时间总量、系统C P U时间总量、缺页次数、接收到信号的次数等.

举例 :由下面一个程序来说明fork函数和waitpid函数的用法
#include   <sys/types.h>
#include   < sys/wait.h >      //提供函数waitpid
#include   ”ourhdr.h”
int  main(void)
{
                pid_t  pid;
                If((pid = fork()) < 0)          //复制当前进程，如果返回负数，函数fork出错
                                err_sys (“fork error”);
                else  if  (pid == 0){       //如果返回的PID为0，则为子进程
                                If((pid = fork()) < 0)     // 复制第二个子进程，如果返回负数，函数fork 出错
                                err_sys(“fork error”);    
                                else if (pid > 0) //第一个子进程结束,这时导致第二个子进程成为孤儿进程
                                exit(0);   //孤儿进程由init进程收养，所以第二个子进程永远不会是僵死进程

                                sleep(2);
                                printf (“second child,parent pid=%d\n”,getpid());
                                exit(0);
                }
                if (waitpid (pid,NULL,0) != pid)    //NULL表示我们不关心子进程的终止状态
                                err_sys(“waitpid error”);
                exit(0);
}
    
上面的例子是对进程控制的一个简单的说明，实现了调用两次fork避免僵死进程的小技巧，利用的是init进程永远不会终止这一条件，当我们编程时可以避免僵死进程的出现，这样会提高程序的运行效率。
  僵尸进程的危害见本页胶片下面的备注信心说明。
  
6  exec函数
用fork可以创建新进程，用exec可以执行新的程序。
注意:一个进程一旦调用exec函数，就代表它本身已经“死亡”了，系统将把此进程的代码段换成新的程序的代码段，为新程序分配新的数据段与堆栈段。但是进程的ID不变，因为exec不创建新进程。
前面曾提及在执行exec后，进程ID没有改变。除此之外，执行新程序的进程还保持了原进程的下列特征：
进程I D和父进程I D。
实际用户I D和实际组I D。
添加组I D。
进程组I D。
对话期I D。
控制终端。
闹钟尚余留的时间。
当前工作目录。
根目录。
文件方式创建屏蔽字。
文件锁。
进程信号屏蔽。
未决信号。
资源限制。
tms_utime, tms_stime, tms_cutime以及t m s u s t i m e值。

7  system函数
定义：   int  system (const  char * cmdstring);
功能：运行命令程序”cmdstring”，像在shell下面启动一个进程一样。
cmdstring为空指针时,仅当命令处理程序可用，system返回非0值,System函数在其实现中调用了fork,exec,waitpid函数，故有三种返回值：
fork失败或者waitpid返回除EINTR之外的出错，system返回-1，且error中设置了错误类型
如果exec失败（表示不能执行Shell），返回值如Shell执行exit(127)一样.
三个函数都成功，且system的返回值是Shell的终止状态，其格式由waitpid决定
sysytem函数的目的：system函数的实现中存在着多种出错处理和信号处理，对于实现某个命令简单，便捷，例如：要是想实现“date”字符串代表的命令程序，直接调用system（“date”）即可
system函数对于参数命令的实现：
调用fork函数，得到父子进程（有fork的出错处理）；
子进程调用exec函数执行shell命令（system的参数代表一种命令程序），对于出错情况进行处理；
父进程调用waitpid函数得到终止子进程的ID并返回；
system函数的一种实现：
#  include  <sys/types.h>
#  include   <sys/wait.h>
#  include    <errno.h>
#  include    <unistd.h>
int   system(const  char  *cmdstring)
{   
    pid_t  pid;
    int  status;
    if(cmding == NULL)        //为空指针时返回1
      return(1);
    if ((pid = fork() < 0)){
     status = -1;                       //fork出错为第一种情况
}else      if  (pid == 0){
execl(“/bin/sh”,”sh”,”-c”,cmdstring, (char*)  0);       
_exit(127);     //exec失败  第二种情况
}else{
   while  (waitpid(pid,  ＆status,  0) < 0)
   if   (errno != EINTR)  {              //waitpid返回EINTR之外的出错，第一种情况.
    status = -1;
        break;
}
}
   return(status);
}
8   信号
信号集处理函数：
int sigemptyset(sigset_t* set) ;   //初始化由set指向的信号集，使其排除其 
                                                  中所有信号
int sigfillset(sigset_t* set) ;//初始化由set指向的信号集，使其包括所有信号
注意：应用程序在使用信号集前，要对该信号集调用sigemptyset或sigfillset一次
int sigaddset(sigset_t *set, int signo) ;//将信号signo添加到信号集中
int sigdelset(sigset_t  *set, int signo) ;//将信号signo从信号集中删除
int sigismember(const sigset_t  *set, int signo) ;//检测信号signo是否存在
                                                                            于信号集中。
信号未决：在信号产生和递送之间的时间间隔。
信号屏蔽字:每个进程都有一个信号屏蔽字，它规定了当前要屏蔽递送到该进程的信号集
int sigprocmask(int how, const sigset_t *set, sigset_t *oset) ;
功能：以检测或更改(或两者)进程的信号屏蔽字。
oset是非空指针，进程的当前信号屏蔽字通过oset返回。若set非空，how说明了如何修改信号屏蔽字。How说明如下：
1) SIG_BLOCK；屏蔽字取set与oset的并集。
2) SIG_UNBLOCK;屏蔽字取set与oset的交集，set指定希望解除阻塞的信号。
3) SIG _SETMASK；指定set为新的屏蔽集。

int sigpending(sigset_t  *set) ;
功能：返回当前未决的信号集。Set指定此信号集。
int sigaction(int signo, const struct sigactioan *act,struct sigactiono *oact) ;
功能：检查或修改(或两者)与指定信号相关联的处理动作。
signo是要检测或修改具体动作的信号的编号数。 struct sigactioan 结构如下：
struct sigaction {
             void    (*sa_handler) ();    //捕捉信号，忽略或者默认
             sigset_t  sa_mask;        
             int  sa_flags; 
                      }
若act指针非空，则要修改其动作。 act结构的sa_flags字段包含了对信号进行处理的各个选择项（详见资料）。
9  kill函数和raise函数
进程间通信使用的函数除了前面说过的signal函数外，还有另两个重要的函数——kill，raise函数
int   kill(pid_t pid, int  signo);
int   raise(int  signo);
功能： kill发送信号给指定进程。raise发送信号给进程本身。
根据参数pid的不同，将信号发送给不同ID的进程。（此处的pid取值同waitpid）;
注意:signo为信号编号，当为0时，kill执行错误检查，但是不发送信号，此原理常被用来检查一个特定进程是否存在。如果向一个并不存在的进程发送空信号，则kill返回-1,errno则被设置为ESRCH。
10   竞态条件
定义：当多个都企图对共享数据进行某种处理，而最后的结果取决于进程运行的顺序时，认为发生了竞态条件。
根本原因：是有两个或者多个进程对于共享的资源使用有先后顺序，从而导致输出结果的不同。
比如：如果在调用完fork函数后，某种逻辑显式或者隐式的依赖于在fork之后是父进程先运行还是子进程先运行，此时就出现了竞态条件，通常，运行顺序依赖于系统负载以及内核的调度算法。
下面举例说明竞态条件：
     # include  <sys/types.h>
     # include   “ourhdr.h”
        static    void  charatatime(char*);
        int   main(void)
       {
             pid_t   pid:
             if    ((pid = fork()) < 0)
                              err_sys(“fork   error”);
             else    if  (pid == 0){
                             charatatime   (“output   from   child\n”);
                     }else{
                             charatatime (“output  from   parent\n”);
                     }
         exit(0);
      }
        static    void   charatatime   (char*str)
        {
             char * ptr;
             int      c  ;
             setbuf  (stdout ,  NULL);            //将标准输出设置为不带缓存的
             for  (ptr = str;  c = * ptr++;   )
             put  (c   ,stdout);
        } 

此程序设置输出为不带缓存的。这样每输出一个字符都调用函数write，目的是
使内核尽可能多的在父子进程之间切换，以示例竞态条件；

由于存在竞态条件此程序的输出结果有多种情况,比如:
1              output  from  child
    output  from   parent
2              oouupptt  ffrroomm  
    cphairledn
3              oouupptt  ffrroomm  
    pchairledtt
4              ooutput  from  patent
    utput  from  child

可以看到当父子进程执行顺序不同时，输出的结果会差很多

下面提供TELL,WAIT函数避免竞态条件；对于上个程序进行修改：
        #include  <sys/types.h>
        #include   “ourhdr.h”
          static    void  charatatime(char*);
         int   main(void)
         {
              pid_t   pid；
              TELL_WAIT();
              if    ((pid = fork()) < 0)
                     err_sys(“fork   error”);
             else    if  (pid == 0){
                           WAIT_PARENT();      //使父进程先运行
                            charatatime   (“output   from   child\n”);
                     }else{
                                                   charatatime (“output  from   parent\n”);
                                                  TELL-CHILD(pid)；   //通知子进程执行

                                                                exit(0);
                                                                }
                                static    void charatatime   (char*str)
                                {
                                                                char * ptr;
                                                                int      c  ;
                                                                setbuf  (stdout ,  NULL);            //将标准输出设置为不带缓存的
                                                                for  (ptr = str;  c = * ptr++;   )
                                                                                  put  (c   ,stdout);
                                                } 
此时程序的输出结果将会只有一个：
output   from   parent
output   from   child

-------------------------------------------------------------------------
第六章  进程间通信

1.IPC类型简介
IPC类型                         特点
管道
FIFOs（命名管道）       管道为单一方向流动，进程之间具有公共祖先。
                    不相关进程可以使用
流管道
命名流管道               双向管道，单个管道就可提供父子进程的双向流动

消息队列            由关键字打开或者创建
信号量              用来实现对共享存储存取同步
共享存储            无需进行客户机和服务器之间的复制，最快的IPC            
                    三个V IPC使用关键字key进行通信

套接口              支持不同主机间各个进程间的IPC          
流                                             
2  管道
管道有两种限制：
(1) 它们是半双工的。数据只能在一个方向上流动；
(2) 它们只能在具有公共祖先的进程之间使用；（fork）
int pipe  （int  filedes[2]）;
功能：创建管道。
由参数filedes返回两个文件描述符:filedes[0]为读而打开,filedes[1]为写而打开;filedes[1]的输出是filedes[0]的输入。
标准I/O提供的创建管道与关闭管道的函数：
FILE *popen(const char*cmdstring,const char *type);
int pclose(FILE*fp);
函数popen实现的方法：函数popen 先执行fork，然后调用exec以执行cmdstring，返回一个标准I/O文件指针；如果type是“r”，则文件指针连接到cmdstring的标准输出；如果type是“w”,则文件指针连接到cmdstring的标准输入。


举例：父子进程通过管道通信
#include  “ourhdr.h”
int   main   (void){
     int  n,fd[2];
     pid_t  pid;
     char  line[MAXLINE];
      if(pipe(fd) < 0)
         err_sys(“pipe  error”);       //创建管道
      if((pid = fork()) < 0) 
         err_sys(“fork  error”);
        else if(pid > 0){
                close fd[0];      //关闭父进程的读端，此时子进程无法向父进程传送数据
                write(fd[1],”123456\n”,7);  //   打开父进程写端，给子进程传送数据
         }  else {
              close fd[1];     //关闭子进程写端
              n = read(fd[0],line,MAXLINE);
               write(STDOUT_FILENO,line,n);}
exit(0);
}


3  FIFO
FIFO称为命名管道,是一种文件类型,所以创建FIFO类似于创建文件：
int  mkfifo(const char*pathname , mode_t mode);
功能：创建FIFO。Mode与open函数中一样。
FIFO的阻塞标志：O_NONBLOCK;
打开FIFO时，此标志存在下列影响：
(1)未说明O_NONBLOCK情况下，只读打开FIFO的进程会阻塞，直到其他进程为写打开此FIFO，同样，只写打开FIFO的进程要等到其他进程为读打开此FIFO；
(2)指定O_NONBLOCK情况下，只读打开立即返回，若无进程只读打开FIFO，那么只写方式打开此FIFO的进程出错返回。


FIFO有两种用途：
(1)FIFO由shell命令使用以便将数据从一条管道线传送到另一条，为此无需 创建中间临时文件。

                               -> FIFO -> prog3
输入文件 ->   prog1  -> tee   |
                               -> prog2

(2) FIFO用于客户机-服务器应用程序中，以在客户机和服务器之间传递数据


4系统V IPC：消息队列，信号量，共享存储器.
创建系统V IPC中的任何一种IPC首先要指定关键字key，关键字由系统内核变换为标识符，此后，此标识符用于进程间的通信。下面介绍几种使客户机和服务器在IPC结构上会合的方法。
1）服务器指定关键字创建一个IPC结构，将返回的标识符存放在某处供客户机使用（关键字也可用于父子进程使用）；
2）在一个公用文件中定义一个客户机和服务器都认可的key；缺点：在服务器用此key创建IPC时或许此key已经与其他IPC相结合，此时需要先删除已存在的IPC；
3）客户机和服务器认同一个路径名和课题ID，调用ftok将此二者转换为关键字再采用方法（2）；
对于是否创建一个IPC或者打开一个现存的IPC，应该遵循下列规则：
关键字key是IPC_PRIVATE或者未与特定IPC相结合时，创建新的IPC，此处的IP_PRIVATE是一个特殊的键值，为了访问一个现存的队列，不可以指定其为关键字.
系统V IPC为每一个IPC结构规定了许可权和所有者的ipc_perm结构
struct ipc_perm {
uid_ t  uid ;       //所有者的有效ID
gid_ t  gid;        
uid_ t  cuid         //创建者的有效ID
gid_ t  cgid;
mode_t mode;       //读写许可权
ulong   seq;
key_t   key;             //关键字
}
注意：对于任何IPC结构都不存在执行许可权
5  消息队列(msgget,msgctl,msgsnd,msgrcv)
消息队列是消息的链接表，存放在内核中由消息队列标识符(队列ID)标识，内核为消息队列设置了结构msgid_ds，此结构包含了队列的当前状态）;
int msgget(key_t key, int flag) ;
功能：打开一个现存队列或创建一个新队列。返回队列ID；当创建一个新队列时初始化msqid_ds;
int msgctl(int  msgid, int cmd, struct  msgid_ds  *buf);
功能：对指定的队列进行操作。
其中，msgid是要执行的队列ID，cmd是要执行的命令，buf为指向队列当前状态结构的指针；
cmd解释如下：
IPC_STAT,取此队列的msgid_ds结构，并将其存放在buf指向的结构中;
IPC_SET,根据buf指向结构的值，更改原队列结构中msg_perm.uid,
     msg_perm.gid,msg_perm.mode,msg_perm.qbytes;
IPC_RMID,从系统中删除该消息队列以及仍在该队列上的所有数据.
int  msgsnd(int msgid, const void  *ptr,  size_t  nbytes,  int  flag);
功能：向指定队列(msgid)发送类型为ptr的消息数据。对于接受信息的进程则可以调取消息类型来以非先进先出的顺序读取消息； flag的值可以指定为IPCNOWAIT。指定其为非阻塞
int   msgrcv(int  msgid, void*ptr,size_t nbytes,long  type, int flag)
功能：从指定的队列中读消息，该函数为阻塞式调用。
从指定队列msgid中读取类型为type的消息，nbytes说明所要接受的数据缓存的长度，参数type解释如下：
type == 0，返回队列中的第一个消息；
type > 0,    返回队列中消息类型type的第一个消息；
type < 0,   返回队列中消息类型值小于或等于type绝对值，而且在这种消息中，其类型值又最小的消息。
6  信号量
信号量是一个计数器，用来实现多进程对共享数据的存取。
同消息队列一样，内核也为信号量设置了结构semid_ds结构，此结构包含了信号量的当前状态；
下面介绍进程获得共享数据的步骤：
测试控制该资源的信号量；
若信号量值为正，进程使用资源，信号量值减1；（当一个进程不再使用共享资源时，对应的信号量值增1. ）
若信号量的值为0，则进程进入睡眠状态，直到信号量大于0，进程被唤醒，返回第一步；
系统V的信号量：系统V的信号量较复杂，它的信号量并非是一个非负值，而且是一个或多个信号量值的集合.创建信号时需要指定该集合中的各个值；
semget (key_t  key,  int  nsems,  int  flag);
功能：创建一个新集合或是引用一个现存的集合。由key决定；当创建一个新集合时，对semid_ds结构的相应成员赋初值， nsems为信号量数，flag设置许可权位；
注意： nsems是该集合中的信号量数，若创建新集合，必须设置nsems，若引用一个现存的集合，则将nsems指定为0。
int  semctl(int semid, int  semnum, int  cmd,union  semun  arg);
功能：对信号量进行操作的函数。cmd指定执行的命令， semnum指定该集合中的某一个成员，区别是此函数的第三个参数是一个联合而并非指针。
semop（int semid,sruct sembuf semoparray[ ],size_t nops）;
功能：此函数自动执行ID为semid的信号量集合上的操作数组。其中， nops规定了数组中操作的数量，第二个参数如下：
     struct   sembuf  {
             ushort   sem_num;
             short   sem_op;          
             short    sem_flag;   //可以设置IPC_NOWAIT,或者SEM_UNDO
        }
对集合中每个成员的操作由相应的sem_op规定:
sem_op为正,返回进程占用的资源,信号量加上sem_op；
sem_op为负，则表示要获取由该信号量控制的资源；
sem_op为0，这表示希望等待到该信号量值变成0。

共享存储（信号量被用来实现对共享存储存取的同步）
共享存储允许两个或多个进程共享一给定的存储区。因为数据不需要在客户机和服务器之间复制，所以这是最快的一种IPC。
同消息队列，信号量一样，共享存储有内核分配的结构：shmid_ds;
几个基本控制函数：
int shmget(key_t key, int  size, int flag)；
功能：获得或者创建一个共享存储标识符。size是该共享存储段的最小值。
int shmctl(int  shmid, int cmd, struct  shmid_ds  buf)；
功能：对共享存储段执行多种操作。指定cmd命令在shmid上执行。
区别：进程对共享字段进行操作时，需要先进行地址映射，结束之后需要对此映射地址进行脱节。

void *shmat(int  shmid, void *addr, int flag) ;
功能：映射地址的函数。
flag中指定了SHMRDONLY位，则以只读方式连接此段。否则以读写方式连接此段。addr解释如下：
(1) 如果addr为0，则此段连接到由内核选择的第一个可用地址上。
(2) 如果addr非0，并且没有指定SHM_RND，则此段连接到addr所指定的地址上。
(3) 如果addr非0，并且指定了SHM_RND，则此段连接到（addr－(addr mod SHMLBA)）所表示的地址上。该算式是将地址向下取最近1个SHMLBA的倍数。
int shmdt(void *addr) ;当对共享存储段的操作已经结束时，则调用shmdt脱节该段。

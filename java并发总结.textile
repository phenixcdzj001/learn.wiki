java并发总结：

1.看一个多线程环境的问题。

//vector为共享变量
static Vector<String> vector = new Vector<String>();
public static void removeIfExist(String str ) {
 int index = 0;
 if ((index = vector.indexOf(str)) > 0 ) {
 vector.remove(index);
 }
}
在线程A 在执行indexOf之后，remove语句之前的这段间隙，线
程B进入if语句，当线程B执行删除字符串str时，字符串str可能
已经被线程A删除，线程B再执行删除报ArrayIndexOutOfBoundsException异常。

2.java提供的并发框架
不安全因素：
1.共享的；
2.可变化的；
解决方法：
1.不共享（局部变量，私有变量，不对外发布，ThreadLocal）
2.不可变(final)
3.使用同步工具（synchroined,显示锁，阻塞队列）

java提供的协助并发的类库

线程锁：
synchroined,
volatile,
ReentrantLock,
ReentrantReadWriteLock,
StampedLock,
Locksupport

原子操作：
AtomicBoolean,
AtomicInteger,
AtomicIntegerArray,
AtomicIntegerFieldUpdater

AtomicLong,
AtomicLongArray,
AtomicLogFieldUpdater

AtomicReference,
AtomicReferenceArray,
AtomicRefernceFiledUpdater

AtomicStampedReference,
AtomicMarkableReference

并发容器：
ConcurrentHashMap
ConcurrentLinkedQueue
ConcurrentLinkedDeque
ConcurrentSkipListMap
ConcurrentSkipListSet
CopyOnWriteArrayList
CopyOnWriteArraySet

阻塞队列：
ArrayBlockingQueue
DelayQueue
PriorityBlockingQueue
LinkedBlockingQueue
LinkedBlockingDeque
LinkedTransferQueue
SynchronousQueue

同步工具类：
CountDownLatch
CyclicBarrier
Exchanger
Semaphore
Phaser

线程池：
Executors
ThreadPoolExecutor

3.线程基础
1.无返回值的线程

继承Thread方式创建线程

public static void main(String[] arg)
{
 new extendsThread().start();
}
static class extendsThread extends Thread
{
 @Override
 public void run()
 {
 System.out.println("begin execute");
 try{Thread.sleep(5000);}catch (Exception e){}
 System.out.println("end ");
 }
}

实现Runnable接口：
public static void main(String[] arg)
{
 new Thread(run).start();
}
static Runnable run = new Runnable() {
 public void run() {
 System.out.println(“begin execute”);
 try{Thread.sleep(5000);}catch (Exception e){}
 System.out.println(“end ”);
 }
}；


继承与注入同时使用：

public static void main(String[] arg){
 new myThread(new Runnable() {
 public void run() {
 System.out.println("456");
 }
 }).start();
}
static class myThread extends Thread{
 public myThread(Runnable run){
 super(run);
 }
 public void run(){
 System.out.println(“123");
 }
}
输出 123；
因为myThread中的run方法覆盖了父类调用的run，父类的run调用的就是456所实现的run方法


2.有返回值的线程

Callable+ Future 方式：
/*
1.Callable规定的执行方法是call
2.call允许抛出异常
3.call有返回值
*/
static Callable call = new Callable() {
 public Object call() throws Exception {
 Thread.sleep(5000);
 return "hello world";
 }
};
public static void main(String[] arg)throws Exception {
 ExecutorServicepool = Executors.newSingleThreadExecutor();
 Future<String> f = pool.submit(call);
 /*
 1.向线程池submit后返回Future，通过get方法获取Call的返回值.
 2.此处会阻塞
 */
 System.out.println("futureGet = "+f.get()); //get方法阻塞
 pool.shutdown();
}

Callable+FutureTask 方式:

/*
FutureTask接口实现
RunnableFuture接口，它是
Runnable和Future的结合体
*/
static FutureTask task = new FutureTask(new Callable() {
 public Object call() throws Exception {
 Thread.sleep(5000);
 return "hello world";
 }
});
/*
FutureTask的run方法中会执行Call方法。
*/
public static void main(String[] arg) throws Exception
{
 new Thread(task).start();
 System.out.println("returnValue = "+task.get());//get阻塞
} 

3.停止线程
static Runnable run = new Runnable() {
 public void run() {
 while (true)
 {
 /*
 检测到当前线程的interrupt
标识后停止，停止策略需要程
序员设计如何处理
*/
 if (Thread.currentThread().isInterrupted())
 break;
 }
 }};
public static void main(String[] arg) throws Exception
{
 Thread t = new Thread(run);
 t.start();
 Thread.sleep(5000);
 /*设置线程的interrupt标识*/
 t.interrupt();
}

强制停止线程(不推荐):
static ReentrantLock lock = new ReentrantLock();
static Runnable run = new Runnable() {
 public void run() {
 lock.lock();
 try{Thread.sleep(10000);}catch (Exception e){}
 lock.unlock();
 }
};
public static void main(String[] arg) throws Exception
{
 Thread t = new Thread(run);
 t.start();
 Thread.sleep(5000);
 /*强制stop线程，锁未释放，造
成死锁*/
 t.stop();

 {
 lock.lock();
 /*永远不会打印*/
 System.out.println("get lock");
 lock.unlock();
 }}
 
4.守护线程

线程分为守护线程和非守护线程。如果当前环境中所有 非守护线程 都结束了,那么守护线程也会自动结束。main线程是非守护线程，在main函数中创
建的线程默认是非守护线程。可以通过Thread的setDaemon方法设置线程为守护。

非守护线程:
static Runnable run = new Runnable() {
 public void run() {
 while (true);
 }
};
public static void main(String[] arg) throws Exception
{
 Thread t = new Thread(run);
 //Main线程执行完毕后，线程t仍然在执行

 t.start();
}

守护线程:
static Runnable run = new Runnable() {
 public void run() {
 while (true);
 }
};
public static void main(String[] arg) throws Exception
{
/*
线程t设置为守护线程后，随着
main函数的结束，线程t也结束，即使它
还未执行完毕
*/
 Thread t = new Thread(run);
 t.setDaemon(true);
 t.start();
}
注意：“永不停止”线程建议设置为守护线程。 防止线程真正的永不停止，节省CPU资源。

5.Object的wait、notify、notifyAll方法进行线程通信
wait、notify、notifyAll都是Object方法，它们都需要结合synchronized一起使用。
wait方法：释放锁，线程进入wait状态。
notify方法：唤醒一个wait状态的线程。
notifyAll:唤醒这个对象锁住的所有线程。

static Object obj = new Object();
static Runnable runnable = new Runnable() {
 public void run() {
 System.out.println(Thread.currentThread().getName()+ "start");
 synchronized (obj){
 try{obj.wait();}catch (InterruptedExceptione){}
 }
 System.out.println(Thread.currentThread().getName()+ "end");
 }
};
public static void main(String[] arg) throws Exception
{
 new Thread(runnable).start();
 Thread.sleep(1000);
 synchronized (obj) {
 obj.notify();
 Thread.sleep(1000);
 System.out.println("notify"); }
}


public static void main(String[] arg) throws Exception
{
 for(int i=0;i<5;i++)
 new Thread(runnable).start();
 Thread.sleep(1000);
 synchronized (obj){
 obj.notifyAll();
 System.out.println("notifyAll");
 }
}
1.若线程已经被interrupt，执行wait会产生异常。
2.notify只能从等待队列中的线程唤醒一个，notify与wait应该一一对应。
3.执行wait成功后会立刻释放锁，而执行notify或notifyAll后却不会立即释放锁。

6.线程状态
     start                      execute over / stop()
NEW -------------->  RUNNABLE -------------------------> TERMINATED
                     |         <------------------------
                     |sleep(time)                      | 
                     |wait(time)                       |
                     |join(time)                       |
                     |LockSupport.parkUntil()          |  
                     |LockSupport.parkNanos()		   |		 
                     |--->TIMED_WAITING----------------|
                     |                                 | 
                     |wait()                           |
                     |join()                           |
                     |LockSupport.park()               |
                     |--->WAITING----------------------|
                     |                                 | 
                     |wait for lock to enter           |monitor lock acquired
                     |synchroined lock or method	   |			 
                     |--->BLOCKED----------------------|					 


4.synchronized、volatile内存语义
synchronized 对象方法和对象代码块
多个线程同时访问synchronized(this)同步代码块或synchronized方法时，一个时间内只能有一个线程得到执行。
另一个线程必须等待当前线程执行完这个代码块以后才能执行该代码块。
public class SyncFunction {
 public void Print(String str) throws Exception {
 System.out.println(str + " begin");
 Thread.sleep(2000);
 System.out.println(str + " end");
 }
 /*
 因为同步方法和同步代码块都是
锁this对象。两个线程会以线程安
全的方式顺序互斥执行
*/
 public synchronized void syncfun_1() throws Exception {
 Print("syncfun_1");
 }
 /*
 锁定当前对象，相当于this
 */
 public void syncfun_2() throws Exception{
 synchronized (this){
 Print("syncfun_2");
 }
 }
 public static void main(String[] arg) throws Exception {
 final SyncFunction syncfun = new SyncFunction();
 new Thread(new Runnable() {
 public void run() {
 try{syncfun.syncfun_1();}catch (Exception e){}
 }
 }).start();
 new Thread(new Runnable() {
 public void run() {
 try{syncfun.syncfun_2();}catch (Exception e){}
 }
 }).start(); }}		

synchronized 静态方法和静态代码块

public class SyncFunction {
 public static void Print(String str) throws Exception {
 System.out.println(str + “ begin”);
 Thread.sleep(2000);
 System.out.println(str + “ end”);
 }
 /*
 1.syncfun_1和syncfun_2以线程
安全方式顺序互斥执行。
2.静态方法和静态代码块都是锁
住对应的类class
*/
 public static synchronized void syncfun_1() throws Exception{
 Print(“syncfun_1”);
 }
 public static void syncfun_2() throws Exception {
 synchronized (SyncFunction.class)
 {
 Print(“syncfun_2”);
 }
 }
 public static void main(String[] arg) throws Exception {
 new Thread(new Runnable() {
 public void run() {
 try{SyncFunction.syncfun_1();}catch (Exception e){}
 }
 }).start();
 new Thread(new Runnable() {
 public void run() {
 try{SyncFunction.syncfun_2();}catch (Exception e){}
 }
 }).start()； }}
 
 
 
 线程内存模型
 假设主内存中存在一个boolean类型的变量b，当在线程内部去访问b的时候，可能访问的是线程工作内存中的变量b的拷贝_b,并不是访问的主内存中的b，为了确保b和_b保持一致性，线程内部的工作内存和主内存必须存在交互机制，以保障在线程内部工作内存是主内存的一份最新的拷贝，即变量对所有线程具有可见性。
 
java线程 <----------> 工作内存 <--------> save

java线程 <----------> 工作内存 <-------->  和      <--------->主内存

java线程 <----------> 工作内存 <--------> load操作

读volatile变量：会将主内存拷贝到工作内存
写volatile变量：会将工作内存拷贝到主内存

上面是JMM对程序员建立的内存模型，程序员可以按照上面的模型去理解。实际上，线程内部根本不存在工作内存，JMM实际上对volatile变量的处理是通过禁止一些列重排序，进而达到上面的内存语义

volatile的内存语义

非volatile变量
public class volatileTest {
/*
将代码改成如下，再执行：
static volatile ArrayList<Integer> list = new ArrayList<Integer>();
线程不再死循环，因为读取list.size会触发线程刷新工作内存，可以看到，即使b、i、
str没有设置成volatile变量，仍然会一起刷新过来。
用volatile修饰b、i、str、list任何一个都能起到刷新工作内存的效果。
*/
 static boolean b = false;
 static int i =1;
 static String str ="1";
 static ArrayList<Integer> list = new ArrayList<Integer>();
 public static void main(String[] arg) throws Exception {
 Thread t = new Thread(new Runnable() {
 public void run() {
 printf(String.format("[%s] _start_ b=%s i=%d str=%s",
 Thread.currentThread().getName(), b,i,str));
 /*等待list 、b 、I、 str中任何一个变
化，都会跳出这个循环*/
 while(list.size() == 0 && !b && i==1 && str.equals("1"));
 printf (String.format("[%s] _end_ b=%s i=%d str=%s",
 Thread.currentThread().getName(), b,i,str));
 }
 });
 t.start();
 Thread.sleep(1000);
 /*改变他们的值*/
 list.add(new Integer(1));
 b=true;i=2;str="2";
 printf (String.format("main end b=%s i=%d str=%s", b,i,str));
 }
}

运行结果:线程进入死循环，因为线程不会主动去读取主内存中的
值。


synchronized的内存语义

JMM对synchronized也实现了同样的语义保证：
获取锁：将线程工作内存区域中的共享变量设置成无效，必须从
主内存重新获取。
释放锁：将工作内存中的数据刷新到主内存。

public class volatileTest {
 static boolean b = false;
 static int i =1;
 static String str ="1";
 static ArrayList<Integer> list = new ArrayList<Integer>();
 public static void main(String[] arg) throws Exception {
 Thread t = new Thread(new Runnable() {
 public void run() {
 printf(String.format("[%s] _start_ b=%s i=%d str=%s",
 Thread.currentThread().getName(), b,i,str));
 while(list.size() == 0 && !b && i==1 && str.equals("1"))
 {
 b 、i、str、list虽然都没有设置成
volatile，这里的synchronized具
有保持工作内存与主内存一致性
的效果。
 synchronized (this){}

 /*
 隐藏的锁
System.out.println()
public void println(String x) {
 synchronized (this) {
 print(x);
 newLine();
}}
*/
 System.out.println("")
 }
 printf(String.format("[%s] _end_ b=%s i=%d str=%s",
 Thread.currentThread().getName(), b,i,str));
 }
 });
 t.start();
 Thread.sleep(1000);
 list.add(new Integer(1));
 b=true;i=2;str="2";
 printf(String.format("main end b=%s i=%d str=%s", b,i,str));
 }
}



 线程等待-恢复的内存语义
 
 线程等待-恢复，恢复时会重新加载主内存：
 线程休眠
Thread.currentThread().sleep(1); 
 线程暂停
Thread.currentThread().suspend(); 
可重入锁
reentrantLock.lock();
reentrantLock.unlock();
readWritelock.readLock().lock(); //读锁
readWritelock.readLock().unlock();
readWritelock.writeLock().lock();//写锁
readWritelock.writeLock().unlock();
循环屏障等待
try{barrier.await();}catch (Exception e){} 
交换器等待交换
try{exchanger.exchange(1);}catch (Exception e){}
语义锁
synchronized (lockObject) {
 try { lockObject.wait();}catch (Exception e){}
}
LockSupport的阻塞-恢复:
LockSupport.parkNanos(1);
LockSupport.park();

CountDownLatch的await 等待-恢复:
try{ latch.await(); }catch (Exception e){ } 





 public class volatileTest {
 static boolean b = false;
 static int i =1;
 static String str ="1";
 static ArrayList<Integer> list = new ArrayList<Integer>();
 public static void main(String[] arg) throws Exception {
 final CountDownLatch latch = new CountDownLatch(1);
 final CyclicBarrier barrier = new CyclicBarrier(2);
 final Exchanger exchanger = new Exchanger();
 final Object lockObject = new Object();
 Thread t = new Thread(new Runnable() {
 public void run() {
 printf(String.format("[%s] _start_ b=%s i=%d str=%s",
 Thread.currentThread().getName(), b,i,str));
 while(list.size() == 0 && !b && i==1 && str.equals("1"))
 {
 try{Thread.sleep(1);}catch (Exception e){}
 }
 printf(String.format("[%s] _end_ b=%s i=%d str=%s",
 Thread.currentThread().getName(), b,i,str));
 }
 });
 t.start();Thread.sleep(1000);
 list.add(new Integer(1));b=true;i=2;str="2";
 printf(String.format("main end b=%s i=%d str=%s", b,i,str));
 }}
 
 5.线程锁
 ReentrantLock
ReentrantLock是在编程对象层次的可重入锁，synchronized是关键字，是语言特性上的锁。ReentrantLock相对于synchronized而言更灵活，
ReentrantLock能够通过Condition指定线程唤醒，是否响应中断，尝试获取锁，获取当前锁状态(等待线程数等)，是否是公平锁。

关键方法 说明
boolean trylock() 尝试获取锁，不阻塞，成功返回true，失败返回false。
boolean trylock(long timeout,TimeUnit unit) 等待指定时间后再尝试获取锁，成功返回true，失败返回false。
void lock() 获取锁，该方法会阻塞，直至获取到锁。
void lockInterruptibly(） throws InterruptedException 获取锁，该方法会阻塞，直至获取到锁。若调用该方法是，当前线程已经interrupt则抛出异常。
Boolean isLocked(） 当前锁是否已经有线程占用，是则返回true，否则返回false。
void unlock() 释放锁，该方法建议放在finally中使用。
int getHoldCount(） ReentrantLock支持重入，此方法返回同一个线程当中，lock的总次数-unlock总次数
Condition newCondition() 返回一个Condition变量，用于指定线程的等待-唤醒
Condition
关键方法 说明
void awaitUninterruptibly() 使当前线程等待，调用这个方法时，即使当前线程interrupt，也不会报异常。
void await() 使当前线程等待，调用这个方法时，如果当前线程interrupt则报异常。
void signal() 唤醒等待的其中一个线程。
void signalAll() 唤醒所有等待线程。
long awaitNanos(long nanosTimeout) throws
InterruptedException 等待指定时间，调用这个方法时，若当前线程interrupt，则报异常。
 
 
 Reentrant与Condition
 
 1.使用Condition的await功能方法时，必须保
证已经获得锁。
2.await方法执行后会释放锁
3.aignal、signalAll执行后不会释放锁。
static ReentrantLock lock = new ReentrantLock();
static Condition condition = lock.newCondition();
static Runnable runnable = new Runnable() {
 public void run() {
 Thread.currentThread().interrupt();
 System.out.println(Thread.currentThread().getName()+ "start");
 try {
 lock.lock();
 condition.awaitUninterruptibly();} catch (Exception e) {}
 finally {
 lock.unlock();
 }
 System.out.println(Thread.currentThread().getName()+ "end");
 }
};
public static void main(String[] arg) throws Exception
{
 new Thread(runnable).start();
 new Thread(runnable).start();
 Thread.sleep(5000);
 {
 lock.lock();
 condition.signalAll();
 System.out.println("unlock");
 lock.unlock();
 }

 ReentrantReadWriteLock
 ReentrantReadWriteLock有两把锁，分别是读锁和写锁，其中 读操作与读操作允许并发，读写 写读 写写 必须是互斥执行。
 关键方法 说明
ReentrantReadWriteLock.WriteLock writeLock() 获取写锁
ReentrantReadWriteLock.ReadLock readLock() 获取读锁

ReentrantReadWriteLock lock = new ReentrantReadWriteLock();
//Condition readCon = lock.readLock().newCondition(); //读锁不能创建condition
Condition writeCon = lock.writeLock().newCondition();
当有大量读线程少量写线程的时候，写线程会迟迟获取不到锁而处于等待状态。


StampedLock

StampedLock是ReentrantReadWriteLock的改进，stampedLock提供读锁、写锁、乐观读锁。读锁和写锁和ReentrantLock功能一样，读读并发，读
写、写读、写写互斥。获取锁后会返回一个long值，释放锁需要将这个值传入。

关键方法 说明
long readLock() 获取写锁
long writeLock() 获取读锁
long tryOptimisticRead() 获取乐观读锁
void unlock(long stamp) 释放读锁或写锁，全能型
void unlockWrite(long stamp) 只能释放写锁，若释放读锁则抛异常
void unlockRead(long stamp) 只能释放读锁，若释放写多则抛异常

基本使用方法:
StampedLock lock = new StampedLock();
long locklong = lock.readLock();
……
lock.unlockRead(locklong);
long locklong = lock.writeLock();
……
lock.unlockWrite(locklong);

乐观读锁是先获取乐观读锁，再读数据，读
完后还需要再检查刚刚读数据期间是否有写锁，
若有则必须等待写锁完成后再次尝试，否则则获
取读锁。

LockSupport

LockSupport是用来创建锁和其他同步类的基本阻塞原语, 它的park() 和 unpark() 的作用分别是阻塞线程和解除阻塞线程

关键方法 说明
static void park() 将当前锁阻塞
static void unpark(Thread thread) 对指定线程解除阻塞

基本使用方法:
LockSupport.park();
LockSupport.unpark(Thread)
与Object的wait方法不同，Object的wait执行
前需要获得synchronized锁，LockSupport不
需要。


锁性能比较

定义一个共享int类型变量，写线程在获取锁后对其进行累加操作，加到10^7 。 读线程获取锁后，读取变量。 下面测试不同的锁效
率，表格时间单位为秒。

对int类型变量进行累加到10^7
锁类型 5读5写 10读10写 16读4写 19读1写
synchronized 0.9 0.7 1.6 11.3
ReentrantLock 0.6 0.6 2.2 5.6
ReentrantReadWriteLock 1.9 1.9 25.4 190.7
StampedLock 0.3 0.5 0.7 3.3
StampedLock 乐观读锁 1.8 2.1 2.3 6.7


6.原子操作

原子操作-计数器、域更新器


java.util.concurrent.atomic包，可以在多线程环境下，无锁无阻塞的进行原子操作。原子类分为4种类型：计数器、域更新器、数组及复合变量。
计数器
• AtomicBoolean ：原子更新布尔值
• AtomicInteger:原子更新整形值
• AtomicLong：原子更新Long值
• AtomicReference:原子更新引用值

AtomicInteger常用方法
关键方法 说明
int addAndGet(int delta) 以原子方式将输入的数值与实例中的值（AtomicInteger里的value）相加，并返回结果
boolean compareAndSet(int expect, int update) 如果输入的数值等于预期值，则以原子方式将该值设置为输入的值。
int getAndIncrement() 以原子方式将当前值加1，注意：这里返回的是自增前的值，相当于i++。

域更新器
• AtomicIntegerFieldUpdater：原子操作对象的整型的字段
• AtomicLongFieldUpdater:原子操作对象的Long类型的字段
• AtomicReferenceFieldUpdater:原子操作对象的引用字段

AtomicIntegerFieldUpdater常用方法

关键方法 说明
static AtomicIntegerFieldUpdater newUpdater(Class<U> tclass, String fieldName) 创建一个AtomicIntegerFieldUpdater 对象，传入需要原子操作的字段的类和字段名称
public int getAndIncrement(T obj) 更新指定对象的整型字段，将其值加一

原子操作-代码示例
int 累加
static volatile int j=0;
static Runnable run = new Runnable() {
 public void run() {
 for(int i=0;i<10000;i++)
 j++;
 }
};
public static void main(String[] arg) throws Exception
{
 for(int i=0;i<50;i++)
 new Thread(run).start();
 Thread.sleep(1000);
 System.out.println("j="+j);
}
AtomicInteger累加
static volatile AtomicInteger j=new AtomicInteger(0);
static Runnable run = new Runnable() {
 public void run() {
 for(int i=0;i<10000;i++)
 j.incrementAndGet();
 }
};
public static void main(String[] arg) throws Exception
{
 for(int i=0;i<50;i++)
 new Thread(run).start();
 Thread.sleep(1000);
 System.out.println("j="+j.get());
}

AtomicIntegerFieldUpdater
public class filedUpdater{
/*
1.必须用volatile修饰
2.不能是static变量
3.private protected 都可以通过原子域更新
*/
 public volatile int i;
 public static void main(String[] arg)
 {
 filedUpdaterf = new filedUpdater();
 f.i=99;
 AtomicIntegerFieldUpdater integerUpdate = AtomicIntegerFieldUpdater.newUpdater(filedUpdater.class,"i");
 System.out.println(integerUpdate.getAndIncrement(f));
 System.out.println(f.i);
 }
}

原子操作:数组、复合变量

数组
• AtomicIntegerArray：支持原子操作的Integer数组
• AtomicLongArray:支持原子操作的Long数组
• AtomicReferenceArray ：支持原子操作的Reference数组

AtomicIntegerArray常用方法
关键方法 说明
int addAndGet(int i, int delta) 指定数组下标i对应的元素增加delta，并返回最新值。
boolean compareAndSet(inti, int expect, int update) 对数组下标i的元素进行CAS操作，若下标i的值为expect则将值设置为update。
int incrementAndGet(int i) 对数组下标i进行加1操作，加完之后返回最新值。
复合变量
• AtomicStampedReference ：引用类型和整型标识的复合变量，只有引用和整型完全相等才认为操作行为是合法的。
• AtomicMarkableReference :引用类型和布尔值标识的复合变量，只有引用和布尔值完全相等才认为操作行为是合法的。

AtomicStampedReference常用方法

关键方法 说明
AtomicStampedReference(V initialRef, int initialStamp) 构造函数，传入一个对象引用和整型标记。
boolean compareAndSet(V expectedReference,
 V newReference,
 int expectedStamp,
 int newStamp)
CAS操作，只有期望的引用和期望的整型标记完全一致时，才能操作成功。
int getStamp() 返回整型标记。
V getReference() 返回对象引用。

数组操作
public static void main(String[] arg) throws Exception
{
 AtomicIntegerArraya = new AtomicIntegerArray(new int[]{1,2,3});
 System.out.println("a[0]="+a.addAndGet(0,9));
 System.out.println(a);
 a.compareAndSet(0,10,11);
 System.out.println(a);
}


AtomicStampedReference解决ABA问题

public static void main(String[] arg) throws Exception
{
 String str="A"; int stamp;
 AtomicStampedReference stapRef = new AtomicStampedReference(str,0);
 stapRef.compareAndSet("A","B",stapRef.getStamp(),stapRef.getStamp() + 1);
 stapRef.compareAndSet("B","A",stapRef.getStamp(),stapRef.getStamp() + 1);
 System.out.println(stapRef.getReference()+" "+stapRef.getStamp());
}

7.并发容器

并发容器 CopyOnWriteArrayList、CopyOnWriteArraySet

CopyOnWriteList容器即写时复制的容器。通俗的理解是当我们往一个容器添加元素的时候，不直接往当前容器添加，而是先将当前容器
进行Copy，复制出一个新的容器，然后新的容器里添加元素，添加完元素之后，再将原容器的引用指向新的容器。这样做的好处是我们可
以对CopyOnWriteList容器进行并发的读，而不需要加锁，因为当前容器不会添加任何元素。所以CopyOnWrite容器也是一种读写分离的
思想，读和写不同的容器。
• CopyOnWriteList并发容器用于读多写少的并发场景。

public boolean add(E e){
	final ReentrantLock lock = this.lock;
	lock.lock();
	try{
		Object[] elements = getArray();
		int len = elements.length;
		Object[] newEelements = Arrays.copyOf(elements, len+1);
		newEelements[len] = e;
		setArray(newEelements);
		return true;
	}finally{
		lock.unlock();
	}
}

内存占用问题。因为CopyOnWrite的写时复制机制，所以在进行写操作的时候，
内存里会同时驻扎两个对象的内存，旧的对象和新写入的对象（注意:在复制的
时候只是复制容器里的引用，只是在写的时候会创建新对象添加到新容器里，而
旧容器的对象还在使用，所以有两份对象内存）
数据一致性问题。CopyOnWrite容器只能保证数据的最终一致性，不能保证数
据的实时一致性。所以如果你希望写入的的数据，立刻能读到，请不要使用
CopyOnWrite容器。


CopyOnWriteArraySet内部完全就是用CopyOnWriteArrayList实现的。

public class CopyOnWriteArraySet<E> extends AbstractSet<E>
        implements java.io.Serializable {
    private static final long serialVersionUID = 5457747651344034263L;

    private final CopyOnWriteArrayList<E> al;

	.....
}

并发容器 ConcurrentHashMap
ConcurrentHashMap可以高效地支持并发操作，它采用分段锁技术，不是像HashTable一样为几乎每个方法都添加了synchronized锁，
这会严重影响到性能。
• ConcurrentHashMap的数据结构与HashMap基本一致，由链表和红黑树组成。Java8中当对其中的数据进行put、remove、replace
时，都会锁住桶结点。例如对A桶操作，synchronized(A)，对B桶操作synchronized(B)。使得不同桶之间的操作是可以并发进行。

图略

8.同步工具类
循环屏障 CyclicBarrier
精确控制多个线程同一时刻并发执行。 
关键方法 说明
CyclicBarrier(intparties) 构造函数，设置并发执行线程的个数
CyclicBarrier(intparties, Runnable barrierAction) 构造函数，设置并发执行个数;第二个Runnable参数会在并发执行之前优先执行。
await() 执行后阻塞线程，直到阻塞的个数达到构造函数中设置的并发个数。

static CyclicBarrier barrier = new CyclicBarrier(4, new Runnable() {
 public void run() {
 System.out.println("跑...");
 }
});
static AtomicInteger number = new AtomicInteger();
static Runnable runner = new Runnable() {
 public void run() {
 int num = number.addAndGet(1);
 System.out.println(num+" 号选手准备完毕");
 try {barrier.await();} catch (Exception e) {}
 System.out.println(num+" 号选手奔跑...");
 }
};
public static void main( String[] args ) throws Exception{
 System.out.println("各就各位，预备...");
 for(int i = 0; i<3; i++)
 new Thread(runner).start();
 barrier.await();
}


倒数闸门 CountDownLatch

在多线程环境下，它允许一个或多个线程一直等待，直到其他线程的操作执行完后再执行。通过CountDownLatch
可以控制某个线程的执行时机。
关键方法 说明
CountDownLatch(int count): 构造函数中确定计数值
await() 若计数值不为0，则阻塞等待，直到计数值为0，线程中断后执行该操作会抛异常。
countDown() 计数值减一
Main线程等待5个线程执行完毕后，最后打印

static CountDownLatch latch = new CountDownLatch(3);
public static void main( String[] args ) throws Exception{
 for(int i = 0; i<3;i++)
 new Thread(new Runnable() {
 public void run() {
 try {Thread.sleep(1000);} catch (Exception e) {}
 System.out.println(Thread.currentThread().getName()+" 计算完毕");
 latch.countDown();
 }
 }).start();
 latch.await();
 System.out.println("main 统计结果");
}


信号量 Semaphore

限制并发量，保护一个重要的(代码)部分防止一次超过N个线程进入.

public Semaphore(int permits):设置最大阈值
public void acquire() : 获取一个值
public void release() : 释放一个值
public void acquire(int permits):获取permits个值
public void release(int permits):释放permits个值


//只允许一个线程同时进入
Semaphore semaphore = new Semaphore(1);
//critical section
semaphore.acquire();
...
semaphore.release();


//允许3个线程同时进入
Semaphore semaphore = new Semaphore(10);
//critical section
semaphore.acquire(3);
...
semaphore.release(3);


对象交换器 Exchanger

Exchanger可以让两个线程互相交换对象。

static Exchanger exchanger = new Exchanger();
public static void main(String[] arg) throws Exception {
new Thread(new Runnable() {
 public void run() {
try {
 String receive =(String)exchanger.exchange("A");
 printf(System.currentTimeMillis()+":"+Thread.currentThread().getName()+" send: A receive:"+receive);
 } catch (Exception e) {}
} }).start();
 Thread.sleep(5000);
 String r = (String) exchanger.exchange("B");
 printf(System.currentTimeMillis()+":"+Thread.currentThread().getName()+" send: B receive:"+r);
}


9.阻塞队列

BlockingQueue

BlockingQueue 通常用于一个线程生产对象，而另外一个线程消费这些对象的场景。

BlockingQueue主要的方法
– 特定值：不阻塞的操作，添加或移除操作无论成功或失败，立即返回。
– 阻塞：队列为空时移除元素则阻塞到队列不为空，队列满时插入元素则阻塞到队列不满。
– 超时：插入一个元素，若队列已满则等待指定时间再插入，若失败返回false。移除一个元素，若队
列为空则等待指定时间再移除，若还是空则返回false。

     阻塞 特定值 超时
添加 put(o) offer(o)
offer(o,timeout,timeunit)
移除 take() poll() poll(timeout,timeunit)

BlockingQueue的实现
– BlockingQueue 是个接口，需要使用它的实现之一来使用 BlockingQueue。
– java.util.concurrent 具有以下 BlockingQueue 接口的实现

1.无法向阻塞队列中添加一个null值。
• 2.通过迭代器遍历阻塞队列，遍历的是一份
拷贝数组，不是阻塞队列中的数据。
• 3.阻塞队列都是线程安全的。



队列类 数据结构 最大容量 支持容量自增 队列形式 锁个数
ArrayBlockingQueue| 数组| Integer.MAX_VALU |不支持,容量必须在构造函数中指定，创建队列后不能变更容量大小。|  FIFO（先进先出）| 1把ReentrantLock锁，插入与移除互斥执行。

LinkedBlockingQueue 单向链表 Integer.MAX_VALU 不涉及 FIFO（先进先出） 2把ReentrantLock锁，插入与移除各一
把锁，插入与移除可并发执行。
LinkedBlockingDeque 双向链表 Integer.MAX_VALU 不涉及 提供多种API，可以在队头
和队尾进行插入和移除操作    1把ReentrantLock锁，插入与移除互斥执行。
DelayQueue 数组(内部为优先队列)
Integer.MAX_VALUE 支持(默认值为11）
 按元素的大小排序，元素必
须实现Delayed接口(Delayed
继承Comparable接口)。最小
先出队列，最大最后出队列
 元素出队之前调用元素的
getDelay接口返回延时时间，延
迟这段时间后再出队列。     |1把ReentrantLock锁，插入与移除互斥执行。


PriorityBlockingQueue 数组 Integer.MAX_VALUE - 8 支持(默认值为11）
 排序从小到大输出，元素实现
Comparable接口，或者构造函
数中传入Comparator对象，以
便元素排序。
1把ReentrantLock锁，插入与移除互斥
执行。


SynchronousQueue 无缓存结构 1 不涉及
 put操作会阻塞至take操作
的到来。take操作也会阻塞至
put操作的到来。
 不涉及
 
 
线程池

ThreadPoolExecutor

ThreadPoolExecutor 是线程池的最主要的功能实现类。
public ThreadPoolExecutor(int corePoolSize,
 int maximumPoolSize,
 long keepAliveTime,
 TimeUnit unit,
 BlockingQueue<Runnable> workQueue,
 ThreadFactory threadFactory,
 RejectedExecutionHandler handler)

 
 参数名称 说明
corePoolSize 核心线程池数量，一个任务到来时，若当前没有空闲线程且线程数量小于corePoolSize，则
创建一个新的线程执行这个任务。
workQueue 负责任务缓冲的阻塞队列，若当前没有空闲线程且线程数量已经等于corePoolSize，则尝试
将任务放入这个阻塞队列，若成功则等待有空闲线程取出执行。
maximumPoolSize 若阻塞队列已满，无法继续将任务放入。如果当前线程数量小于maximumPoolSize则创建一
个新的线程执行当前任务。
handler 若当前阻塞队列满，且当前线程数量已经到达maximumPoolSize，则调用handler的
rejectedExecution方法处理这个任务。
keepAliveTime，unit
线程空闲时间，如果当前线程数量已经大于corePoolSize或者调用了
allowsCoreThreadTimeOut将线程超时关闭开个设置为了true，则空闲这段时间后会关闭线
程。

线程池创建线程流程(默认|下箭头)

execute or schedule
|
|
活动线程数量小于corePoolSize   ------NO--->  workQueue阻塞队列是否满  --No--> 将任务插入阻塞队列
|yes                                                |
|                                                   |yes
创建一个线程用来执行任务  <------yes-------  活动线程数量小于maximumPoolSize
|                                                   |no
|                                                   |   
任务结束                                      使用拒绝策略handler


线程执行流程

	线程池中线程开始运行
	|
	取出初始执任务行
	|
|-->活动线程数量大于maximumPoolSize      --yes-->           当前线程销毁
|	|no                                                        | 上箭头   超时( keepAliveTime Unit )
|	活动线程数量大于corePoolSize        --yes-->           超时(poll)方式获取任务
|	|no                                                        |
|	取出(阻塞take)任务执行                                    执行任务
----|  <-------------------------------------------------------|


Executors

提供一系列静态方法，创建不同运行机制的线程池。

关键方法 说明
static ExecutorService newSingleThreadExecutor() 创建一个线程池，池中只有一个线程，所有任务由这个线程顺序执行。
static ExecutorService newFixedThreadPool(int core) 创建一个线程池，池中最多有core个线程。
static ExecutorService newCachedThreadPool() 创建一个线程池，池中是一个缓存线程池，每次来一个任务若没有空闲线程则创建一个
新的线程；若线程空闲60秒，则关闭空闲线程。
static ScheduledExecutorService core)
newScheduledThreadPool(int
创建一个具有延迟性质线程池，池中最多有core个线程，任务可以延迟执行或者周期执
行。


//创建单线程线程池
ThreadPoolExecutor singlePool = (ThreadPoolExecutor)Executors.newSingleThreadExecutor();
singlePool.execute(runnable);
//创建缓存线程池
ThreadPoolExecutor cachePool = (ThreadPoolExecutor)Executors.newCachedThreadPool();
cachePool.execute(runnable);
//创建固定数量线程的线程池
ThreadPoolExecutor fixPool = (ThreadPoolExecutor)Executors.newFixedThreadPool(10);
fixPool.execute(runnable);
//创建延迟性质的线程池
ScheduledExecutorService schedulePool = Executors.newScheduledThreadPool(10);
schedulePool.schedule(runnable,5,TimeUnit.SECONDS); //延迟5秒执行
schedulePool.scheduleAtFixedRate(runnable,5,10,TimeUnit.SECONDS); //延迟5秒，周期为10秒执行

ThreadPoolExecutor相关策略


停止线程池

void shutdown() 线程池处于SHUTDOWN状态，此时线程池不能够接受新的任务，它会等待所有任务执行完毕。
List<Runnable> shutdownNow() 线程池处于STOP状态，此时线程池不能接受新的任务，并且会去尝试终止正在执行的任务，
执行线程的interrupt方法, 并返回还未执行的任务。


任务执行

void execute(Runnable command) 执行一个任务，任务无返回值。
Future submit(Callable<T> task) 执行一个任务有返回值，可以通过Future获取执行结果，任务还没有执行前还可以取消任务。

任务缓存策略

LinkedBlockingQueue
Executors.newSingleThreadExecutor和Executors.newFixedThreadPool创建的线程池使用链
表阻塞队列，最大能缓存Integer.MAX_VALUE，也就是说线程池中的线程数量99.9%不会超过核
心线程池数量。
SynchronousQueue
Executors.newCachedThreadPool使用这个同步阻塞队列缓存任务，它只能存储一个任务，意味
着每来一个任务都需要创建一个线程处理，任务很多时会创建很多线程造成很大的消耗，但是
CacheThreadPool会清除空闲时间超过60秒的线程。
DelayedWorkQueue
Executors.newScheduledThreadPool使用延迟的阻塞队列，最大能缓存Integer.MAX_VALUE
个任务，所以核心线程池数量99.9% 不会超过ScheduledThreadPool构造函数中指定的核心线程
数量。


任务拒绝策略

ThreadPoolExecutor.AbortPolicy 丢弃任务并抛出RejectedExecutionException异常
ThreadPoolExecutor.DiscardPolicy 也是丢弃任务，但是不抛出异常
ThreadPoolExecutor.DiscardOldestPolicy 丢弃队列最前面的任务，然后重新尝试执行任务
ThreadPoolExecutor.CallerRunsPolicy 由调用线程处理该任务
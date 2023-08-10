java.util.regex是一个用正则表达式所订制的模式来对字符串进行匹配工作的类库包。它包括两个类：Pattern和Matcher Pattern 一个Pattern是一个正则表达式经编译后的表现模式。 Matcher 一个Matcher对象是一个状态机器，它依据Pattern对象做为匹配模式对字符串展开匹配检查。 首先一个Pattern实例订制了一个所用语法与PERL的类似的正则表达式经编译后的模式，然后一个Matcher实例在这个给定的Pattern实例的模式控制下进行字符串的匹配工作。

1.   正则表达式说明
正则表达式是对字符串操作的一种逻辑公式，就是用事先定义好的一些特定字符、及这些特定字符的组合，组成一个“规则字符串”，这个“规则字符串”用来表达对字符串的一种过滤逻辑。

给定一个正则表达式和另一个字符串，我们可以达到如下的目的：

1. 给定的字符串是否符合正则表达式的过滤逻辑（称作“匹配”）；

2. 可以通过正则表达式，从字符串中获取我们想要的特定部分。

1.1. 正则表达式的特点
1.  灵活性、逻辑性和功能性非常的强；

2.  可以迅速地用极简单的方式达到字符串的复杂控制。

3.  对于刚接触的人来说，比较晦涩难懂。

 

由于正则表达式主要应用对象是文本，因此它在各种文本编辑器场合都有应用，小到著名编辑器EditPlus，大到Microsoft Word、Visual Studio等大型编辑器，都可以使用正则表达式来处理文本内容。

 

 

2.   正则表达式基础知识
2.1. 元字符
元字符，又叫字符集，就是用一些特殊符号表示特定种类的字符或位置。

2.1.1.   匹配字符
. 匹配除换行符以外的任意字符

\w 匹配字母或数字或下划线或汉字

\s 匹配任意的空白符

\d 匹配数字

 

2.1.2.   匹配位置
\b 匹配单词的开始或结束

^ 匹配字符串的开始

$ 匹配字符串的结束

\G 上一个匹配的结尾（本次匹配开始）

\A 字符串开头(类似^，但不受处理多行选项的影响)

\Z 字符串结尾或行尾(不受处理多行选项的影响)

\z 字符串结尾(类似$，但不受处理多行选项的影响)

 

 

2.1.3.   重复
* 重复零次或更多次

+ 重复一次或更多次

? 重复零次或一次

{n} 重复n次

{n,} 重复n次或更多次

{n,m} 重复n到m次

 

2.2. 元字符
如果想匹配元字符本身或者正则中的一些特殊字符，使用\转义。例如匹配*这个字符则使用\*，匹配\这个字符，使用\\。

需要转义的字符：$, (, ), *, +, ., [, ], ?, \, ^, {, }, |

2.3. 字符类
当需要匹配明确的字符或字符集合时候，就用到字符类。

2.3.1.   特殊字符
·         \0hh 8进制值hh所表示的字符

·         \xhh 16进制值hh所表示的字符

·         \uhhhh 16进制值hhhh所表示的Unicode字符

·         \t Tab

·         \n 换行符

·         \r 回车符

·         \f 换页符

·         \e Escape

·         \cN ASCII控制字符。比如\cC代表Ctrl+C

·         \p{name} Unicode中命名为name的字符类，例如\p{IsGreek}

2.3.2.   陈列
·         [aeiou] 匹配一个元音字符

·         [.?!] 匹配给定的一个标点

范围

·         [0-9] 匹配0~9的数字，同\d

·         [a-z] 匹配所有小写字母

·         [a-zA-Z] 匹配所有字母

·         [a-z0-9A-Z_] 等同于\w

 

2.4. 正则表达式 反义
表示不属于元字符或者字符类的字符

2.4.1.   反义元字符
·         \W 匹配任意不是字母，数字，下划线，汉字的字符

·         \S 匹配任意不是空白符的字符

·         \D 匹配任意非数字的字符

·         \B 匹配不是单词开头或结束的位置

2.4.2.   反义字符类
·         [^x] 匹配除了x以外的任意字符

·         [^aeiou] 匹配除了aeiou这几个字母以外的任意字符

 

2.5. 正则表达式 分支条件
又叫逻辑运算符，在此X和Y表示两个表达式

·         XY X紧跟Y

·         X|Y 表示X或Y，从左到右，满足第一个条件就不会继续匹配了。

 

2.6. 正则表达式 反向引用
后面的表达式可以引用前面的某个分组，用\1表示，就好像分组1的值赋值给了\1这个变量，这个变量可以在后面任意位置引用。

·         \1 表示分组1匹配的文本

·         \k 表示分组Word匹配的文本

匹配重复两个的英文，例如匹配Hello Hello、lei123 lei123：

1.     (\w+)\s+\1

2.     (?\w+)\s+\k

2.7. 正则表达式 贪婪与懒惰
贪婪：匹配尽可能长的字符串

懒惰：匹配尽可能短的字符串

懒惰模式的启用只需在重复元字符之后加?既可。

·         *? 重复任意次，但尽可能少重复

·         +? 重复1次或更多次，但尽可能少重复

·         ?? 重复0次或1次，但尽可能少重复

·         {n,m}? 重复n到m次，但尽可能少重复

·         {n,}? 重复n次以上，但尽可能少重复

 

2.8. 正则表达式 处理选项
在表达式里插记号的方式来启用绝大多数的模式，在正则的哪里插入，就从哪里启用。

1.     (?i)：忽略大小写(CASE_INSENSITIVE)

2.     (?x)：忽略空格字符(COMMENTS)

3.     (?s)：.匹配任意字符，包括换行符（DOTALL）

4.     (?m)：多行模式（MULTILINE）

5.     (?u)：对Unicode符大小写不敏感（UNICODE_CASE），必须启用CASE_INSENSITIVE

6.     (?d)：只有'\n'才被认作一行的中止（UNIX_LINES）

2.9. 正则表达式 平衡组/递归匹配
平衡组用于匹配嵌套层次结构，常用于匹配HTML标签（当HTML内容不规范，起始标签和结束标签数量不同时，匹配出正确配对的标签），在此把表达式统一以\w为例。

·         (?'group'\w) 捕获的分组（\w匹配到的内容）命名为group，并压入堆栈

·         (?'-group'\w) 捕获分组（\w匹配到的内容）后，弹出group分组栈的栈顶内容（最后压入的捕获内容），堆栈本来为空，则本分组的匹配失败

·         (?(group)yes|no) 如果group栈非空匹配表达式yes，否则匹配表达式no

·         (?!) 零宽负向先行断言，由于没有后缀表达式，试图匹配总是失败

2.10.   正则表达式 注释
注释语法：(?#comment)，这个语法的内容会被正则忽略，用于注释含义。可以放在正则表达式的任意位置。

 

 

3.   捕获组的概念
捕获组可以通过从左到右计算其开括号来编号，编号是从1 开始的。例如，在表达式 ((A)(B(C)))中，存在四个这样的组：

1 ((A)(B(C)))

2 (A)

3 (B(C))

4 (C)

组零始终代表整个表达式。 以 (?) 开头的组是纯的非捕获组，它不捕获文本，也不针对组合计进行计数。
    与组关联的捕获输入始终是与组最近匹配的子序列。如果由于量化的缘故再次计算了组，则在第二次计算失败时将保留其以前捕获的值（如果有的话）例如，将字符串"aba" 与表达式(a(b)?)+ 相匹配，会将第二组设置为 "b"。在每个匹配的开头，所有捕获的输入都会被丢弃。

 

4.   Pattern&Matcher类
    Pattern类用于创建一个正则表达式,也可以说创建一个匹配模式,它的构造方法是私有的,不可以直接创建,但可以通过Pattern.complie(String regex)简单工厂方法创建一个正则表达式,Java代码示例: 

Pattern p=Pattern.compile("\\w+"); 
p.pattern();//返回 \w+ 
 
pattern() 返回正则表达式的字符串形式,其实就是返回Pattern.complile(String regex)的regex参数。
 

1.1. Pattern.split(CharSequence input)
Pattern有一个split(CharSequence input)方法,用于分隔字符串,并返回一个String[],我猜String.split(String regex)就是通过Pattern.split(CharSequence input)来实现的。

Java代码示例: 

Pattern p=Pattern.compile("\\d+"); 
String[] str=p.split("我的QQ是:456456我的电话是:0532214我的邮箱是:aaa@aaa.com"); 
结果:str[0]="我的QQ是:" str[1]="我的电话是:" str[2]="我的邮箱是:aaa@aaa.com" 

 

 

1.2. Pattern.matcher(String regex,CharSequence input)
Pattern.matcher是一个静态方法,用于快速匹配字符串,该方法适合用于只匹配一次,且匹配全部字符串。

Java代码示例: 

Pattern.matches("\\d+","2223");//返回true 
Pattern.matches("\\d+","2223aa");//返回false,需要匹配到所有字符串才能返回true,这里aa不能匹配到 
Pattern.matches("\\d+","22bb23");//返回false,需要匹配到所有字符串才能返回true,这里bb不能匹配到 
 

 

1.3. Pattern.matcher(CharSequence input)
说了这么多,终于轮到Matcher类登场了,Pattern.matcher(CharSequence input)返回一个Matcher对象.
Matcher类的构造方法也是私有的,不能随意创建,只能通过Pattern.matcher(CharSequence input)方法得到该类的实例. 
Pattern类只能做一些简单的匹配操作,要想得到更强更便捷的正则匹配操作,那就需要将Pattern与Matcher一起合作.Matcher类提供了对正则表达式的分组支持,以及对正则表达式的多次匹配支持。Java代码示例: 

Pattern p=Pattern.compile("\\d+"); 
Matcher m=p.matcher("22bb23"); 
m.pattern();//返回p 也就是返回该Matcher对象是由哪个Pattern对象的创建的 
 
1.4. Matcher.matches()/ Matcher.lookingAt()/ Matcher.find()
Matcher类提供三个匹配操作方法,三个方法均返回boolean类型,当匹配到时返回true,没匹配到则返回false 
matches()对整个字符串进行匹配,只有整个字符串都匹配了才返回true:

Java代码示例: 

Pattern p=Pattern.compile("\\d+"); 
Matcher m=p.matcher("22bb23"); 
m.matches();//返回false,因为bb不能被\d+匹配,导致整个字符串匹配未成功. 
Matcher m2=p.matcher("2223"); 
m2.matches();//返回true,因为\d+匹配到了整个字符串
我们现在回头看一下Pattern.matcher(String regex,CharSequence input),它与下面这段代码等价 
Pattern.compile(regex).matcher(input).matches() 
lookingAt()对前面的字符串进行匹配,只有匹配到的字符串在最前面才返回true:

Java代码示例: 

Pattern p=Pattern.compile("\\d+"); 
Matcher m=p.matcher("22bb23"); 
m.lookingAt();//返回true,因为\d+匹配到了前面的22 
Matcher m2=p.matcher("aa2223"); 
m2.lookingAt();//返回false,因为\d+不能匹配前面的aa 
 

find()对字符串进行匹配,匹配到的字符串可以在任何位置。

Java代码示例: 

Pattern p=Pattern.compile("\\d+"); 
Matcher m=p.matcher("22bb23"); 
m.find();//返回true 
Matcher m2=p.matcher("aa2223"); 
m2.find();//返回true 
Matcher m3=p.matcher("aa2223bb"); 
m3.find();//返回true 
Matcher m4=p.matcher("aabb"); 
m4.find();//返回false 
 

1.5. Matcher.start()/ Matcher.end()/ Matcher.group()
当使用matches(),lookingAt(),find()执行匹配操作后,就可以利用以上三个方法得到更详细的信息. 
start()返回匹配到的子字符串在字符串中的索引位置. 
end()返回匹配到的子字符串的最后一个字符在字符串中的索引位置. 

group()返回匹配到的子字符串 

Java代码示例: 

Pattern p=Pattern.compile("\\d+"); 
Matcher m=p.matcher("aaa2223bb"); 
m.find();//匹配2223 
m.start();//返回3 
m.end();//返回7,返回的是2223后的索引号 
m.group();//返回2223 
 
Mathcer m2=m.matcher("2223bb"); 
m.lookingAt();   //匹配2223 
m.start();   //返回0,由于lookingAt()只能匹配前面的字符串,所以当使用lookingAt()匹配时,start()方法总是返回0 
m.end();   //返回4 
m.group();   //返回2223 
 
Matcher m3=m.matcher("2223bb"); 
m.matches();   //匹配整个字符串 
m.start();   //返回0,原因相信大家也清楚了 
m.end();   //返回6,原因相信大家也清楚了,因为matches()需要匹配所有字符串 
m.group();   //返回2223bb 
 

说了这么多,相信大家都明白了以上几个方法的使用,该说说正则表达式的分组在java中是怎么使用的. 
start(),end(),group()均有一个重载方法它们是start(int i),end(int i),group(int i)专用于分组操作,Mathcer类还有一个groupCount()用于返回有多少组. 
Java代码示例: 

Pattern p=Pattern.compile("([a-z]+)(\\d+)"); 
Matcher m=p.matcher("aaa2223bb"); 
m.find();   //匹配aaa2223 
m.groupCount();   //返回2,因为有2组 
m.start(1);   //返回0 返回第一组匹配到的子字符串在字符串中的索引号 
m.start(2);   //返回3 
m.end(1);   //返回3 返回第一组匹配到的子字符串的最后一个字符在字符串中的索引位置. 
m.end(2);   //返回7 
m.group(1);   //返回aaa,返回第一组匹配到的子字符串 
m.group(2);   //返回2223,返回第二组匹配到的子字符串 
 

现在我们使用一下稍微高级点的正则匹配操作,例如有一段文本,里面有很多数字,而且这些数字是分开的,我们现在要将文本中所有数字都取出来,利用java的正则操作是那么的简单. 
Java代码示例: 

Pattern p=Pattern.compile("\\d+"); 
Matcher m=p.matcher("我的QQ是:456456 我的电话是:0532214 我的邮箱是:aaa123@aaa.com"); 
while(m.find()) { 
     System.out.println(m.group()); 
} 
 

输出:

456456 
0532214 
123 
 

如将以上while()循环替换成:

while(m.find()) { 
     System.out.println(m.group()); 
     System.out.print("start:"+m.start()); 
     System.out.println(" end:"+m.end()); 
} 
则输出:

456456 
start:6 end:12 
0532214 
start:19 end:26 
123 
start:36 end:39
 

现在大家应该知道,每次执行匹配操作后start(),end(),group()三个方法的值都会改变,改变成匹配到的子字符串的信息,以及它们的重载方法,也会改变成相应的信息. 
注意:只有当匹配操作成功,才可以使用start(),end(),group()三个方法,否则会抛出java.lang.IllegalStateException,也就是当matches(),lookingAt(),find()其中任意一个方法返回true时,才可以使用。

5.   附录
 

https://www.cnblogs.com/ggjucheng/p/3423731.html

 

https://www.w3cschool.cn/rxoyts/7yauwozt.html
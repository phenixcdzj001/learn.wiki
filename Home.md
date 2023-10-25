```python
import sys; 
if not "/home/a/" in sys.path:
    sys.path.append("/home/a/") 
if not 'b' in sys.modules:
    b = __import__('b')
else:
    exec('import b')
    b = exec('reload(b)')
```
Verilog、System Verilog及System c，uvm


<br/>
https://www.cnblogs.com/mingfan/p/15795693.html

GTM、UTC、时区
https://zhuanlan.zhihu.com/p/135951778
https://www.cnblogs.com/aliwa/p/7826668.html
https://zhuanlan.zhihu.com/p/435892095


基于知识图谱的《红楼梦》人物关系可视化（讲解篇）https://zhuanlan.zhihu.com/p/360877984

用python分析小说人物关系（二）——实战篇 https://zhuanlan.zhihu.com/p/141244519

python game：pygame、freegames


一致性哈希算法：

https://zhuanlan.zhihu.com/p/129049724

https://zhuanlan.zhihu.com/p/166126098

Flyway详解：
https://blog.csdn.net/Jiao1225/article/details/129590660


Python人工智能学习路线：https://zhuanlan.zhihu.com/p/417264238

LangChain实战：大语言模型理解代码库 https://www.51cto.com/article/767215.html
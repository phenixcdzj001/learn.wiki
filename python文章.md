http://enjoyms.com:8081/2018/10/15/Tornado%E7%9A%84%E4%B8%80%E4%BA%9B%E7%A0%94%E7%A9%B6/

https://github.com/ictar/python-doc/blob/master/Python%20Common/Python%203.5%E4%B8%ADasync%E5%92%8Cawait%E6%80%8E%E4%B9%88%E4%BC%9A%E5%B7%A5%E4%BD%9C%E5%91%A2%EF%BC%9F.md

http://www.cnblogs.com/FG123/FG123/p/9934279.html


https://cloud.tencent.com/developer/article/1033391

https://segmentfault.com/a/1190000015619549


https://docs.python.org/zh-cn/3/library/asyncio-task.html


### Python Selenium小栗子

1、安装python（建议msi安装，自动配置环境变量)
https://www.python.org/ 
2、配置C:\Users\[user目录]\pip\pip.ini
3、安装selenium
pip install selenium
4、下载与chrome版本对应的chromedriver，[下载地址](https://chromedriver.storage.googleapis.com/index.html)

```python
import os
from selenium import webdriver
from selenium.webdriver.common.by import By

if __name__ == '__main__':
    url = 'http://www.baidu.com'
    executable_path = "./chromedriver.exe"
    os.environ["webdriver.chrome.driver"] = executable_path
    ## 定义配置对象
    options = webdriver.ChromeOptions()

    options.add_argument("--user-data-dir=" + 
      r"C:\Users\xxx\AppData\Local\Google\Chrome\User Data")
    # 不关闭浏览器
    options.add_experimental_option("detach", True)
    browser = webdriver.Chrome(executable_path,chrome_options=options)
    ## 最大化窗口
    browser.maximize_window()
    ## 打开地址
    browser.get(url)
    ## 等待页面加载，最多30秒
    browser.implicitly_wait(30)
    ## 定位搜索框元素后输入搜索值
    browser.find_element(By.ID, 'kw').send_keys('java动态代理')
    ## 点击搜索按钮
    browser.find_element(By.ID, 'su').click()
```
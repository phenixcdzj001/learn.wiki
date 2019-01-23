Flask基础知识
安装flask
pip install flask

Hello world
from flask import Flask 
app = Flask(__name__)

@app.route("/")
def index():
    return "Hello,World"
if __name__ == '__main__':
    app.run()


运行后，默认启动5000端口
路由与反向路由
路由
@app.route("/users/<id>", methods=["GET"])
def hello_user(id):
    return "Hello,User:{0}".format(id)

Methods可以是GET或POST；
反向路由 url_for
from flask import Flask, request, url_for
@app.route("/antiRoute/<funcName>")
def anti_route(funcName):
    request_id = request.args.get("request_id")
    # 对于hello_user，url_for需要加入其他参数，如values是id
    return "{0} url is: {1}".format(funcName, url_for(funcName))


模板
初识render_template
render_template用以实现模板的渲染，后台接口可以给模板传递参数，下面给出示例感受一下。
创建templates目录，在该目录下创建index.html，内容如下：
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>index</title>
</head>
<body>
    <h1>{{content}}</h1>
</body>
</html>
实现restful接口，代码为：
@app.route("/")
def template_hello():
    content = "Hello,World!!!!"
    return render_template("index.html",content=content)

模板中以{{ 变量名称 }}的方式获取后台对象，这里的变量就是content, render_template方法中的参数定义为可变参数**values，故而可以输入多个变量；
IF语句
定义User类
class User(object):
    __slots__=('id', 'name')

    def __init__(self, id, name):
        self.id = id
        self.name = name

实现restful接口
@app.route("/user /<id>")
def show_user(id):
    if int(id) == 1:
        user = User(1,"Xiao Hong")
    else:
        user = None
    return render_template("user_info.html",user=user)


实现模板user_info.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>User Info</title>
</head>
<body>
    {% if user %}
    <table>
        <thead>
            <tr>
                <th>ID</th>
                <th>Name</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>{{ user.id }}</td>
                <td>{{ user.name }}</td>
            </tr>
        </tbody>

        <tfoot>
            <tr>
                <td colspan="2">end</td>
            </tr>
        </tfoot>


    </table>
    {% else %}
    <h1> no user !!!</h1>
    {% endif %}
</body>
</html>

For语句
@app.route("/users")
def show_users():
    users = []
    users.append(User(1,"xiao ming"))
    users.append(User(2, "xiao hong"))
    users.append(User(3, "xiao wang"))
    return render_template("user_list.html", users=users)

实现模板user_list.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>User List</title>
</head>
<body>
    <table>
        <thead>
            <tr>
                <th>ID</th>
                <th>Name</th>
            </tr>
        </thead>

        <tbody>
            {% for user in users %}
                <tr>
                    <td>{{ user.id }}</td>
                    <td>{{ user.name }}</td>
                </tr>

            {% endfor %}
         </tbody>

        <tfoot>
            <tr>
                <td colspan="2">--------foot--------</td>
            </tr>
        </tfoot>
    </table>
</body>
</html>

模板的继承
我们可以设置母版，保持页面的头部或底部样式不变，如同PPT一样
base.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <div>
        <h1>Header</h1>
    </div>
    <div>
        {% block content %}
        {% endblock %}
    </div>
    <div>
        <h1>Footer</h1>
    </div>
</body>
</html>

one.html
{% extends "base.html" %}
{% block content %}
    <h2>This is one.html</h2>
{% endblock %}
two.html
{% extends "base.html" %}
{% block content %}
    <h2>This is two.html</h2>
{% endblock %}
接口实现
@app.route("/one")
def one():
    return render_template("one.html")

@app.route("/two")
def two():
    return render_template("two.html")

消息提示
模板msg.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Flash Demo</title>
</head>
<body>
    <h1> Flash Demo</h1>
    <h2>{{ get_flashed_messages()[0] }}</h2>
</body>
</html>

使用get_flashed_messages()获取flash闪存的消息内容，该方法返回的是一个数组
Restful接口
from flask import flash
app.secret_key="ssss"
@app.route("/msg")
def msg():
    flash("I'm a message.")
    return render_template("msg.html")

在使用flash的时候需要配置app.secret_key用以给flash的消息内容加密

errorhandler
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <h1>你要的页面去火星了</h1>
</body>
</html>
接口定义：
from flask import abort
@app.route("/error")
def abort_error():
    abort(404)

@app.errorhandler(404)
def not_found(e):
    return render_template("404.html")


 
Flask Web开发
CGI  通用网关接口
Python Web服务器
python自带web服务器
web服务器模块有以下三种：
	SimpleHTTPServer: 包含执行GET和HEAD请求的SimpleHTTPRequestHandler类。
	BaseHTTPServer: 提供基本的Web服务和处理器类，分别是HTTPServer和BaseHTTPRequestHandler。
	CGIHTTPServer: 包含处理POST请求和执行CGIHTTPRequestHandler类
在DOS里进入服务器根目录的路径下，输入命令“python -m SimpleHTTPServer 8080”即可启动一个服务器
创建目录cgi-bin[必须这个名字],在其中新建main.py
#!/usr/bin/env python
# -*-coding:UTF-8-*-
# @Time: 2019/1/22 14:56
# @Author: en:zhu jin
# @File: main.py
# Description: None


print("Content-type:text/html \n\n")
print("Hello Web Development")

Cmd定位到cgi-bin所在的目录，执行命令“python -m CGIHTTPServer 8080”
输入地址“http://127.0.0.1:8080/cgi-bin/main.py”访问，返回结果如图：
 
引用cgi模块，获取链接参数
#!/usr/bin/env python
# -*-coding:UTF-8-*-
# @Time: 2019/1/22 15:10
# @Author: en:zhu jin
# @File: main.py
# Description: None

import cgi, cgitb

form1 = cgi.FieldStorage()
name=form1.getvalue("name")

print("Content-type:text/html \n\n")
if name:
    print("Hello, " + name)
else:
    print("Hello, CGI")


Apache服务器

CGI示例


Python web框架
	Django：
文档多，全套的解决方案，强大的URL路由配置，自助管理后台；
系统耦合高，自带的ORM不够强大，Template比较弱；                
	Web.py
	Tornado
	Flask  微框架，自主选择模块，便于扩展；          
	Bottle微框架


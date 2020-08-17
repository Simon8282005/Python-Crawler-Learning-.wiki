# 第十天：
### BeautifulSoup 库的使用：解析 requests 库返回的内容
上代码！！！：
```python
import requests as re

r = re.get("http://python123.io/ws/demo.html") # 这个 url 是一个测试用的网页
```
到这里大概和之前使用 requests 库的方法一模一样
我们试试看输出内容
```python
r.text

# Ouput:
>'<html><head><title>This is a python demo page</title></head>\r\n<body>\r\n<p class="title"><b>The demo python introduces several python courses.</b></p>\r\n<p class="course">Python is a wonderful general-purpose programming language. You can learn Python from novice to professional by tracking the following courses:\r\n<a href="http://www.icourse163.org/course/BIT-268001" class="py1" id="link1">Basic Python</a> and <a href="http://www.icourse163.org/course/BIT-1001870001" class="py2" id="link2">Advanced Python</a>.</p>\r\n</body></html>'
```
我们发现网页的源代码是被爬取回来了，但是很乱，看不懂啊，咋办呢？嘿嘿嘿，现在是 BeautifulSoup 登场的时候了
```python
from bs4 import BeautifulSoup as bs # 从 bs4 导入 BeautifulSoup, 并用 bs 缩写来代替
```
然后创建一个 demo 变量来保存 r.text 的内容，方便我们以后的使用
```python
demo = r.text
```
让我们来开始煮汤吧
```python
soup = bs(demo, "html.parser")
```
上面那行代码是告诉 BeautifulSoup 使用 html 的格式来解析 demo,其中：
- demo = r.text
- "html.parser" = 以 html 的形式解析 demo 里的内容
结果：
```html
<html>
 <head>
  <title>
   This is a python demo page
  </title>
 </head>
 <body>
  <p class="title">
   <b>
    The demo python introduces several python courses.
   </b>
  </p>
  <p class="course">
   Python is a wonderful general-purpose programming language. You can learn Python from novice to professional by tracking the following courses:
   <a class="py1" href="http://www.icourse163.org/course/BIT-268001" id="link1">
    Basic Python
   </a>
   and
   <a class="py2" href="http://www.icourse163.org/course/BIT-1001870001" id="link2">
    Advanced Python
   </a>
   .
  </p>
 </body>
</html>
```
怎么样啊？是不是变得比较容易读了啊？哈哈哈哈哈哈
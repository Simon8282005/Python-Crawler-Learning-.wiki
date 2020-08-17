# 第十二天
### BeautifulSoup 基本元素的使用列子
- ps：这课搞得我有点晕，也有点听不懂 XD
话不多说，进入正题：

## 复习一下上一篇讲的
### Beautiful Soup 类的基本元素（也可以说是HTML中的基本元素）

- tag : 标签，最基本的信息组织单元，分别为`<>`和`</>`标明开头和结尾
- Name ： 标签的名字，`<p> ... </p>`的名字是’p’, 格式： `<tag>.name`
- Attributes ： 标签的属性，字典形式组织，格式：`<tag>.attrs`
- NavigableString : 标签内非属性字符， `<> ... </>`中的字符串，格式：`<tag>.string`
- Comment： 标签内字符串的注解部分，一种特殊情况的Comment类型

```python
from bs4 import BeautifulSoup as bs
import requests as re

r = re.get("http://python123.io/ws/demo.html")
demo = r.text
soup = bs(demo, "html.parser")
```
还是一样的步骤，一样的代码 XD
### `soup.<Tag>`
```python
print(soup.p)
```
**Output**: 
>`<p class="title"><b>The demo python introduces several python courses.</b></p>`

就是说，我们可以用 `soup.p` 来获得 html 代码中以 `<p> ... </p>` 标签包围的内容
### `<Tag>.name`
```python
print(soup.p.name)
```
**Output**: 
>`'p'`

想要获得标签的名字的话的可以用 `soup.p.name` 来获得
## 上行遍历
### `<Tag>.parent` （也可以 `soup.a.parents` , 返回的是 `<a>` 标签所有的父标签或父节点）
```python
print(soup.p.parent)
```
**Output**: 
```html
<body>
<p class="title"><b>The demo python introduces several python courses.</b></p>
<p class="course">Python is a wonderful general-purpose programming language. You can learn Python from novice to professional by tracking the following courses:
<a class="py1" href="http://www.icourse163.org/course/BIT-268001" id="link1">Basic Python</a> and <a class="py2" href="http://www.icourse163.org/course/BIT-1001870001" id="link2">Advanced Python</a>.</p>
</body>
```
这是获得 `<p>` 标签父母的内容的方法 XD
### `soup.<Tag>.parent.name` 
```python
print(soup.p.parent.name)
```
**Output**: 
>`'body'`

单单想要获得 `<p>` 标签父母的内容的话，可以用这个来获得

### `soup.<Tag>.string`
```python
print(soup.p.string)
```
**Output**: 
>`'The demo python introduces several python courses.'`

获得 `<p>` 标签的内容可以用这个方法

### `soup.<Tag>.parent.string`
```python
print(soup.p.parent.string)
```
**Output**: 
>`Null`

获得 `<p>` 标签父母内容的方法，但因为 `<p>` 标签父母是 `<body>` , 所以输出为空
### `soup.<Tag>.attrs`
```python
print(soup.p.attrs)
```
**Output**: 
>`{'class': ['title']}`

这个就是获得 `soup.p` 里的参数

## 这课有点乱啊 XD
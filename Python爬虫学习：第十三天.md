# 第十三天
### 基于 bs4 库的 HTML 内容遍历方法
HTML 基本格式
```
	|	<html> 	
	|	  |      \ 
	|	  |         \	
	|	  |           \ 
	|	  |              \
       \ /	  |                \
	'	<head> --->          <body>          .
		  |		  /	     \      / \
		  | 		 /            \	     |
		<title>		<p>	      <p>    |
		  	         |	     /   \   |
			        <b>	   <a>	 <a> |

	|   
	|    下行遍历                 
       \ /                 
	'

	-----> 平行遍历         

	 .
 	/ \    
	 |     上行遍历
	 |
	 |
```
### BeautifulSoup 的遍历方式可以分为三个，分别是：
- 下行遍历
- 平行遍历
- 上行遍历

## 下行遍历：
```
    属性                  说明
- .contents      子节点的列表，将`<tag>`所有的儿节点存入列表（比如`<head>.contents`就是`<head>`）
- .children      子节点的送代类型，与.contents类似，用于循环遍历儿子节点(同上)
- .descendants   子孙节点的送代类系，包含所以子孙节点，用于循环遍历（比如`<body>.descendants`就是`<p>, <b>, <a>`）
后两个只能用在 for 循环中
```

下行遍历的实现：
```python
for child in soup.body.children:  遍历儿子节点
	print(child)

for child in soup.body.descendants:  遍历子孙节点
	print(child)
```
### `- soup.head.contents  # head 的儿子节点`
**Output**:

>`[<title>This is a python demo page</title>]`

### `- soup.body.contents  # body 的儿子节点`
**Output**:

>`['\n', <p class="title"><b>The demo python introduces several python courses.</b></p>, '\n', <p class="course">Python is a wonderful general-purpose programming language. You can learn Python from novice to professional by tracking the following courses:
<a class="py1" href="http://www.icourse163.org/course/BIT-268001" id="link1">Basic Python</a> and <a class="py2" href="http://www.icourse163.org/course/BIT-1001870001" id="link2">Advanced Python</a>.</p>, '\n']`

### `- len(soup.body.contents)  # 查看 body 有多少个儿子节点`
**Output**:

>`5`

### `- soup.body.contents[1]  # 打印 dody 的第一个儿子节点`
**Output**：

>`<p class="title"><b>The demo python introduces several python courses.</b></p>`

## **平行遍历**

### .**next_sibling**
- 说明：返回按照 HTML 文本顺序的下一个平行节点

### .**previous_sibling**
- 说明：返回按照 HTML 文本顺序的上一个平行节点

### .**next_siblings**
- 说明：送代类型，返回按照 HTML 文本顺序的后续所有平行节点标签

### .**previous_sibling**
- 说明：送代类型，返回按照 HTML 文本顺序的前续所有平行节点标签

！！！注意，平行遍历必须发生在同一个父节点下，比如这段文本中：
```html
<html>
    <head>
        <title>Hello World</title>
    </head>
    <body>
        <h1>Hello Python XD</h1>
        <p>Just for test</p>
    </body>
</html>
```
`<title>` 和 `<h1>` 之间不是平行遍历，因为它们两个的父标签不一样, 所以我们不能通过 `<title>` 直接获得 `<h1>` 标签。 而`<h1>` 就能直接获得 `<p>` 标签， 因为它们的父节点是一样的

## 列子：
### `soup.a.next_sibling  # 后一个平行节点`

**Output：** >`' and '`

这里我们看到`<a>` 标签的下一个节点是一个字符串， 虽然HTML 是由标签来组织的，但是标签和标签之间的 `NavigableString` 还是可以构成一个节点的。所以我们不能理所当然的认为使用平行遍历的下一个内容一定是标签信息，也有可能是一串字符串类型的信息。

### `soup.a.next_sibling.next_sibling  # 后一个平行节点的后后一个平行节点` 
**Output**： 
>`<a class="py2" href="http://www.icourse163.org/course/BIT-1001870001" id="link2">Advanced Python</a>`

### `soup.a.previous_sibling  # 上一个平行节点`
**Output：**
>`'Python is a wonderful general-purpose programming language. You can learn Python from novice to professional by tracking the following courses:\r\n'`

### `soup.a.previous_sibling.prebious_sibling  # 上一个平行节点的上一个平行节点`、
**Output:** 
>`Null`

### `soup.a.parent`
**Output**: 
>`<p class="course">Python is a wonderful general-purpose programming language. You can learn Python from novice to professional by tracking the following courses:
<a class="py1" href="http://www.icourse163.org/course/BIT-268001" id="link1">Basic Python</a> and <a class="py2" href="http://www.icourse163.org/course/BIT-1001870001" id="link2">Advanced Python</a>.</p>`

我们发现`<a>` 节点的父亲节点是一个 `<p>` 节点

### 平行遍历的实现
```python
# 遍历后续节点
for sibling in soup.a.next_sibling:
    print(sibling)

# 遍历前续节点
for sibling in soup.a.previous_sibling:
    print(sibling)

```
哈！！！今天就学到这里，明天continue XD
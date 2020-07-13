# 第一天：
### 废话不多说，上列子：

`import requests as re`

`# r 是response对象，包含从服务器获得的所有信息`

`r = re.get('https://www.youtube.com/watch?v=Q-muhl0_p8k')  `

`print(r.status_code)  # 200, 如果不是200则代表访问失败`

`# print(r.headers)  # 获取‘头部’信息`

`print(r.text)  # 获得内容，都是乱码`

`print(r.encoding)  # 获得编码形式`

`print(r.apparent_encoding)  # 获得备选编码形式`

`print('\n------------------------ After Modified Encoding ------------------\n')`

`r.encoding = 'utf-8'  # 替换编码形式成utf-8`

`print(r.text)  # 才次输出，看看结果`

### 理解Response的编码：
- r.encoding: 从网页的 charset 中猜测编码形式，如果header中不存在charset，则设定默认编码为ISO-8859-1(不能显示中文)
- r.apparent_encoding: 分析网页，获得编码形式

结论：r.apparent_encoding 比 r.encoding 更准确

### 爬取网页的流程：
- r.status_code 来检查是否连接成功
	- 成功的话，用 r.text r.encoding r.apparent_encoding r.content 来解析网页内容
	- 失败的话：代表有错误

### Requests 库基础：

- r = re.get(url, params, **kwargs)
- url = 网址
- params = url中额外的参数
- **kwargs = 12个控制访问的参数

- r 是response对象，包含从服务器获得的所有信息

`r = re.get('https://www.google.com')`

`print(r.status_code)  # 200, 如果不是200则代表访问失败`

`print(r.headers)  # 获取‘头部’信息`

### Response 类的方法：
- r.status_code  # http请求的返回状态，200表连接成功，404是失败
- r.text  # 获得网络页面的字符串形式
- r.encoding  # 从http header中猜测出来的编码方式
- r.apparent_encoding  # 从内容分析出来的编码方式
- r.content  # 从二进制形式还原文件
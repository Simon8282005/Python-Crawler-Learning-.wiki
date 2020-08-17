# 第七天
### 实列2：百度/360 搜索引擎提交关键词
搜索引擎关键词接口（API）：
- 百度：http://www.baidu.com/s?ws=keyword

- 360：http://www.so.com/s?q=keyword

我们只需要替换掉 keyword 就可以实现搜索了，let‘s go ！！！

```python
import requests as re

keyword='Python'
try:
    kv = {'q':keyword}  # 创建一个字符串，保存要搜索的关键字
    r = re.get("http://www.so.com/s", params = kv)  # 使用 params 参数，向搜索引擎提交关键字，并把搜素结果爬回来 XD
    print('URL: ',r.url)  # 打印URL Output：‘http://www.so.com/s?q=Python’
    print(len(r.text))  # 返回搜索结果的长度（多少个搜索结果）Outpu：305820
except:
    print('Error')

```
### 至于为什么是用 360 而不是百度呢？因为网路不给力，爬取百度的时候出现了错误，所以只能爬 360 的了（众：还有google，yahoo 还有 bing 勒）
### 那要如何解析爬取回来的结果呢？别急，之后我们会提到的 ：P
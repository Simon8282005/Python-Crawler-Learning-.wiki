# 第二天：

### HTTP 协议:

HTTP: Hypertext Transfer Protocol,超文本传输协议
HTTP是一个基于"请求与响应"模式的、无状态的应用层协议
- “请求与响应” ： 用户发起请求，服务器发起响应这么一个协议
- 无状态 : 第一次请求与第二次请求没有关联性
- 应用层协议 ： 工作又TTP协议之上

HTTP协议使用URL作为定位网络资源的标记（URL相当于网络上的文件路径）

URL格式： http://host[:post][path]
- host： Internet主机域名或IP地址
- port： （这个可以省略）端口号，默认是80
- path：资源路径（URL）

HTTP 协议对资源的操作:
- GET: 请求获得UTL位置的资源
- HEAD： （文件如果很大的话）只获得头部资源
- POST： 在URL位置的资源后面添加新的数据
- PUT： 在URL位置储存一个资源，覆盖原本对应URL位置的资源（删除原本的资源）
- PATCH： 改变该资源的部分内容
- DELETE： 删除对应URL的资源

上图：

![用户协议：](https://github.com/Simon8282005/Python-Crawler-Learning-/blob/master/1.png)

# HTTP 协议与 Requests 库的一致性
![](https://github.com/Simon8282005/Python-Crawler-Learning-/blob/master/2.png)

### Head方法（获得文件头部信息，无法获得文件的内容，故比较省流量）：
![Reaquests.head](https://github.com/Simon8282005/Python-Crawler-Learning-/blob/master/Requests.head().png)

### Post方法（提交数据，默认储存到”form“中）：
![Requests.post](https://github.com/Simon8282005/Python-Crawler-Learning-/blob/master/Requests.post().png)
### 如果是单纯字符串的话，则会被储存在“data“中
![Requests.post(char)](https://github.com/Simon8282005/Python-Crawler-Learning-/blob/master/Requests.post(%E5%AD%97%E7%AC%A6%E4%B8%B2).png)
### Put方法和Post方法差不多，只不过会将所以资源覆盖掉，而post只会覆盖掉一个指定的资源：
![Requests.put()](https://github.com/Simon8282005/Python-Crawler-Learning-/blob/master/Requests.put().png)

# 通用代码框架
```python
import requests

def getHTMLtext(url):
    try:
        r = requests.get(url, timeout = 30)
        r.raise_for_status()  # 如果状态不是两百，引发HTTPError异常
        r.encoding = 'utf-8'  # 也可以这样写: r.encoding = r.apparent_encoding
        return r.text
    except:
        return '\n错误'

if __name__ == '__main__':
    url = 'http://www.baidu.com'
    print(getHTMLtext(url))
```
# Requests 库异常：

- requests.ConnectionError: 网络连接异常
- requests.HTTPError： HTTP错误异常
- requests.URL.Required: URL缺失异常
- requests.TooManyRedirects: 超过最大重定向数，产生异常
- requests.ConnectTimeout: 连接服务器异常（包过回传内容）
- requests.Timeout: 请求URL连接时异常（不包过回传内容，仅仅是连接网速等等问题连接不到服务器）


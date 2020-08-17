# 第九天：
### Ip地址实属地爬取
- 嘿嘿嘿，意思就是说可以从你的IP地址知道你是在哪里连上网络的，像不像黑客啊？哈哈哈 让我们开始搞吧！

代码:
```python
import requests as re

url = "http://m.ip138.com/ip.asp?ip="

try:
    r = re.get(url + "202.204.80.112")
    r.raise_for_status
    r.encoding = 'UTF-8'
    print('Done')
except:
    print('Error')
```
但这个代码不知道咋的出错了，一直卡在 re.get() 这里。但没事啦，最起码懂得运作原理就行：向 ip138 网站提交 202.204.80.112 的 ip 地址请求，然后将结果返回并显示出来，就完成了获取 ip 地址地点的程序。Requests 库的学习告一段落，接下来是学习 Beutiful Soup，加油 ！！！
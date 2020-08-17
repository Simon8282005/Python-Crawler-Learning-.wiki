# 第八天：
### 实列四：网络图片的爬取

网络图片链接的格式：
http://www.example.com/picture.jpg

国家地理：
http://www.nationalgeographic.com.cn/

选择一个图片Web页面：
http://www.nationalgeographic.com.cn/photography/photo_of_the_day/3921.html

图片列子：
http://image.nationalgeographic.com.cn/2017/0211/20170211061910157.jpg

代码：
```python
import requests as re
import os

print(os.listdir())  # 输出文件下的目录
url = "http://image.nationalgeographic.com.cn/2017/0211/20170211061910157.jpg"  # 图片网址
root = "Desktop/"  # 保存图片的文件位置
path = root + url.split('/')[-1]  # 获得图片的原名（XXX.jpg）来作为图片的名字
print('Paht: ',path)

try:
    # 如果保存图片的文件夹不存在，创建一个名为 Desktop 的文件夹
    if not os.path.exists(root):
        os.mkdir(root)
    # 如果文件夹存在，但图片不存在，就从网上把图片爬取下来
    if not os.path.exists(path):
        r = re.get(url)
        with open(path,'wb') as f:  # ‘wb’是可写入的意思
            f.write(r.content)  # r.content 是r所保存的信息（图片的二进制数据）
            f.close()
            print('Done !!!')
    else:
        print('File already exists')
except:
    print('Error')
```
结果真的可以从网上获取图片！！！
顺着上面的代码，我也开发了一个下载网上图片的小工具。虽然挺简单的，但重点是我乐在其中 XD

### 图片爬取工具代码：
```python
import requests as re
import os

print(os.listdir())
url = input('Enter image url: ')
root = input('File name: ')
path = root + '/' + url.split('/')[-1]
print('Path: ',path)

try:
    if not os.path.exists(root):
        os.mkdir(root)
    if not os.path.exists(path):
        r = re.get(url)
        with open(path, 'wb') as f:
            f.write(r.content)
            f.close
            print('Done !!!')
    else:
        print('File already exists.')
except:
    print('Ooops ! Somethings went wrong.')
```
老实说我只是改了几行代码而已，没啥大不了的哈哈哈 XD
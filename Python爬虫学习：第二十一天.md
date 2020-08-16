16/8/2020
### 第二十一天
# '中国最好大学排名'实列优化

**中文字符对齐问题：**

优化前：
![优化前](https://github.com/Simon8282005/Python-Crawler-Learning-/blob/master/Day%2038/%E4%BC%98%E5%8C%96%E5%89%8D.png)

优化后：
![优化后](https://github.com/Simon8282005/Python-Crawler-Learning-/blob/master/Day%2038/%E4%BC%98%E5%8C%96%E5%90%8E.png)

代码：
```
tplt = '{0:^10}\t{1:{3}^10}\t{2:^10}' # {3} 代表说用第三个变量 chr(12288) 中文字符来填充，而不是英文字符
    print(tplt.format('排名', '学校名称', '总分', chr(12288))) # chr(1288) 是中文填充符
```

这个问题是因为系统填充文字的时候使用的是英文填充符，要知道英文的填充符和中文的宽度可是不一样的，所以就造成了
这个 bug。解决方案就是说让系统要填充空白格的时候使用中文填充符 `chr(12288)` 而不是英文填充符, 这样 bug 就解决了 XD
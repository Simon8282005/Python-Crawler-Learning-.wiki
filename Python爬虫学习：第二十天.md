15.8.2020

# 豆瓣电影排名

顺着昨天的‘中国最好大学排名’的列子，我改了改代码，变成了‘电影排名去了’ XD
```
import requests
from bs4 import BeautifulSoup
import bs4

def getHTMLText(url):
    try:
        kv = {'user-agent':'Mozilla/5.0'}
        r = requests.get(url, headers = kv,timeout = 50)
        r.raise_for_status
        r.encoding = 'utf-8'
        return r.text
    except:
        return ' '

def fillMoviesList(mlist, html):
    soup = BeautifulSoup(html, 'html.parser')
    for ol in soup.find('ol'):
        if isinstance(ol, bs4.element.Tag):
            ols = ol('span')
            mlist.append([ols[0].string, ols[1].string, ols[2].string])

def printMoviesList(mlist, num):
    print('名次', '电影名')
    for i in range(num):
        m = mlist[i]
        print(str(i)+'.', '{:^10}\t{:^10}'.format(m[0], m[1]))

def main():
    minfo = []
    url = "https://movie.douban.com/top250"
    html = getHTMLText(url)
    fillMoviesList(minfo, html)
    printMoviesList(minfo, 20)

main()
```
改变不大，但最起码有比较懂得实现原理了 XD
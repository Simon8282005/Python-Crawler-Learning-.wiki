15.8.2020

# 豆瓣电影排名

顺着昨天的‘中国最好大学排名’的列子，我改了改代码，变成了‘电影排名去了’ XD
```python3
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

**Output:**
```bash
名次 电影名
0.   肖申克的救赎        / The Shawshank Redemption
1.    霸王别姬           / 再见，我的妾  /  Farewell My Concubine
2.    阿甘正传           / Forrest Gump
3.  这个杀手不太冷        / Léon  
4.   泰坦尼克号          / Titanic
5.    美丽人生           / La vita è bella
6.    千与千寻           / 千と千尋の神隠し
7.   辛德勒的名单        / Schindler's List
8.    盗梦空间           / Inception
9.  忠犬八公的故事       / Hachi: A Dog's Tale
10.   海上钢琴师         / La leggenda del pianista sull'oceano
11.   楚门的世界         / The Truman Show
12.  三傻大闹宝莱坞      / 3 Idiots
13.    星际穿越          / Interstellar
14.   机器人总动员       / WALL·E 
15.   放牛班的春天       / Les choristes
16. 大话西游之大圣娶亲   / 西遊記大結局之仙履奇緣
17.     熔炉               / 도가니  
18.   疯狂动物城         / Zootopia
19.    无间道              / 無間道
```
改变不大，但最起码有比较懂得实现原理了 XD
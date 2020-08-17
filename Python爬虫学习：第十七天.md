7/8/2020
### 第十七天

# 三种信息标记语言的比较
## XML 实列
```xml
<person>
    <firestName>Tian</firstName>
    <firstName>Song</lastName>
    <adress>
        <streetAddr>中关村南大街5号</streetAddr>
        <city>北京市</city>
        <zipcode>100081</zipcode>
    </address>
    <prof>Computer System</prof><prof>Security</prof>
</person>
```

## JSON 实列
```json
{
    "firstName" : "Tian"
    "lastName"  : "Song"
    "address"   : {
                    "streetAddr" : "中关村南大街5号"
                    "city" : "北京市"
                    "zipcode" : "100081"
                  }
    "prof"      : ["Computer System","Security"]
}
```

## YAML 实列
```yaml
firstName ： Tian
lastName  ： Song
address   ： 
    streetAddr  : 中关村南大街5号
    city        : 北京市
    zipcode     : 100081
prof    :
- Computer System
- Security
```
# 结论：
- XML ： 最早的通用信息标记语言，可扩展性好，但繁琐
- JSON ： 信息有类型，比较适合用程序处理（JavaScript），较 XML 简结
- YAML ： 信息无类型，文本信息比例最高，可读性最好

# 运用
- XML 被大量的运用在 Internet 的信息交互与传递上。
- JSON 被运用在云端和节点的信息通信，也就是说 JSON 是和接口打交道的信息标记格式，当时 JSON 无法添加注解，这是一个比较大的缺点
- YAML 被运用在各类系统的配置文件，因为可以添加注解所以比 XML 和 JSON 易读

8/8/2020

### 第十七天

# 信息提取的一般方法

**- 信息提取是说 “从所标记的信息中提取我们所关注的内容”**

但问题是要咋提取啊？ 

**XD Well,let me show you :**

# 方法一

完整解析信息的标记形式，再提取关键信息。就是说我们用标记解析器(bs4 库的 `html.parser`)来解析 **XML, JSON 和 YAML**。比如 bs4 库提供了标签树的遍历，我们需要什么信息去遍历这个树就可以了。

优点：能很精确的解析并提取信息
缺点：解析过程比较繁琐，速度比较慢

# 方法二
无视信息标记的形式，在直接**搜索**关键信息(比如使用查找函数 Crtl + F)

优点：提取过程简介，速度较快
缺点：提取结果的准确性与信息的内容息息相关

# 方法三（融合方法）
结合方法一 (**信息解析**) 和方法二 (**搜索**)，来提取关键信息

这就需要我们的工具具备标记解析器和文本查找的能力

# 使用 BeautifulSoup 实现方法三
**目标：提取一个 HTML 页面的所有 URL 链接**

思路： 

1）搜索到所以 `<a>` 标签

2）解析 `<a>` 标签格式，提取href后的链接内容   

```python
for link in soup.find_all('a'):
	print(link.get("href"))
```
**Output:**

>http://www.icourse163.org/course/BIT-268001
>
>http://www.icourse163.org/course/BIT-1001870001
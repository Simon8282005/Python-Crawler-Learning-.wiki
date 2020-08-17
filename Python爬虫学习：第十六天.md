### 第十六天

# JSON (JavaScript Object Natation)

是 JavaScript 语言中的一种面向对象的表达形式

都是由一个有类型的建值对 （key：value） 来表达的

```
“name” : “哈佛”
 ______    ___
 建 key   值 value
 ```

 多值的话用方括号加逗号来组织：

 `“name”:["麻省理工","哈佛"]`

 ```json
键值对嵌套用{,}

 “name”:{
    "newName":"麻省理工"，
    “oldName”：“哈佛”
        }
 ```
 ### JSON 小结
 ```json
 "name":"value"

 "name":["value","value"]

 “name”:{
    "newName":"value工"，
    “oldName”：“value”
        }
 ```

 # YAML (YAML Ain't Markup Language)

 YAML 不一样的地方在于，它使用无类型键值对 key：value

 ```
 name : 麻省理工
 ____   ______
 建key  值 value
 ```

 我们可以看到无论是建还是值，都没有双引号，只有字符串

```yaml
name:
    newName:麻省理工
    oldName:哈佛
```

YAML 运用缩进来表达所属关系，和 python 很像哦 XD

```yaml
name：
- 麻省理工
- 哈佛
```

YAML 运用 -(减号) 来表达并列关系

```
（| 表示整块数据， # 表示注解）

text: |     # 学校介绍
```
YAML 用 |(一条直线)来表达整块数据
### YAML 小结：
```yaml
key:value

key: #Comment
-value1
-value2

key:
    subkey:subvalue
```
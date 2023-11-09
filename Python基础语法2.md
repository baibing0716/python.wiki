# 一、Python的基础数据类型
## 1.1 Python的基本数据类型
```
(1) 可变数据类型： List、Dictionary、Set

(2) 不可变数据类型： Number、String、Tuple
```
## 1.2 判断数据的类型
```
内置的 type() 函数可以用来查询变量所指的对象类型                            #  不会认为子类是父类类型    print(type(a))      返回字符串 <class 'int'>

内置的 isinstance() 函数可以用来查询变量所指的对象类型                      #  会认为子类是父类的类型    isinstance(a, int)  返回True或False
```
## 1.3 删除已定义对象
```
a = 10
b = 20
c = 30

delete a

delete b,c
```
## 1.4 Python特殊的运算符
```
x ** y                    # **表示x的y次幂    2 ** 3 = 8      同理 x **=y     表示 x = x ** y

x // y                    # // 表示取整除     9 // 2 = 4      同理 x //=y     表示 x = x // y
```
## 1.5 Python的逻辑运算符
```
and     条件1 and 条件2

or      条件1 or 条件2

not     not 条件
```
## 1.6 成员运算符
```
in          x in y                  # x在y的序列中 返回True 否则返回False

not in      x not in y              # x不在y的序列中 返回True 否则返回False
```
## 1.7 比较两个对象是否一样
```
is          x is y                  # 类比 id(x) == id(y) 相等则返回True 

is not      x is not y              # 类比 id(x) != id(y) 不相等则返回True 
```
# 二、 基本数据类型的介绍
## 2.1 Number
### 2.1.1 Number类型的细划分
```
// 不可改变的类型

Number又划分为四种类型：
（1） bool类型 True False

（2） int 整数

（3） float                                   # 1.23     3E-2

（4） complex                                 # 1 + 2j
```
### 2.1.2 PythonNumber类型的转化
```
int(x) 将x转换为一个整数。

float(x) 将x转换到一个浮点数。

complex(x) 将x转换到一个复数，实数部分为 x，虚数部分为 0。

complex(x, y) 将 x 和 y 转换到一个复数，实数部分为 x，虚数部分为 y。x 和 y 是数字表达式。
```
### 2.1.3 常见的一些数学函数 (可扩展)
```
max(x1, x2, ...)

min(x1, x2, ...)

pow(x, y) 

sqrt(x)
```
## 2.2 String 详见Python基础语法1
### 2.3.1 String小说
```
var1 = 'Hello world'

var2 = var1[1:5]                    # 截取原字符串 var2 = ello

if ("H" in var1):
   print("H 在变量var1中")
else:
   print("H 不在变量var1中")
```
### 2.3.1 String字符串内建函数
```
count(str, beg= 0,end=len(string))  # 返回 str 在 string 里面出现的次数，如果 beg 或者 end 指定则返回指定范围内 str 出现的次数    

find(str, beg=0, end=len(string))   # 检测 str 是否包含在字符串中，如果指定范围 beg 和 end ，则检查是否包含在指定范围内，如果包含返回开始的索引值，否则返回-1

join(seq)                           # 以指定字符串作为分隔符，将 seq 中所有的元素(的字符串表示)合并为一个新的字符串
```
## 2.3 Tuple
### 2.3.1 元组的格式
```
tup1 = ('Google', 'Runoob', 1997, 2000)         # 元组使用（），元素之间用，分割

tup2 = "a", "b", "c", "d"                       #  不需要括号也可以

tup3 = ()                                       # 空元组

tup4 = (a,)                                     # 只有一个元素的元组后面必须要加上 ， 不然类型会被转义

总结： （1） 元组中各个元素的类型可能不一致

      （2） 元组中各个元素必须用 ， 进行分割

      （3） （）可以省略但不建议

      （4） 只有一个元素的元组后面必须要加上 ， 不然类型会被转义
```
### 2.3.2 元组的增删查改
```
(1)  增 
```
### 2.3.2 元组的内置函数
```
```
## 2.4 List
```
```
## 2.5 Dictionay
```
```
## 2.6 Set
```
```
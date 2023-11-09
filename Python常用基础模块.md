# 一、Python模块
## 1. Python模块的分类
```
(1) 内置模块-----------查看python内置模块 help('modules')      内置模块300个左右

(2) 第三方的模块-------pip install 三方模块名                  三方模块已经达到18W之多

(3) 自定义模块

模块的优点： 封装功能、避免命名冲突
```
## 2. Python模块的导入调用
```
包：某个文件夹

模块：指的某个py文件

import 模块1

import 模块2

from 模块 import 函数名1,函数名2,......

from 包.模块 import 函数名1,函数名2,......

from 包 import *

from 模块 import *   

from 模块 import 函数名1 as func                          # 导入的函数起别名                      
```
## 3. python自定义模块
```
Python模块包的查找路径： 
     import sys
     print(sys.path)
自定义模块包可以放入三方库的路径
myModule1.py
     name = "baibing"     
     print("hello ", name)
     
     def sayHi(n):
         print("hello ", n)

myModule2.py
     import myModule1 as mm             # 导入自定义模块myModule1
     mm.sayHi("beijing")

执行myModule2.py结果：
hello  baibing
Hi  beijing

解释：加载某个模块的本质 实质是执行这个模块文件的代码
```
## 4. 三方模块的下载 卸载
```
pip --help                         # 查看pip的帮助文档

pip install 三方模块名              # 安装三方模块

pip freeze                         # 列出三方模块的版本号

pip list                           # 列出安装的所有的三方模块

三方模块最终安装路径： External Libraries\Python3.7.2\site-packages\

标准库安装路径：External Libraries\Python3.7.2\Lib
```
# 二、 python 基本语法
## 2.1 Python环境的语法
```
(1) 编码格式 python3默认 utf-8， 所有的字符串都是unicode

(2) 关键字查看 

    import keyword
    keyword.kwlist

(3) python的注释 

    单行注释      # ......

    多行注释      '''
                 第一行注释

                 第二行注释
                 '''
(4) 多行语句

    total = item1 + \

            item2 + \
            
            item3
   在 [], {}, 或()中的多行语句，不需要使用反斜杠 \

    total = ['item1', 'item2', 'item3',
            'item4', 'item5',]

(5) 多个对象同时赋值

    a = b = c = 1                            # type(变量名) 输出变量类型

    a, b, c = 1, 2, "runoob"
```
## 2.2 python的输入输出
```
// (1) 类C语言的格式化输出
s = 'baibing'
x = 30
print("%s明年%d岁"%(s,x))                # 后面的%标记符：转换说明符的开始

// (2) 非常强大的format方法

（I）python内置的format方法
year = 2023
event = 'Referendsun'
f'Results of the {year} {event}'                             # f' '、f''' '''、F' '或F''' '''格式中 {}可以引用的变量

（II）字符串的format方法
str.format(*args, **kwargs)                                  # {}中包含的字段 被format()中参数所取代

print('{0}和{1}是好朋友！'.format('李振兴', '赵萌萌'))         # 输出结果： 李振兴和赵萌萌是好朋友 （注意index和后面的对应）

print('{1}和{0}是好朋友！'.format('李振兴', '赵萌萌'))         # 输出结果： 赵萌萌和李振兴是好朋友 （注意index和后面的对应）

（III）格式字符串format方法

[:[[fill] align] [sign] [#] [width] [.precision] [type]]

fill：空白处填充的字符;       注意，当填充字符为逗号(,)且作用于整数或浮点数时，该整数（或浮点数）会以逗号分隔的形式输出，例如（1000000会输出 1,000,000）

align：指定数据的对齐方式(通常结合width一起使用)

       <       数据左对齐

       >       数据右对齐

       =       数据右对齐，同时将符号放置在填充内容的最左侧，该选项只对数字类型有效

       ^       数据居中

sign:      仅对数字类型有效  + 正数 - 负数

width：    指定输出数据时所占的宽度

precision：指定保留的小数位数

type：     指定输出数据的具体类型 (s 字符串 d 十进制 e/E 科学计数法 b 二进制 o 八进制 x/X 十六进制  f/F浮点数默认保留6位)

实例：
P = 3.1415926
print("常量p的近似值为{0:.3f}".format(P));          # 解释 0表示对应后面format的哪个参数 :标识符 .3 指的precision f指的是type
x = 5
y = 6
z = 7
print("{0:10}{1:10}{2:10}".format(x, y*y, z*z*z))  # 解释 0表示第一个参数 :表示符  10输出宽度
----------------------------------------print输出设置间隔符--------------------------------------
a = 'aaaa'
b = 'bbbb'
print(a, b, sep="+")                    # 输出结果 aaaa+bbbb       有sep指定的分隔符则用分隔符
print(a,b)                              # 输出结果 aaaa bbbb       有，则中间有空格
print("aaaa""bbbb")                     # 输出结果 aaaabbbb
----------------------------------------print输出设置间隔符--------------------------------------
------------------------------print不换行需要在末尾加上end=""或end=''-----------------------------
x = 'a'
y = 'b'
print(x)
print(y)
print('---------------')
print(x, end='')
print(y, end='')
------------------------------print不换行需要在末尾加上end=""或end=''-----------------------------
----------------------------------------------input---------------------------------------------
// 输入默认类型为string
input()函数等待用户从键盘输入，接收一个字符串，包括空格，都可以输入。只有enter不接受，作为结束符。

格式： input([prompt])        # prompt是提示信息，可以写也可不写，输入的类型为string类型;

转化类型 float() int() str()数字转化字符串 eval()数字转化为实数 chr() ASCII码转化为ASCII码值

通常用法：

a = input("请输入字符串: ")

b = (int(input("请输入一个整数: "))

b = (float(input("请输入一个数值: "))
----------------------------------------------input---------------------------------------------
```
## 2.3 Python的string
### 2.3.1 string的说明
```
（1） Python 中单引号 ' 和双引号 " 使用完全相同

（2） 使用三引号(''' 或 """)可以指定一个多行字符串

（3） 反斜杠\用来进行转义， 原始字面量通过r包裹  r"this is a line with \n" 则 \n 会显示，并不是换行

（4）按字面意思级联字符串 "this " "is " "string" 会被自动转换为 this is string

（5）字符串连接 +    字符串重复 *         

（6）字符串的索引 从左---》右 0开始         从右---》左 -1开始

（7）Python中没有char类型，且字符串的不能改变
```
### 2.3.2 string的切片
```
字符串的切片： 变量【头下标:尾下标:步长】                  

切片描述的区间是一个[)左闭右开的区间
```
### 2.3.3 string示例
```
str = '123456789'

print(str)                  # 输出字符串
print(str[0:-1])            # 输出第一个到倒数第二个的所有字符                     12345678 切片区间 左闭右开
print(str[0])               # 输出字符串第一个字符
print(str[2:5])             # 输出从第三个开始到第六个的字符（不包含）              345 
print(str[2:])              # 输出从第三个开始后的所有字符                  
print(str[1:5:2])           # 输出从第二个开始到第五个且每隔一个的字符（步长为2）    24
print(str * 2)              # 输出字符串两次
print(str + '你好')          # 连接字符串

print('------------------------------')

print('hello\nrunoob')  # 使用反斜杠(\)+n转义特殊字符
print(r'hello\nrunoob')  # 在字符串前面添加一个 r，表示原始字符串，不会发生转义
```
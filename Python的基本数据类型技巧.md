# 一、List的技巧
## 1.1 通过List实现堆栈数据结构
```
# 先进后出

stack = [3, 4, 5]
stack.append(6)
stack.append(7)                  # [3, 4, 5, 6, 7]

stack.pop()                      # [3, 4, 5, 6]       
```
## 1.2 通过List实现队列的结构
```
from collections import deque    # 导入deque从collections 

queue = deque(["Eric", "John", "Michael"])
queue.append("Terry")
queue.append("Graham")           # [Eric John Michael Terry Graham]  第一个先到的是Eric

queue.popleft()                  # [John Michael Terry Graham]       第一个出去的是Eric
```
## 1.3 通过List实现矩阵的遍历
```
// 3 X 4的矩阵  转化为 4 X 3的矩阵
matrix = [
    [1, 2, 3, 4],
    [5, 6, 7, 8],
    [9, 10, 11, 12],
]

for row in l1:
    print(row)

输出结果：
[1, 5, 9]
[2, 6, 10]
[3, 7, 11]
[4, 8, 12]
----------------------------------------------

#  方式1
l1 = [ [row[i] for row in matrix] for i in range(4) ]

----------------------------------------------

#  方式2
transposed = []
for i in range(4):
    transposed.append([row[i] for row in matrix])

----------------------------------------------

#  方式3
transposed = []
for i in range(4):
     transposed_row = []
     for row in matrix:
         transposed_row.append(row[i])
     transposed.append(transposed_row)
----------------------------------------------
```
# 二、遍历技巧
## 2.1 字典遍历技巧
```
knights = {'gallahad': 'the pure', 'robin': 'the brave'}

for k, v in knights.items():                                # items就类似pair
    print(k, v)
```
## 2.2 枚举值遍历技巧得到值和对应的值
```
for i, v in enumerate(['tic', 'tac', 'toe']):
    printf(i, v)
```
## 2.3 顺序去重遍历一个序列
```
basket = ['apple', 'orange', 'apple', 'pear', 'orange', 'banana']

for f in sorted(set(basket)):
    print(f)

```
## 2.4 一次同时遍历多个序列
```
questions = ['name', 'quest', 'favorite color']

answers = ['lancelot', 'the holy grail', 'blue']

for q, a in zip(questions, answers):
    print('What is your {0}?  It is {1}.'.format(q, a))
```
# 三、模块import引发的问题
## 3.1 引入别的模块带来的问题
```
一个模块被另一个程序第一次引入的时候， 其引入模块的本身的主程序会自动执行，那如何解决此问题？

解决方案： 在自己的程序中添加__name__属性         # 每个模块都有一个__name__属性，当其值是'__main__'时，表明该模块自身在运行，否则是被引入

if __name__ = '__main__':
    print('程序自身在运行')
else 
    print('我来自另一模块')
```
## 3.2 查看引入模块内的函数名称
```
import fibo, sys

dir(fibo)                                       # 通过dir可收集所有的fibo模块的函数名称

a = 5

dir(a)                                          # 即使是Number对象都可以罗列出其定义的名称

```
## 3.3 根据分层文件系统理解包的import
```
sound/                          顶层包
      __init__.py               初始化 sound 包
      formats/                  文件格式转换子包
              __init__.py
              wavread.py
              wavwrite.py
              aiffread.py
              aiffwrite.py
              auread.py
              auwrite.py
              ...
      effects/                  声音效果子包
              __init__.py
              echo.py
              surround.py
              reverse.py
              ...
      filters/                  filters 子包
              __init__.py
              equalizer.py
              vocoder.py
              karaoke.py
              ...

(1) 导入特点模块【单独py文件】 import sound.effects.echo            方式1： 这种导入方式弊端  sound.effects.echo.echofilter() 必须全名才能使用echofilter方法

                             from sound.effects import echo        方式2： 这中导入方式好处  echo.echofilter()  去除冗长前缀

(2) 导入特定函数              from sound.effects.echo import echofilter 方式3： 本文件直接调用echofilter()该方法
```
## 3.4 对Window平台不区分大小写引入包的二义性解决策略
```
每个包都定义文件__init__.py，并在该文件中创建一个叫做 __all__ 的列表变量 和__path__目录列表；     

# __all__ = ["echo", "surround", "reverse"] 对于声音效果子包而言

# __path__ = ["mypath/sound/formats/__init__.py", "mypath/sound/effects/__init__.py", "mypath/sound/filters/__init__.py"]

无论是隐式的还是显式的相对导入都是从当前模块开始的。【主模块的名字永远是"__main__"】，一个Python应用程序的【主模块】，应当总是使用【绝对路径引用】
```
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
# 一、条件控制
## 1. if条件语句基本格式
```
--------------------------------------------------------------------
if condition_1:                                      # 条件结束的 ：
    statement_block_1
elif condition_2:                                    # 条件结束的 ：
    statement_block_2
else:                                                # else结束的 ：
    statement_block_3
--------------------------------------------------------------------
age = int(input("请输入你家狗狗的年龄: "))
print("")
if age <= 0:
    print("你是在逗我吧!")
elif age == 1:
    print("相当于 14 岁的人。")
elif age == 2:
    print("相当于 22 岁的人。")
elif age > 2:
    human = 22 + (age -2)*5
    print("对应人类年龄: ", human)
 
### 退出提示
input("点击 enter 键退出")
```
## 1.2 if嵌套
```
--------------------------------------------------------------------------------
if 表达式1:                                    # 注意嵌套过程中 空格的严格对齐
    语句
    if 表达式2:
        语句
    elif 表达式3:
        语句
    else:
        语句
elif 表达式4:
    语句
else:
    语句
--------------------------------------------------------------------------------
num=int(input("输入一个数字："))
if num%2==0:
    if num%3==0:
        print ("你输入的数字可以整除 2 和 3")
    else:
        print ("你输入的数字可以整除 2，但不能整除 3")
else:
    if num%3==0:
        print ("你输入的数字可以整除 3，但不能整除 2")
    else:
        print  ("你输入的数字不能整除 2 和 3")
```
## 1.3 match...case语句
```
-------------------------------------------------------------
match subject:
    case <pattern_1>:                                       # case也可以设置多个匹配条件  case 401|403|404:
        <action_1>
    case <pattern_2>:
        <action_2>
    case <pattern_3>:
        <action_3>
    case _:                                                 # 类似C语言的default
        <action_wildcard>
-------------------------------------------------------------
def http_error(status):
    match status:
        case 400:
            return "Bad request"
        case 404:
            return "Not found"
        case 418:
            return "I'm a teapot"
        case _:
            return "Something's wrong with the internet"

mystatus=400
print(http_error(400))
```
# 二、循环语句
## 2.1 while循环（Python不支持do while循环）
```
---------------------------------------
while 判断条件(condition)：
    执行语句(statements)……
---------------------------------------
while <expr>:
    <statement(s)>
else:
    <additional_statement(s)>
---------------------------------------
n = 100 
sum = 0
counter = 1
while counter <= n:
    sum = sum + counter
    counter += 1                               # Python不支持++
 
print("1 到 %d 之和为: %d" % (n,sum))
---------------------------------------
count = 0
while count < 5:
   print (count, " 小于 5")
   count = count + 1
else:
   print (count, " 大于或等于 5")
---------------------------------------
```
## 2.2 for循环
```
---------------------------------------
for <variable> in <sequence>:
    <statements>
else:
    <statements>

word = 'runoob'
for letter in word:
    print(letter)
---------------------------------------
for item in iterable:
    # 循环主体
else:
    # 循环结束后执行的代码

for x in range(6):
  print(x)
else:
  print("Finally finished!")
---------------------------------------
（1）如果你需要遍历数字序列，可以使用内置 range() 函数。它会生成数列
for i in range(5) :                                  
    print(i)                          # 输出 01234

（2） range() 指定区间的值
for i in range(5, 9) :                                  
    print(i)                          # 输出 5678

(3)  range(起始，结束，步长)
for i in range(0, 10, 3) :
    print(i)                          # 输出 0 3 6 9

(4)  range(len(a)) 函数结合以遍历一个序列的索引
a = ['Google', 'Baidu', 'Runoob', 'Taobao', 'QQ']
for i in range(len(a))
    print(i, a[i])                    # 0 Google 1 Baidu 2 Runoob 3 Taobao 4 QQ

(5) 使用 range() 函数来创建一个列表：
list(range(5))                        # 输出 01234
```
## 2.3 pass语句
```
pass是空语句，是为了保持程序结构的完整性;       // TODO pass 不做任何事情，一般用做占位语句

for letter in 'Runoob': 
   if letter == 'o':
      pass
      print ('执行 pass 块')
   print ('当前字母 :', letter)
 
print ("Good bye!")
```
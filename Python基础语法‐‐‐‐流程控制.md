# 一、条件控制御魂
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
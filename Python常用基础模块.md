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
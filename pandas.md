# 1. 遇见的问题
```
(1) 将文件名命名为pandas.py ---------------不能命名为pandas.py否则导入import pandas as pd就会报错
Traceback (most recent call last):
  File "D:/baibing/work/Learning/Python/dataAnalysisi/panadsLearning/pandas.py", line 2, in <module>
    import pandas as pd
(2) pycharm对函数提示按住ctrl，鼠标移动到函数上可显示函数提示
```
# 一、pandas库介绍
## 1.1 pandas核心数据结构
```
import numpy as np
import pandas as pd

(1) Series: 一维数组； 与numpy的arrary相比，Series可以设置index（与List、np.array共同点： 都可以存储不同数据类型）

(2) Time-Series: 以时间为索引的Series（index = 时间）

(3) DataFrame: 二维的表格数据结构
```
## 1.2 Series
```
---------------------------------------Series创建------------------------------
（1） 根据python基础类型List创建Series
coutries = ['USA', 'Nigera', 'Finance', 'Ghanna']
mydata = [100, 200, 300, 400]

pd.Series(mydata, coutries)                    # pd.Series(['USA', 'Nigera', 'Finance', 'Ghanna'], [100, 200, 300, 400])    # 后边的List是index

（2） 根据python基础类型Dictionary创建Series
mydict = {'b': 1, 'a': 0, 'c': 2}
pd.Series(mydict)

（3） 根据numpy ndarray创建Series
np_arr = np.arrary(mydata)                     # 以List对象mydata作为参数 创建np.arrary
pd.Series(np_arr)                              # 以np.arrary对象作为参数 创建pandas.Series

（4） 从标量创建Series，数据是标量，则必须提供index
pd.Series(5., index=['a', 'b', 'c', 'd', 'e'])
---------------------------------------Series创建------------------------------
---------------------------------------Series访问------------------------------
s1 = pd.Series(['USA', 'Nigera', 'Finance', 'Ghanna'], [100, 200, 300, 400])

s2[100]                                        # 表示"USA"
---------------------------------------Series访问------------------------------
---------------------------------------Series运算------------------------------
支持的算法运算： + - * /
s1 = pd.Series([1, 2, 3, 4], ['London', 'HongKong', 'Lagos', 'Humbi'])
s2 = pd.Series([1, 3, 6, 4], ['London', 'Accra', 'Lagos', 'Delhi'])

(1) s1 - s2 输出如下：
Accra    NaN
Delhi    NaN
HongKong NaN
Lagos    -3.0
London   0.0
Humbi    Nan
dtype: float64

(2) s1 + s2 输出如下：
Accra    NaN
Delhi    NaN
HongKong NaN
Lagos    9.0
London   2.0
Humbi    Nan
dtype: float64

(3) s1 * s2 输出如下:
Accra    NaN
Delhi    NaN
HongKong NaN
Lagos    18.0
London   1.0
Humbi    Nan
dtype: float64
---------------------------------------Series运算------------------------------
```
## 1.3 DataFrame
```
---------------------------------------DataFrame属性------------------------------
（1） 查看每一列的数据类型
      df.types
（2） 查看索引
      df.index
（3） 查看列名
      df.column
（4） 查看数据
      df.values
（5） 查看DataFrame统计信息
      df.describe()
---------------------------------------DataFrame属性------------------------------
---------------------------------------DataFrame创建------------------------------
(1)  一维的np.array、list、dict或Series
df1 = {'Name': pd.Series(['Jon', 'Aaron', 'Todd'], index=['a', 'b', 'c']),
      'Age': pd.Series(['39', '34', '32', '33'], index=['a', 'b', 'c', 'd']),
      'Nationality': pd.Series(['UK', 'China', 'USA'], index=['a', 'b', 'c'])
      }

df2 = {'Name': ['George', 'Ann', 'Tino', 'Charles', 'Phil'],
       'Age': [40, 24, 31, 21, 37],
       'year': [2012, 2012, 2013, 2014, 2014]
      }
mydf1 = pd.DataFrame(df1)
mydf2 = pd.DataFrame(df2)
---------------------------------------DataFrame创建------------------------------
```